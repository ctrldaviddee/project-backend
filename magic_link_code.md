# Magic Link Code

Here is the code to implement the frontend-handled Magic Link flow.

## 1. `apps/users/services/driver.py`

Replace the imports at the top to add `TimestampSigner` and `dispatch_email`, and update the `create_driver_account` function. Also, add the new `verify_driver_email` function at the bottom.

```python
from django.core.signing import TimestampSigner, BadSignature, SignatureExpired
from django.db import transaction

from apps.notifications.services import dispatch_email
from apps.users.models import User
from apps.users.models.transporter_membership import TransporterMembership
from apps.utils.xlib.enums import (
    ErrorCodesEnum,
    ProfileTypeEnum,
    TransporterRoleEnum,
    UserStatusEnum,
)
from apps.utils.xlib.exceptions import (
    ApplicationError,
    ConflictError,
)

import structlog

logger = structlog.get_logger(__name__)

@transaction.atomic
def create_driver_account(*, request, manager: User, nom: str, prenoms: str, email: str, telephone: str = '') -> User:
    """
    Manager creates a driver account. Generates a secure token
    and sends a custom verification email to the driver.
    """
    if User.objects.filter(email=email).exists():
        raise ConflictError(
            message='A user with this email already exists.',
            extra={'code': ErrorCodesEnum.USER_ALREADY_EXISTS.name},
        )
    
    # Driver is created as PENDING and completely blocked from logging in
    user = User(
        email=email,
        nom=nom,
        prenoms=prenoms,
        telephone=telephone,
        type_profile=ProfileTypeEnum.TRANSPORTEUR.name,
        statut=UserStatusEnum.PENDING.name,
        is_invited=True,
        is_active=False,
    )
    user.set_unusable_password()
    user.save()
    
    TransporterMembership.objects.create(
        user=user,
        transporter=manager.transporter,
        role=TransporterRoleEnum.DRIVER.name,
    )
    
    # 1. Generate secure token
    signer = TimestampSigner()
    token = signer.sign(str(user.id))
    
    # 2. Get frontend URL (fallback to request host if not found)
    frontend_url = request.META.get('HTTP_ORIGIN', f"{request.scheme}://{request.get_host()}")
    verify_link = f"{frontend_url}/verify-driver-email?token={token}"
    
    # 3. Dispatch the custom email
    dispatch_email(
        recipient_email=email,
        subject_key='Verify your driver account',
        template_name='driver_verification', # You will need to create this template in apps/notifications/templates/
        context={'user': user, 'verify_link': verify_link},
    )
    
    logger.info(
        'driver_account_created',
        driver_id=str(user.id),
        manager_id=str(manager.id),
    )
    return user


@transaction.atomic
def verify_driver_email(*, token: str) -> User:
    """
    Validates the token from the magic link and updates the driver's status.
    """
    signer = TimestampSigner()
    try:
        # Token is valid for 7 days (604800 seconds)
        user_id_str = signer.unsign(token, max_age=604800)
    except SignatureExpired:
        raise ApplicationError(message="The verification link has expired.", status=400)
    except BadSignature:
        raise ApplicationError(message="Invalid verification link.", status=400)

    try:
        driver = User.objects.get(id=user_id_str)
    except User.DoesNotExist:
        raise ApplicationError(message="Driver not found.", status=404)

    if driver.statut == UserStatusEnum.EMAIL_VERIFIED.name:
        return driver  # Already verified

    driver.statut = UserStatusEnum.EMAIL_VERIFIED.name
    driver.save(update_fields=['statut'])

    logger.info('driver_email_verified', driver_id=str(driver.id))
    return driver
```

---

## 2. `apps/users/serializers/driver.py`

Add this new serializer to the file:

```python
class DriverVerifyEmailSerializer(serializers.Serializer):
    token = serializers.CharField(required=True)
```

---

## 3. `apps/users/views/driver.py`

Add this new view to the file (it does NOT require authentication because the driver clicking the link is not logged in):

```python
from rest_framework.permissions import AllowAny
from apps.users.serializers.driver import DriverVerifyEmailSerializer
from apps.users.services.driver import verify_driver_email

class DriverEmailVerifyApi(APIView):
    """
    Public endpoint for drivers to verify their email via magic link token.
    """
    permission_classes = [AllowAny]
    parser_classes = [JSONParser]
    
    @extend_schema(
        summary='Verify driver email',
        request=DriverVerifyEmailSerializer,
        responses={200: inline_serializer(
            name='DriverEmailVerifyResponse',
            fields={'message': serializers.CharField()}
        )},
    )
    def post(self, request):
        serializer = DriverVerifyEmailSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        
        verify_driver_email(token=serializer.validated_data['token'])
        
        return Response(
            data={"message": "Email verified successfully."},
            status=status.HTTP_200_OK,
        )
```

---

## 4. `apps/users/urls.py`

Import `DriverEmailVerifyApi` and add it to your routes:

```python
urlpatterns = [
    path(route='drivers/', view=DriverCollectionApi.as_view(), name='driver-list'),
    path(route='drivers/<uuid:driver_id>/', view=DriverDetailApi.as_view(), name='driver-detail'),
    path(route='drivers/verify/', view=DriverEmailVerifyApi.as_view(), name='driver-verify-email'),
]
```

*(You will also need to create the `driver_verification.html` and `.txt` files in your email templates directory so `dispatch_email` has something to send!)*
