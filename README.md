# 🎓 Placement Portal Application

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)

Students apply for campus jobs, recruiters review applications, and the placement cell approves drives. The Flask API checks academic eligibility and records application status. Redis and Celery handle background work such as CSV exports.

## Walk through a placement drive

Start with the [local setup](#run-locally) and use fictional student details. The demo companies and openings are sample records.

1. **Placement cell** — Sign in as the local administrator and inspect the list of drives. Check the minimum CGPA and eligible branches for one opening.
2. **Student** — Register a student, complete the academic profile and compare eligible drives. Apply to a matching opening and check the application status.
3. **Recruiter** — Sign in as the company that owns the drive, review the applicant and schedule an interview. Return to the student account to check the update.

| Area | Implementation |
| --- | --- |
| Eligibility and applications | [Student routes](backend/app/routes/student.py) |
| Candidate review | [Company routes](backend/app/routes/company.py) |
| Approvals and reporting | [Admin routes](backend/app/routes/admin.py) |
| Local example accounts | [Database seed](backend/seed.py) |
| Client and API connection | [Axios configuration](frontend/src/utils/api.js) |

PDF résumé feedback requires a Groq API key. Use a synthetic résumé when testing the external service.

## 🏗️ Architecture

The application is built on a modern decoupled architecture:

```mermaid
flowchart TB
    %% Entities
    User((Users))

    %% Frontend
    subgraph Frontend [Frontend - React + Vite]
        UI[User Interface\nReact Router, Bootstrap]
        State[State Management\nContext API]
        Client[API Client\nAxios]
    end

    %% Backend
    subgraph Backend [Backend - Flask]
        API[Flask REST API]
        Auth[JWT Auth\nFlask-JWT-Extended]
        Routes[Routes\nAdmin, Company, Student]
    end
    
    %% Async Workers
    subgraph Workers [Async Processing]
        Celery[Celery Worker]
    end

    %% Data Layer
    subgraph Data [Data & Caching Layer]
        DB[(Database\nSQLite/Postgres)]
        Redis[(Redis\nCache & Broker)]
    end

    %% Connections
    User -->|HTTPS| Frontend
    Client -->|REST API calls| API
    UI <--> State
    State <--> Client
    API <--> Auth
    API <--> Routes
    Routes -->|Read/Write| DB
    Routes -->|Cache Queries| Redis
    Routes -.->|Queue Task| Redis
    Celery -.->|Consume Task| Redis
    Celery -->|Update| DB
```

---

## 🌐 REST APIs Reference

| Endpoint | Method | Purpose | Authentication |
|---|---|---|---|
| `/api/auth/login` | `POST` | Authenticate credentials and return JWT bearer token | Public |
| `/api/auth/register/student` | `POST` | Register a new student profile | Public |
| `/api/admin/dashboard/stats` | `GET` | Retrieve overall placement telemetry statistics | JWT Required |
| `/api/company/drives/create` | `POST` | Publish high-impact placement drives | JWT Required |
| `/api/student/resume/parse` | `POST` | Execute Groq AI parsing on uploaded PDF resume | JWT Required |
| `/api/auth/notifications` | `GET` | Retrieve active user notifications | JWT Required |

---

## 🗄️ Database ERD (Entity-Relationship Diagram)

The application implements a strict 6-table relational database architecture powered by **SQLAlchemy ORM**:

```mermaid
erDiagram
    COMPANY ||--o{ PLACEMENT_DRIVE : "Creates / Posts"
    PLACEMENT_DRIVE ||--o{ APPLICATION : "Receives"
    PLACEMENT_DRIVE ||--o| INTERVIEW_SCHEDULE : "Organizes"
    STUDENT ||--o{ APPLICATION : "Submits"

    STUDENT {
        int id PK
        string name
        string roll_number
        float cgpa
        string branch
        string resume_url
        json skills
    }
    COMPANY {
        int id PK
        string name
        string industry
        string approval_status
    }
    PLACEMENT_DRIVE {
        int id PK
        int company_id FK
        string job_title
        float package_lpa
        float eligibility_cgpa
        date application_deadline
    }
    APPLICATION {
        int id PK
        int student_id FK
        int drive_id FK
        string status
        date applied_on
    }
    INTERVIEW_SCHEDULE {
        int id PK
        int drive_id FK
        date interview_date
        string interview_mode
        string location_or_link
    }
    NOTIFICATION {
        int id PK
        string title
        string message
        string category
        boolean is_read
        string role
        int user_id
    }
```

---

## Interface

The React client uses Bootstrap 5, shared dashboard layouts and a light/dark theme across student, recruiter and administrator views.

## Run locally

### Prerequisites
* [Node.js](https://nodejs.org/) (22.12 or newer)
* [Python](https://www.python.org/) (3.9+)
* [Redis](https://redis.io/) server running locally

### 1. Backend Setup

Open a terminal and navigate to the `backend` directory:
```bash
cd backend
```

Create and activate a Python virtual environment:
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

Install the required Python packages:
```bash
pip install -r requirements.txt
```

Set up your environment variables by creating a `.env` file in the `backend` directory (Required for AI Resume Parsing):
```env
# Get a free API key from https://console.groq.com/keys
GROQ_API_KEY=your_groq_api_key_here
```

Start the Flask backend server:
```bash
# By default, runs on http://localhost:5000
python run.py
```

### 2. Celery Worker (Optional for Async Tasks)
To process background tasks (like CSV exports or emails), start the Celery worker in a separate terminal:
```bash
cd backend
# Make sure your virtual env is activated
celery -A celery_worker.celery worker --loglevel=info -P solo
```
*(Ensure your Redis server is running, as Celery relies on it as the message broker).*

### 3. Local SMTP Debug Server (Diagnostics & Offline Development)
The local listener alone does not redirect email. Before starting Flask and Celery, set these values in the backend environment for both processes.

```dotenv
MAIL_SERVER=127.0.0.1
MAIL_PORT=1025
MAIL_USE_SSL=False
MAIL_USE_TLS=False
```

Start the listener in another terminal.
```bash
cd backend
python smtp_server.py
```
This starts a local mail capture server listening on `127.0.0.1:1025` which prints all email payloads to the terminal stdout.

### 4. Frontend Setup

Open a new terminal and navigate to the `frontend` directory:
```bash
cd frontend
```

Install the Node.js dependencies:
```bash
npm install
```

Start the Vite development server:
```bash
npm run dev
```
The frontend will typically be accessible at `http://localhost:5173`.

---

## 🔑 Demo Credentials & Pre-Seeded Data

The [Flask application](backend/app/__init__.py) creates tables and attempts to seed the database on startup. Use these accounts only with a local demo database.

| Role | Email | Password |
| --- | --- | --- |
| Placement administrator | `admin@placement.com` | `admin123` |
| Example recruiter | `hr@google.com` | `company123` |

Register a separate student account to test eligibility. If sign-in fails on the first run, check the Flask startup log for seeding errors.
