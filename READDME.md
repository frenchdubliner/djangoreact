python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
deactivate


django-admin startproject backend
python manage.py startapp api