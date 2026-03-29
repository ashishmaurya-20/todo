# ✅ TaskFlow — Django Todo App

A full-featured Todo app built with Django. Includes user authentication, categories, priorities, due dates, search and filtering.

## 🚀 How to Run

```bash
# 1. Create virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

# 2. Install Django
pip install -r requirements.txt

# 3. Run migrations
python manage.py migrate

# 4. Create superuser (for admin panel)
python manage.py createsuperuser

# 5. Run the server
python manage.py runserver
```

Open → http://127.0.0.1:8000

Admin panel → http://127.0.0.1:8000/admin

## ✨ Features
- Register / Login / Logout
- Add, Edit, Delete tasks
- Mark tasks complete/incomplete
- Priority levels (High, Medium, Low)
- Categories with custom colors
- Due dates
- Search tasks
- Filter by status, priority, category
- Progress bar
- Stats dashboard
- Django Admin panel
