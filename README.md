# Hospital Management System API

A RESTful API for a Hospital Management System, built with **Django 6.0** and **Django REST Framework (DRF)**. The system supports role-based access for **Admins**, **Doctors**, **Patients**, and **Receptionists**, covering user registration, doctor/patient management, appointment booking, prescriptions with multiple medicines, and billing.

## Features

- **Authentication** — JWT-based register/login/logout/token-refresh (SimpleJWT), with four roles: `admin`, `doctor`, `patient`, `receptionist`
- **Role-based permissions (RBAC)** — write access to sensitive resources (departments, medicines, doctor/patient profiles, prescriptions, bills) is restricted by role
- **Appointments** — booking with doctor/patient relationships
- **Prescriptions** — nested prescription items with multiple medicines
- **Billing** — bill records linked to patients/appointments

## Tech Stack

- Python, Django 6.0.6, Django REST Framework 3.17
- SimpleJWT, django-cors-headers, drf-yasg (Swagger/OpenAPI)
- Database: SQLite by default for development; PostgreSQL supported via `psycopg2-binary` and settings configuration

## Getting Started

```bash
git clone https://github.com/utsho261/hospital_management.git
cd hospital_management
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

API documentation (Swagger UI) is available from the running server via drf-yasg.

## Author

**Utsho Roy** — Junior Backend Developer (Python, Django, DRF, PostgreSQL)

- Portfolio: https://utsho261.github.io/
- LinkedIn: https://www.linkedin.com/in/utshoroy261/
