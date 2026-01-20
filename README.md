FastAPI Task Manager

A simple Task Manager web application built with FastAPI, SQLite, and a minimal HTML/CSS frontend.

It allows users to create, read, update, and delete tasks directly from a browser.

Features

Add new tasks with title and description

View all tasks

Mark tasks as completed

Delete tasks

Lightweight HTML/CSS frontend

Fully RESTful API

Uses SQLite for storage (no setup required)

Project Structure
fastapi_task_manager/
├─ app/
│  ├─ main.py          # FastAPI app and API routes
│  ├─ models.py        # SQLAlchemy models
│  ├─ schemas.py       # Pydantic schemas
│  ├─ crud.py          # CRUD functions
│  ├─ database.py      # Database connection
│  ├─ templates/
│  │   └─ index.html   # Frontend HTML
│  └─ static/
│      └─ style.css    # Frontend CSS
├─ requirements.txt    # Python dependencies
└─ README.md           # Project information

Installation

Clone the repository:

git clone <your-repo-url>
cd fastapi_task_manager


Create a virtual environment (optional but recommended):

python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows


Install dependencies:

pip install -r requirements.txt

Run the Project

Start the FastAPI server:

uvicorn app.main:app --reload


Open your browser at:

http://127.0.0.1:8000


You will see the Task Manager frontend.

API Endpoints
Method	Endpoint	Description
GET	/tasks	Get all tasks
POST	/tasks	Create a new task
PATCH	/tasks/{id}	Update a task (complete/edit)
DELETE	/tasks/{id}	Delete a task
Frontend

HTML file: app/templates/index.html

CSS file: app/static/style.css

Minimal design for adding, viewing, completing, and deleting tasks

Uses JavaScript fetch() to interact with FastAPI endpoints

Database

SQLite database: tasks.db (auto-created)

SQLAlchemy ORM used for database operations

No setup required, everything works out of the box

License

This project is open source and free to use.
