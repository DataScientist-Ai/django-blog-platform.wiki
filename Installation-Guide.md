# Installation Guide

This guide will walk you through setting up BlogBuster on your local machine for development.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8 or higher** - Download from [python.org](https://python.org)
- **pip** - Usually comes with Python
- **Git** - For cloning the repository
- **Virtual environment support** - Included with Python 3.3+

### Optional (but recommended):
- **Docker** - For containerized development
- **PostgreSQL** - For production-like database (SQLite works for development)

## 🚀 Quick Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/DataScientist-Ai/django-blog-platform.git
cd django-blog-platform
```

### Step 2: Set Up Virtual Environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python -m venv venv
source venv/bin/activate
```

**Expected output:**
```bash
(venv) $
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Database Setup

```bash
# Apply migrations
python manage.py migrate

# Create superuser account
python manage.py createsuperuser
```

Follow the prompts to create your admin account.

### Step 5: Load Demo Content (Optional)

```bash
# Seed demo content
python manage.py seed_demo_content

# Set up sidebar widgets
python manage.py seed_sidebar_widgets

# Assign demo images
python manage.py assign_dummy_images
```

### Step 6: Run Development Server

```bash
python manage.py runserver
```

### Step 7: Access Your Blog

- **Homepage**: http://127.0.0.1:8000/
- **Admin Panel**: http://127.0.0.1:8000/admin/

## 🐳 Docker Installation (Alternative)

If you prefer using Docker:

```bash
# Build and run with Docker Compose
docker-compose up --build

# Or build manually
docker build -t blogbuster .
docker run -p 8000:8000 blogbuster
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
DEBUG=True
SECRET_KEY=your-secret-key-here
DATABASE_URL=sqlite:///db.sqlite3
ALLOWED_HOSTS=localhost,127.0.0.1
```

### Database Configuration

For production, consider using PostgreSQL. Update `settings.py`:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'blogbuster',
        'USER': 'your_user',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

## 🧪 Testing Installation

### Run Tests

```bash
python manage.py test
```

### Check Admin Panel

1. Visit http://127.0.0.1:8000/admin/
2. Log in with your superuser credentials
3. Verify you can see all content models

### Create Test Content

1. Go to Admin → Posts → Add Post
2. Fill in title, content, and category
3. Publish and view on homepage

## 🐛 Troubleshooting

### Common Issues

**"Module not found" errors:**
- Ensure virtual environment is activated
- Reinstall requirements: `pip install -r requirements.txt`

**Database connection errors:**
- Check if migrations are applied: `python manage.py showmigrations`
- Reset database: `python manage.py migrate --run-syncdb`

**Static files not loading:**
- Run: `python manage.py collectstatic`

**Permission errors on Windows:**
- Run command prompt as Administrator
- Or use `python -m pip install` instead of `pip`

### Getting Help

- Check the [[Troubleshooting]] page for more solutions
- Open an issue on [GitHub](https://github.com/DataScientist-Ai/django-blog-platform/issues)
- Review the [ADMIN_GUIDE.md](https://github.com/DataScientist-Ai/django-blog-platform/blob/main/ADMIN_GUIDE.md)

## 🎯 Next Steps

Once installed, you can:
- [[Create your first post|First Steps]]
- [[Configure widgets|Widget Configuration]]
- [[Customize the theme|Themes and Styling]]
- [[Set up production deployment|Deployment Guide]]

---

**Installation complete?** Head to the [[Admin Panel Overview]] to start managing content!
