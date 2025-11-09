# AleBlog (Django)

Simple blog built with Django and CKEditor.

How to run locally

1. Create a virtual environment and install requirements (example):

   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt

2. Run database migrations and start the server:

   python manage.py migrate
   python manage.py runserver

3. Open http://127.0.0.1:8000/

Notes

- The project uses SQLite by default (`db.sqlite3`).
- Uploaded images are stored in the `media/` folder; `media/` is ignored in git.
