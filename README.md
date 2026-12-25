# GVPCEW Grievance Portal

A web portal for Gayatri Vidya Parishad College of Engineering for Women (GVPCEW). Students post and track complaints and Lost & Found items, and administrators review them, update their status and reply.

## Features

**Students**
- Log in with full name and roll number (only registered batches are allowed)
- Post complaints with category, priority and up to 3 photos (including live camera capture)
- Track each complaint with a status bar and history
- Post and browse Lost & Found items

**Administrators**
- Password-protected admin login
- View all complaints, search and filter by status and category
- Update status (Pending, In Review, Resolved, Rejected) and add remarks
- Manage Lost & Found posts
- View and remove registered students

## Tech stack

- Python 3.12 and Django
- SQLite database (can be switched to MySQL or PostgreSQL)
- HTML, CSS and plain JavaScript (no frontend framework)
- JSON API using the browser Fetch API

## Run locally

```
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/

To browse the data in Django's admin site, run `python manage.py createsuperuser` and visit `/django-admin/`.

## Project structure

```
manage.py
requirements.txt
grievance_site/      Project settings and main URLs
portal/
  models.py          Student, Complaint, LostFound, Photo tables
  views.py           Login rules, permissions and JSON API
  urls.py            API routes
  admin.py           Django admin setup
  templates_html/
    index.html       The portal page
```

## Admin password

Set a new admin password by generating a hash:

```
python -c "import hashlib;print(hashlib.sha256(b'gvpcew-admin:YOUR_NEW_PASSWORD').hexdigest())"
```

Then set the result as the `ADMIN_PASSWORD_HASH` environment variable.

## Deployment

Set these environment variables and serve the site over HTTPS:

```
DJANGO_DEBUG=0
DJANGO_SECRET_KEY=<long random string>
DJANGO_ALLOWED_HOSTS=your-domain.com
DJANGO_CSRF_TRUSTED_ORIGINS=https://your-domain.com
ADMIN_PASSWORD_HASH=<hash from above>
```

## Security notes

- Admin password is verified on the server and login attempts are rate-limited
- CSRF protection on all requests
- Roll number ranges, names and permissions are enforced on the server
- Never commit `db.sqlite3`, since it contains student data
