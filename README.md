# ApartmentHub

ApartmentHub is a full stack apartment rental management application built as a DBMS project. It connects tenant profiles, apartment units, lease agreements, rent, utility bills, security deposits, and maintenance requests in one relational database.

Tenants can view their rental records and raise maintenance requests. Administrators can manage records, generate monthly rent shares, create utility bills, verify reported payments, and update maintenance tickets.

## Live Demo

[Open ApartmentHub](https://apartment-hub-navy.vercel.app/)

## Features

- Tenant registration, sign-in, and optional rental profile setup
- Separate tenant and administrator interfaces
- Apartment units and shared lease agreements with multiple signatories
- Monthly rent and utility bill splitting into individual tenant shares
- Payment status tracking with change history
- Security deposit contributions and ledger entries
- Maintenance ticket creation, updates, and closure
- Administrator dashboards with counts, percentages, and ticket categories
- Search and management of tenant records

ApartmentHub records payments made outside the application and allows administrators to verify their status. It does not process bank transfers or online payments.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, CSS |
| Backend | Python, FastAPI |
| Database | MySQL-compatible relational database |
| Database access | SQLAlchemy, PyMySQL |
| Authentication | JWT tokens and bcrypt password hashing |

## Database Design

The ER model contains 13 entity types. The implemented relational schema contains 15 tables. Two tables, `lease_signatories` and `deposit_contributions`, represent many-to-many relationships from the ER model.

Primary keys identify records, while foreign keys connect tenants, units, leases, financial shares, tickets, and history logs. Separate share and log tables help avoid duplicated data and preserve the history of status changes.

## Project Structure

```text
apartment/
├── backend/
│   ├── app/
│   │   ├── routers/       # API endpoints
│   │   ├── database.py    # Database connection
│   │   ├── models.py      # SQLAlchemy models
│   │   └── main.py        # FastAPI application
│   ├── .env.example
│   └── requirements.txt
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/
    │   ├── services/
    │   └── AppV2.jsx
    └── package.json
```

## Run Locally

You need Python 3.11, Node.js, npm, and a running MySQL database.

### Backend

From the `backend` folder, create and activate a virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set your own values:

```text
DATABASE_URL=mysql+pymysql://USERNAME:PASSWORD@localhost:3306/apartment_portal_db
JWT_SECRET_KEY=YOUR_LONG_RANDOM_SECRET
ADMIN_EMAILS=YOUR_EXISTING_ADMIN_EMAIL
```

Create the `apartment_portal_db` database in MySQL if it does not exist. Then start the API:

```powershell
python -m uvicorn app.main:app --reload
```

The API runs at `http://127.0.0.1:8000`. Its interactive documentation is available at `http://127.0.0.1:8000/docs`.

The backend creates missing tables from its SQLAlchemy models at startup. This does not import existing records or perform schema migrations.

### Frontend

In a second terminal, run these commands from the `frontend` folder:

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite. During local development, Vite forwards `/api` requests to the backend on port `8000`.


## Author

Arushi Shandilya  
BTech CSE A