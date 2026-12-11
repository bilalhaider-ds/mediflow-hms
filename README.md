# MediFlow HMS

MediFlow HMS is a hospital-management web application with a Django REST Framework API and a React frontend. It brings patient administration and clinical workflows together with billing, pharmacy, staff, and operational tools.

## Features

- JWT sign-in with role-aware frontend navigation for administrators, doctors, receptionists, pharmacists, lab technicians, and patients.
- Patient records, appointments, doctor schedules, consultations, prescriptions, vitals, and lab orders.
- Inpatient wards, beds, admissions, and operating-theatre scheduling.
- Invoices, payments, pharmacy inventory and dispensing, supplier ledgers, attendance, and payroll.
- Branch and hospital settings, audit logs, reporting, notifications, and telemedicine room creation.
- Patient portal, lobby kiosk, and an IndexedDB-based offline queue.

## Technology

- **Backend:** Python 3.11, Django 4.2, Django REST Framework, SimpleJWT
- **Frontend:** React 19, Vite 8, React Router, Tailwind CSS
- **Database:** SQLite by default; PostgreSQL can be configured
- **Other integrations:** Celery/Redis, Twilio, Daily.co, and ReportLab

## Requirements

- Python 3.11+
- Node.js and npm
- Git
- Redis if you want to run the Celery background worker or scheduler

## Local development

Run the backend and frontend in separate terminals.

### 1. Configure and run the backend

```bash
git clone https://github.com/bilalhaider-ds/mediflow-hms.git
cd mediflow-hms/backend

python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
cp .env.example .env
```

Set `DJANGO_SECRET_KEY` in `backend/.env` before starting Django. The settings require this value even in development. Then initialize the database and run the API:

```bash
python manage.py migrate
python manage.py runserver
```

The API is available at `http://localhost:8000/`; the API routes are under `/api/`. To create an administrator interactively, run `python manage.py createsuperuser`.

The default database is SQLite at `backend/db.sqlite3`. Set `DATABASE_URL` to use a PostgreSQL connection URL, or set `DB_NAME` and `DB_USER` (with the matching password and host settings) to configure PostgreSQL directly. `DATABASE_URL` takes precedence over the individual database variables.

### 2. Configure and run the frontend

In another terminal:

```bash
cd mediflow-hms/frontend
npm ci
cp .env.example .env
npm run dev
```

Set `VITE_API_URL=http://localhost:8000/api` in `frontend/.env` if it is not already set. Vite prints the local frontend URL when it starts (normally `http://localhost:5173`).

### Optional demo accounts

For a local development database only, `python seed_demo_users.py` from the `backend/` directory creates sample users and basic reference data. The seeded accounts use the password `password` (`admin`, `receptionist`, and `doctor_ahmad`). These credentials are not secure and must never be used in a deployed environment.

## API overview

The API uses JWT bearer authentication for protected endpoints. Sign in at `POST /api/auth/login/` and refresh tokens at `POST /api/auth/refresh/`. The backend exposes resources under `/api/`, including:

| Area | Example routes |
|---|---|
| Identity and organization | `/api/auth/users/`, `/api/branches/`, `/api/settings/hospital/` |
| Patients and clinical care | `/api/patients/`, `/api/appointments/`, `/api/prescriptions/`, `/api/lab-orders/`, `/api/vitals/` |
| Inpatient and theatres | `/api/wards/`, `/api/beds/`, `/api/bed-admissions/`, `/api/ot-bookings/` |
| Billing and workforce | `/api/invoices/`, `/api/billing/panels/`, `/api/hr/attendance/`, `/api/hr/payroll/` |
| Pharmacy and operations | `/api/pharmacy/medicines/`, `/api/pharmacy/batches/`, `/api/audit/logs/`, `/api/notifications/` |

Most list endpoints use page-number pagination (20 records per page by default).

## Configuration and integrations

The backend reads environment settings from `backend/.env.example`; the frontend template is `frontend/.env.example`. Important backend variables include:

- `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `ALLOWED_HOSTS`, and `CORS_ALLOWED_ORIGINS`
- `DATABASE_URL` or the `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, and `DB_PORT` settings
- `CELERY_BROKER_URL` and `CELERY_RESULT_BACKEND` for background jobs
- `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, and `TWILIO_WHATSAPP_FROM` for WhatsApp notifications
- `DAILY_API_KEY` for telemedicine room creation

Integrations that need credentials will not be fully available until their corresponding values and services are configured. Keep secrets in environment configuration; do not commit populated `.env` files.

## Checks

From `backend/`:

```bash
python manage.py test
```

From `frontend/`:

```bash
npm run lint
npm run build
```

## Deployment

The root `Dockerfile` packages the Django backend and serves it with Gunicorn on port `7860`. The frontend is a separate Vite application and needs its own build and hosting configuration. Configure production secrets, allowed hosts, CORS origins, and a persistent production database before deployment; do not use the demo accounts or development defaults.

## Security and production use

This repository is an application codebase, not a certification of compliance or a substitute for a production security and privacy review. It processes sensitive health information; review access controls, deployment configuration, backups, audit requirements, and applicable regulations before using it with real patient data.