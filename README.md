## Email Configuration in Django

### [Settings.py](http://Settings.py) Configuration

```python
# Email Backend Configuration
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = '[smtp.gmail.com](http://smtp.gmail.com)'  # For Gmail
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = '[your-email@gmail.com](mailto:your-email@gmail.com)'
EMAIL_HOST_PASSWORD = 'your-app-password'
DEFAULT_FROM_EMAIL = '[your-email@gmail.com](mailto:your-email@gmail.com)'
```

> **Note:** For Gmail, you need to use an App Password, not your regular password. Enable 2-factor authentication and generate an app password from your Google Account settings.
> 

### Sending Simple Email

```python
from django.core.mail import send_mail

send_mail(
    'Subject here',
    'Here is the message.',
    '[from@example.com](mailto:from@example.com)',   #host user email(from)
    ['[to@example.com](mailto:to@example.com)'],   #receiver (to)
    fail_silently=False,
)
```

### Sending HTML Email

```python
from django.core.mail import EmailMultiAlternatives

subject = 'Hello from Django'
text_content = 'This is an important message.'
html_content = '<p>This is an <strong>important</strong> message.</p>'
from_email = '[from@example.com](mailto:from@example.com)'
to_list = ['[to@example.com](mailto:to@example.com)']

msg = EmailMultiAlternatives(subject, text_content, from_email, to_list)
msg.attach_alternative(html_content, "text/html")
msg.send()
```

### Sending Email with Attachments

```python
from django.core.mail import EmailMessage

email = EmailMessage(
    'Subject',
    'Body goes here',
    '[from@example.com](mailto:from@example.com)',
    ['[to@example.com](mailto:to@example.com)'],
)
email.attach_file('/path/to/file.pdf')
email.send()
```

### Using Email Templates

```python
from django.core.mail import send_mail
from django.template.loader import render_to_string

html_message = render_to_string('email_template.html', {'context': 'values'})
send_mail(
    'Subject',
    'Plain text message',
    '[from@example.com](mailto:from@example.com)',
    ['[to@example.com](mailto:to@example.com)'],
    html_message=html_message,
)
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