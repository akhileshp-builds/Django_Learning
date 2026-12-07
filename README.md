# Student Directory

A beginner-friendly Django project to understand the **MVT (Model–View–Template) architecture** through a practical Student Directory application.

## 🎯 Project Objective

Build a simple student management application with two main functionalities:

- **Create Student:** Add student name, age, and email.
- **List Students:** Display all registered students.

The purpose of this project is to learn Django fundamentals through practical implementation.

## 🛠️ Tech Stack

- Python
- Django
- SQLite
- HTML
- CSS
- Django Template Language (DTL)

## 📁 Project Structure

```text
student-directory/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── students/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
│
├── manage.py
└── README.md
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd student-directory
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

Windows:

```bash
venv\Scripts\activate
```

### 4. Install Django

```bash
pip install django
```

### 5. Check Django version

```bash
python -m django --version
```

### 6. Run database migrations

```bash
python manage.py migrate
```

### 7. Start the development server

```bash
python manage.py runserver
```

Open: http://127.0.0.1:8000/

## 🏗️ Django MVT Architecture

| Component | Responsibility                         |
| --------- | -------------------------------------- |
| Model     | Defines database structure and data    |
| View      | Handles requests and application logic |
| Template  | Displays information using HTML        |

### Request Flow

```text
Browser
   ↓
Project URLs
   ↓
App URLs
   ↓
View
   ↓
Model ↔ Database
   ↓
Template
   ↓
HTTP Response
   ↓
Browser
```

## 📚 Development Roadmap

- [x] Create Django project
- [x] Create Students app
- [x] Register app in settings.py
- [ ] Create Student model
- [ ] Perform database migrations
- [ ] Create student list view
- [ ] Create student registration view
- [ ] Create HTML templates
- [ ] Configure URL routing
- [ ] Test Create and List functionality

## 🎓 Learning Outcomes

By completing this project, you will understand:

1. Django project and app structure.
2. Models and database relationships.
3. Database migrations.
4. Function-based views.
5. Django templates.
6. URL routing.
7. How MVT architecture works in a real application.

---

**Project Name:** Student Directory  
**Purpose:** Django MVT practical learning project.
