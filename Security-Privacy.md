Using a Django library, user passwords were encrypted on the database level to ensure the security of user information. If the password needs to be authenticated on the backend to, for example sign a user in, then it is automatically decrypted and can be used as normal. If for some reason someone gains access to the database however all sensitive information will be encrypted. An example of how the function works is detailed below.

```python
from django.db import models
from django_cryptography.fields import encrypt

class User(models.Model):
    username = models.CharField(max_length=50)
    sensitive_data = encrypt(models.CharField(max_length=50))
```