# E2E-testing-workshop-8-25
Resources for the SP workshop in August 2025


# Installation
To install playwright and the necessary dependencies, run the following commands:
```bash
pip install pytest-playwright
```

```bash
playwright install
```


# Recording from the test generator

```bash
playwright codegen http://127.0.0.1:8000/ # replace with your URL
```

This will open a browser window where you can interact with your web application.
As you interact with the application,
Playwright will generate code that you can use in your tests.
You can copy this code and paste it into your test files.

Don't forget to change the language to Python in the top right corner of the codegen window.


# Getting it to work with Django

```python
import os
from model_bakery import baker
from django.contrib.auth.models import User, Permission
from django.contrib.staticfiles.testing import StaticLiveServerTestCase
from django.test import Client
from playwright.sync_api import Page, expect, sync_playwright

class TestE2E(StaticLiveServerTestCase):
    @classmethod
    def setUpClass(cls):
        # Django async safety setting
        os.environ["DJANGO_ALLOW_ASYNC_UNSAFE"] = "true"
        super().setUpClass()

        cls.client = Client()
        cls.playwright = sync_playwright().start()
        cls.browser = cls.playwright.chromium.launch(headless=False)
        cls.user: User = baker.make(User, username="bob.bobson", password="password", is_active=True)
        
        # If you're using the hub app, you'll need to create a UserProfile
        cls.userprofile = baker.make(UserProfile, user=cls.user, accepted_eula=True,accepted_photo_use_release=True, vulnerable="NA")
        
        # Add permissions to the user as needed
        it_user_permission = Permission.objects.get(codename="view_asset", content_type__app_label="assets_v2")
        cls.user.user_permissions.add(it_user_permission)
        
        # Log in the user to get the session cookie
        cls.client.force_login(cls.user)
        cls.cookie = cls.client.cookies["sessionid"]
        
        # Set the cookie in the browser context
        cls.context = cls.browser.new_context()
        cls.context.add_cookies([
            {"name": "sessionid", "value":cls.cookie.value, "domain": "localhost", "path":"/", "secure":False, "httpOnly":True, "sameSite": "Lax"},
        ])

    @classmethod
    def tearDownClass(cls):
        super().tearDownClass()
        cls.browser.close()
        cls.playwright.stop()
```
