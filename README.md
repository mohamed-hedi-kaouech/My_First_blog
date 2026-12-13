# My First Blog

My first Django project: a blog data model managed through the Django admin.

## Tech stack

- Python
- Django 3.2
- SQLite

## What it does

- `Post` model with author, title, text, creation and publication dates
- Create, edit and delete posts from the Django admin

## Getting started

```bash
python -m venv venv
venv\Scripts\activate   # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000/admin/.

## Notes

There are no public pages yet, only the admin. For development only.
