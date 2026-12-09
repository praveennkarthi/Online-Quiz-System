# Online Quiz System

A Django web application for taking online quizzes and exams. Users can register, log in, attempt quizzes and see their scores. Admins manage quizzes and questions from the Django admin panel.

**Tech stack:** Python, Django, MySQL, HTML, CSS, JavaScript

## Features
- User registration, login and logout
- Take quizzes and view results
- Admin panel to add, edit and delete quizzes, questions and options
- MySQL database with environment-based configuration (no passwords in code)

## Prerequisites
- Python 3.10 or newer
- MySQL Server 8.x (and MySQL Workbench or the `mysql` command line)
- Git


## Setup

### 1. Clone the repository

```bash
git clone https://github.com/praveennkarthi/Online-Quiz-System.git
cd Online-Quiz-System
```

### 2. Activate virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Create MySQL database

Run in MySQL Workbench:

```sql
CREATE DATABASE quizsystem
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

### 5. Configure environment variables

Create a `.env` file in the project root:

```env
DB_NAME=quizsystem
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_HOST=localhost
DB_PORT=3306
```

Never upload your `.env` file to GitHub.

### 6. Apply migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create admin account

```bash
python manage.py createsuperuser
```

### 8. Run the server

```bash
python manage.py runserver
```

Open: http://127.0.0.1:8000/

Admin: http://127.0.0.1:8000/admin/


## Project structure
```
Online-Quiz-System/
  manage.py
  requirements.txt
  .env.example
  quizproject/     project settings and URLs
  quiz/            quiz app (models, views, templates)
```

## Database
The project uses MySQL. Connection details are read from the `.env` file in `quizproject/settings.py` using `python-dotenv`. PyMySQL is used as the MySQL driver, so no C compiler is needed on Windows.

## Troubleshooting
| Problem | Fix |
|---|---|
| `Access denied for user 'root'` | `DB_PASSWORD` in `.env` does not match your MySQL password |
| `Unknown database 'quizdb'` | Create the database (step 3) |
| `Can't connect to MySQL server` | Start the MySQL80 service in Windows Services |
| `No module named 'dotenv'` or `pymysql` | Run `python -m pip install -r requirements.txt` |

