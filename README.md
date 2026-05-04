# User Profile REST API

This is a Django REST Framework project for managing user profiles.

## Features
- List all users
- Create a user
- Retrieve single user
- Update user
- Delete user
- Permission class for owner-based update/delete

## API Endpoints
- GET /users/
- POST /users/
- GET /users/<id>/
- PUT /users/<id>/
- DELETE /users/<id>/

## How to Run

1. Install required packages:
pip install django djangorestframework

2. Run migrations:
python manage.py migrate

3. Run server:
python manage.py runserver

4. Open:
http://127.0.0.1:8000/users/

## Tools Used
- Python
- Django
- Django REST Framework