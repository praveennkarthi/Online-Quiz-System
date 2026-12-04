# Online Quiz System 📝

A Django-based online quiz and exam web application where users can register, take quizzes, and view their scores instantly.

## Features

- User signup, login and logout
- Multiple-choice quiz questions
- Automatic score calculation
- Result page after quiz submission
- Admin panel to add and manage quizzes, questions and options

## Tech Stack

- **Backend:** Python, Django
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript, Bootstrap

## Project Structure

```
Online-Quiz/
├── quiz_project/
│   ├── quiz_project/    # project settings and urls
│   ├── quiz/            # main app (models, views, templates)
│   └── manage.py
└── README.md
```

## Installation and Setup

1. Clone the repository
   ```bash
   git clone https://github.com/praveennkarthi/Online-Quiz.git
   cd Online-Quiz/quiz_project
   ```

2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

3. Install Django
   ```bash
   pip install django
   ```

4. Run migrations
   ```bash
   python manage.py migrate
   ```

5. Create a superuser for the admin panel
   ```bash
   python manage.py createsuperuser
   ```

6. Start the server
   ```bash
   python manage.py runserver
   ```

7. Open `http://127.0.0.1:8000/` in your browser

## Admin Panel

Go to `http://127.0.0.1:8000/admin/` and log in with the superuser account to add quizzes, questions and answer options.

## Screenshots

### Home Page
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/48cd5b3e-bda6-49f4-8261-b0e736bf19b8" />
http://127.0.0.1:8000/

### Quiz Page
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/02571bfe-33c1-4e78-b89d-04d98ae64b59" />
http://127.0.0.1:8000/quiz/1/

### Result Page
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/17c73054-d88e-4954-9b10-0077c6c20027" />
http://127.0.0.1:8000/result/8/

## Author

**Praveen K** – Bangalore
GitHub: [praveennkarthi](https://github.com/praveennkarthi)
