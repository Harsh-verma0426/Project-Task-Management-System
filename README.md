# TaskFlow - Project & Task Management System

A small web app to manage projects, tasks and team members.
Backend: FastAPI + SQLite. Frontend: plain HTML, CSS and JavaScript.
The backend also serves the frontend, so **one command runs everything**.

## Folder structure

```
Project-Task-Management-System/
├── backend/
│   ├── main.py        # all API endpoints + serves the frontend
│   └── schemas.py     # database tables (SQLite)
├── frontend/
│   ├── index.html     # login / register page
│   ├── app.html       # the app (dashboard, projects, tasks, team, my tasks, profile)
│   ├── app.js
│   └── style.css
├── requirements.txt
└── README.md
```

## Run it

```bash
pip install -r requirements.txt
python backend/main.py
```

(with uv: `uv add fastapi uvicorn bcrypt` once, then `uv run python backend/main.py`)

Open **http://localhost:8000**.
The API test page is at http://localhost:8000/docs

If you ever change the tables in `schemas.py`, stop the server and delete `backend/task.db` so it is created again.

## Roles

- The **first account** that signs up becomes the **Admin**. Everyone after is a **Member**.
- **Admin:** create / edit / delete projects, tasks and team members, assign tasks.
- **Member:** see everything, change the status of their own tasks, edit their own profile.

## Pages

| Page | What it does |
|---|---|
| Login / Sign Up | create an account, sign in |
| Dashboard | totals, recent projects with progress, overdue tasks |
| Projects | create, edit, delete, view a project (progress and its tasks) |
| Task Board | list view and board view (Pending / In Progress / Completed), filters, assign, create, edit, delete |
| Team Members | add, edit, delete, view a member and their tasks |
| My Tasks | tasks assigned to you, change their status |
| Profile | edit your own details |

## Deploy on Render

| Setting | Value |
|---|---|
| Build Command | `pip install -r requirements.txt` |
| Start Command | `python backend/main.py` |

- On the free plan the database file is wiped on every deploy / restart. Register your Admin account first after each deploy.
- To keep data permanently, add a Render Disk (for example mounted at `/var/data`) and set the environment variable `DB_PATH=/var/data/task.db`.
