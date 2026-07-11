## Email Configuration in Django

### [Settings.py](http://Settings.py) Configuration

```python
# settings.py

EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_HOST = "smtp.gmail.com"
EMAIL_PORT = 587
EMAIL_USE_TLS = True

EMAIL_HOST_USER = "your_email@gmail.com"
EMAIL_HOST_PASSWORD = "your_app_password"

DEFAULT_FROM_EMAIL = EMAIL_HOST_USER
```

> **Note:** For Gmail, you need to use an App Password, not your regular password. Enable 2-factor authentication and generate an app password from your Google Account settings.
> 

### Sending Simple Email

```python
from django.core.mail import send_mail
from django.conf import settings

send_mail(
    subject="Welcome",
    message="Thank you for registering.",
    from_email=settings.DEFAULT_FROM_EMAIL,
    recipient_list=["user@example.com"],
    fail_silently=False,
)
```

### Sending HTML Email

```python
from django.core.mail import EmailMultiAlternatives
from django.conf import settings

subject = "Welcome"
from_email = settings.DEFAULT_FROM_EMAIL
to = ["user@example.com"]

text_content = "Welcome to our website."
html_content = """
<h2>Welcome!</h2>
<p>Thank you for joining our website.</p>
"""

email = EmailMultiAlternatives(
    subject,
    text_content,
    from_email,
    to,
)

email.attach_alternative(html_content, "text/html")
email.send()
```

### Sending Email with Attachments

```python
from django.core.mail import EmailMessage
from django.conf import settings

email = EmailMessage(
    subject="Invoice",
    body="Please find the attached invoice.",
    from_email=settings.DEFAULT_FROM_EMAIL,
    to=["user@example.com"],
)

email.attach_file("media/invoice.pdf")
email.send()
```

### Using Email Templates

```python
from django.template.loader import render_to_string
from django.core.mail import EmailMultiAlternatives
from django.conf import settings

html_content = render_to_string(
    "email/welcome.html",
    {"name": "John"},
)

email = EmailMultiAlternatives(
    "Welcome",
    "Welcome to our website.",
    settings.DEFAULT_FROM_EMAIL,
    ["user@example.com"],
)

email.attach_alternative(html_content, "text/html")
email.send()
```

---

## Package Management & Setup

### Installing Packages

```bash
# Install a package
pip install package-name

# Install from requirements.txt
pip install -r requirements.txt

# Install specific version
pip install package-name==1.2.3
```

### Creating requirements.txt

```bash
# Generate requirements file
pip freeze > requirements.txt

# Better approach with pipreqs (only used packages)
pip install pipreqs
pipreqs /path/to/project
```

### Virtual Environment Setup

```bash
# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Linux/Mac)
source venv/bin/activate

# Deactivate
deactivate
```

### Common Django Packages

**Django REST Framework**

```bash
pip install djangorestframework
```

```python
# [settings.py](http://settings.py)
INSTALLED_APPS = [
    ...
    'rest_framework',
]
```

**Django Celery (Async Tasks)**

```bash
pip install celery
pip install redis  # or another broker
```

**Django CORS Headers**

```bash
pip install django-cors-headers
```

```python
# [settings.py](http://settings.py)
INSTALLED_APPS = [
    ...
    'corsheaders',
]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',
    ...
]

CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",
]
```

**Pillow (Image Processing)**

```bash
pip install Pillow
```

**Python Decouple (Environment Variables)**

```bash
pip install python-decouple
```

```python
# Usage
from decouple import config

EMAIL_HOST_PASSWORD = config('EMAIL_PASSWORD')
SECRET_KEY = config('SECRET_KEY')
```

**Django Debug Toolbar**

```bash
pip install django-debug-toolbar
```

---

## Environment Variables (.env)

Create a `.env` file in your project root:

```
SECRET_KEY=your-secret-key
DEBUG=True
DATABASE_URL=postgresql://user:[password@localhost](mailto:password@localhost)/dbname
[EMAIL_HOST_USER=your-email@gmail.com](mailto:EMAIL_HOST_USER=your-email@gmail.com)
EMAIL_HOST_PASSWORD=your-app-password
```

Add to `.gitignore`:

```
.env
venv/
*.pyc
__pycache__/
db.sqlite3
```

---

## Useful Commands

```bash
# Create new Django project
django-admin startproject project_name

# Create new app
python [manage.py](http://manage.py) startapp app_name

# Run migrations
python [manage.py](http://manage.py) makemigrations
python [manage.py](http://manage.py) migrate

# Create superuser
python [manage.py](http://manage.py) createsuperuser

# Run development server
python [manage.py](http://manage.py) runserver

# Collect static files
python [manage.py](http://manage.py) collectstatic

# Django shell
python [manage.py](http://manage.py) shell
```
