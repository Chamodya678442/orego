# OREGO.lk

Hospital management system for government-based hospitals, built with a **Flask + PostgreSQL** backend and a **React + TypeScript (Material UI)** frontend.

## Project Structure

```text
orego/
├── orego-hospital-system/
│   ├── backend/          # Flask REST API, SQLAlchemy models & migrations
│   └── frontend/         # React + TypeScript UI (Material UI)
├── .gitignore
└── README.md
```

## Prerequisites

Make sure the following are installed before starting:

- **Python** 3.11+
- **Node.js** 18+ and **npm**
- **PostgreSQL** (running locally on port `5432`)
- **Git**

---

## Step-by-Step Setup

### 1. Clone the repository

```powershell
git clone https://github.com/Chamodya678442/orego.git
cd orego
```

### 2. Create the PostgreSQL database

Make sure the PostgreSQL service is running (on Windows, check **Services** → `services.msc`), then open a terminal and create the database:

```powershell
psql -U postgres
```

Inside the `psql` prompt:

```sql
CREATE DATABASE orego_hospital;
\q
```

### 3. Configure and start the Backend

Open **Terminal 1**:

```powershell
cd orego-hospital-system/backend

# Create a virtual environment
python -m venv venv

# Activate the virtual environment (Windows PowerShell)
.\venv\Scripts\Activate.ps1

# On macOS / Linux use instead:
# source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt
```

> **Windows PowerShell tip:** If `Activate.ps1` is blocked by execution policy, run:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```

#### Create the backend `.env` file

Create `orego-hospital-system/backend/.env` (this file is gitignored and should never be committed) with your local settings:

```env
FLASK_APP=run.py
FLASK_ENV=development
SECRET_KEY=replace-with-a-strong-secret-key
JWT_SECRET_KEY=replace-with-a-strong-jwt-secret-key
DATABASE_URL=postgresql://postgres:YOUR_POSTGRES_PASSWORD@localhost:5432/orego_hospital
CORS_ORIGINS=http://localhost:3000
```

Replace `YOUR_POSTGRES_PASSWORD` with your PostgreSQL password and use strong random values for `SECRET_KEY` and `JWT_SECRET_KEY`.

#### Apply database migrations

```powershell
flask db upgrade
```

To verify migrations are up to date:

```powershell
flask db current
flask db heads
```

#### (Optional) Seed default accounts

If your database is empty, you can create an admin account and sample role accounts:

```powershell
python create_admin.py
python create_test_users.py
```

Default seeded credentials:

| Role | Username | Password |
| --- | --- | --- |
| Admin | `admin` | `admin123` |
| Doctor | `doctor1` | `doctor123` |
| Nurse | `nurse1` | `nurse123` |
| Patient | `patient1` | `patient123` |
| Staff | `staff1` | `staff123` |

> Change these passwords before using the system outside local development.

#### Run the backend server

```powershell
python run.py
```

The backend API will be running at **http://localhost:5000**.

---

### 4. Install and start the Frontend

Keep Terminal 1 running, and open **Terminal 2**:

```powershell
cd orego-hospital-system/frontend

# Install dependencies
npm install

# Start the React development server
npm start
```

The frontend will open automatically at **http://localhost:3000** and proxy API requests to `http://localhost:5000`.

---

## Common Issues & Troubleshooting

- **`flask` is not recognized**
  Make sure you are inside `orego-hospital-system/backend` and your virtual environment is activated (`(venv)` should appear at the start of the prompt).

- **`Can't locate revision identified by '...'` on `flask db current`**
  Your existing PostgreSQL database was stamped with an older migration revision than what is in `migrations/versions/`.
  - First try `python run.py` — if your tables already match the models, the app will work without resetting anything.
  - To align Alembic with the current local migration without deleting data, run `flask db stamp head`.

- **Database connection fails**
  - Verify PostgreSQL is running.
  - Double-check `DATABASE_URL` (username, password, host, port, and database name) in `orego-hospital-system/backend/.env`.

- **Frontend cannot reach the backend**
  - Confirm Terminal 1 is running on `http://localhost:5000`.
  - Confirm `CORS_ORIGINS` in `.env` includes `http://localhost:3000`.

- **Port `3000` or `5000` is already in use**
  Stop the process using that port or run the server on a different port.

---

## Additional Documentation

See [orego-hospital-system/README.md](orego-hospital-system/README.md) for the API endpoint list and feature overview.
