# Django Project - Demo_NocosZC22

## Description
This is a Django practice project from M5 Lesson 1-2: Database and Backend Basics. It integrates PostgreSQL as the database backend.

## Features
- Django project setup
- Members app with views and templates
- PostgreSQL database with Member model
- Admin panel for data management
- Dynamic data display on homepage

## Screenshots

### Homepage
![home](screenshots/home.jpeg)

### Admin Panel
![admin](screenshots/admin.jpeg)

### Members List
![members](screenshots/members.jpeg)

## Prerequisites

- Python 3.12
- PostgreSQL (download from https://www.postgresql.org/download/)
- pgAdmin (included with PostgreSQL)

## How to Run

1. Clone the repository
2. Install PostgreSQL from https://www.postgresql.org/download/ (if not already installed)
3. Open pgAdmin and create:
   - Database: `test1`
   - User: `member` with password `member`
4. Create virtual environment: `python -m venv venv`
5. Activate virtual environment
6. Install dependencies: `pip install -r requirements.txt`
7. Run migrations: `python manage.py migrate`
8. Create superuser: `python manage.py createsuperuser`
9. Run server: `python manage.py runserver`
10. Visit: http://127.0.0.1:8000/

## Admin Access
- URL: http://127.0.0.1:8000/admin/
- Login with superuser credentials created in step 8

## Author
Al Joshua Nocos