# Development Guide

Contribute to BlogBuster's development! This guide covers the development workflow, coding standards, and contribution process.

## 🚀 Getting Started

### Development Environment Setup

#### Prerequisites
- Python 3.8+
- Git
- Virtual environment support
- Code editor (VS Code, PyCharm, etc.)

#### Clone and Setup
```bash
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/yourusername/blogbuster.git
cd blogbuster

# Create virtual environment
python -m venv venv

# Activate environment
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install -r requirements-dev.txt

# Database setup
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Load demo data
python manage.py seed_demo_content
python manage.py seed_sidebar_widgets

# Run development server
python manage.py runserver
```

### Project Structure
```
blogbuster/
├── blog_buster/              # Main Django app
│   ├── migrations/          # Database migrations
│   ├── management/          # Custom management commands
│   ├── models.py            # Data models
│   ├── views.py             # Business logic
│   ├── admin.py             # Admin interface
│   ├── forms.py             # Django forms
│   └── tests.py             # Unit tests
├── blogbuster/              # Django project settings
│   ├── settings/            # Environment-specific settings
│   ├── urls.py              # URL routing
│   └── wsgi.py              # WSGI configuration
├── templates/               # HTML templates
├── static/                  # CSS, JS, images
├── docs/                    # Documentation
└── scripts/                 # Development scripts
```

## 💻 Development Workflow

### Git Workflow

#### Branch Naming Convention
```bash
# Feature branches
feature/add-user-profiles
feature/improve-seo-optimization

# Bug fixes
fix/login-validation-error
fix/mobile-responsive-issue

# Documentation
docs/update-installation-guide
docs/add-api-reference
```

#### Commit Message Format
```
type(scope): description

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation
- style: Code style changes
- refactor: Code refactoring
- test: Testing
- chore: Maintenance

Examples:
feat(auth): add social login support
fix(admin): resolve category deletion bug
docs(readme): update installation instructions
```

#### Pull Request Process
1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Write tests first (TDD approach)
   - Follow coding standards
   - Update documentation

3. **Run Tests**
   ```bash
   python manage.py test
   # Run with coverage
   coverage run manage.py test
   coverage report
   ```

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add user profile functionality"
   ```

5. **Push and Create PR**
   ```bash
   git push origin feature/your-feature-name
   # Create PR on GitHub
   ```

### Code Quality

#### Linting and Formatting
```bash
# Install development tools
pip install black flake8 isort mypy

# Format code
black .

# Sort imports
isort .

# Lint code
flake8 .

# Type checking
mypy blog_buster/
```

#### Pre-commit Hooks
Create `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files

  - repo: https://github.com/psf/black
    rev: 23.7.0
    hooks:
      - id: black

  - repo: https://github.com/pycqa/isort
    rev: 5.12.0
    hooks:
      - id: isort

  - repo: https://github.com/pycqa/flake8
    rev: 6.0.0
    hooks:
      - id: flake8
```

Install hooks:
```bash
pip install pre-commit
pre-commit install
```

## 🧪 Testing

### Test Structure
```
blog_buster/tests/
├── __init__.py
├── test_models.py      # Model tests
├── test_views.py       # View tests
├── test_forms.py       # Form tests
├── test_admin.py       # Admin interface tests
├── test_utils.py       # Utility function tests
└── test_integration.py # Integration tests
```

### Writing Tests
```python
# test_models.py
from django.test import TestCase
from blog_buster.models import Post, Category

class PostModelTest(TestCase):
    def setUp(self):
        self.category = Category.objects.create(
            name="Technology",
            slug="technology"
        )

    def test_post_creation(self):
        post = Post.objects.create(
            title="Test Post",
            content="Test content",
            category=self.category,
            status="published"
        )

        self.assertEqual(post.title, "Test Post")
        self.assertEqual(post.slug, "test-post")
        self.assertTrue(post.published_date)

    def test_post_str_method(self):
        post = Post.objects.create(
            title="Test Post",
            content="Content",
            category=self.category
        )
        self.assertEqual(str(post), "Test Post")
```

### Running Tests
```bash
# Run all tests
python manage.py test

# Run specific app tests
python manage.py test blog_buster

# Run specific test class
python manage.py test blog_buster.tests.test_models.PostModelTest

# Run specific test method
python manage.py test blog_buster.tests.test_models.PostModelTest.test_post_creation

# Run with coverage
coverage run manage.py test
coverage html  # Generate HTML report
```

### Test Coverage Goals
- **Models**: 100% coverage
- **Views**: 90%+ coverage
- **Forms**: 95%+ coverage
- **Overall**: 85%+ coverage

## 📝 Documentation

### Code Documentation

#### Docstrings
```python
def get_published_posts(category=None, limit=10):
    """
    Retrieve published posts with optional filtering.

    Args:
        category (Category, optional): Filter by specific category
        limit (int): Maximum number of posts to return

    Returns:
        QuerySet: Published posts ordered by date

    Example:
        >>> posts = get_published_posts(category=tech_category, limit=5)
        >>> len(posts)
        5
    """
    queryset = Post.objects.published()

    if category:
        queryset = queryset.filter(category=category)

    return queryset[:limit]
```

#### Inline Comments
```python
# Good comment explains why, not what
posts = Post.objects.published()  # Only show published posts to maintain content quality

# Avoid obvious comments
posts = Post.objects.all()  # Get all posts
```

### API Documentation

#### REST API Documentation
```python
from drf_yasg.utils import swagger_auto_schema
from rest_framework import status

class PostViewSet(viewsets.ModelViewSet):
    queryset = Post.objects.published()
    serializer_class = PostSerializer

    @swagger_auto_schema(
        operation_description="Retrieve a list of published posts",
        responses={
            200: PostSerializer(many=True),
            400: "Bad Request"
        }
    )
    def list(self, request, *args, **kwargs):
        return super().list(request, *args, **kwargs)
```

## 🔧 Database Migrations

### Creating Migrations
```bash
# After model changes
python manage.py makemigrations

# Specify app
python manage.py makemigrations blog_buster

# Create empty migration for data changes
python manage.py makemigrations --empty blog_buster
```

### Migration Best Practices
```python
# migrations/0004_add_post_view_count.py
from django.db import migrations, models

def add_view_counts(apps, schema_editor):
    """Add initial view counts to existing posts."""
    Post = apps.get_model('blog_buster', 'Post')

    # Add view counts based on publication date
    for post in Post.objects.all():
        # Newer posts get higher initial counts
        days_old = (timezone.now().date() - post.published_date.date()).days
        initial_views = max(0, 100 - days_old)  # Simple algorithm
        post.view_count = initial_views
        post.save()

class Migration(migrations.Migration):
    dependencies = [
        ('blog_buster', '0003_auto_20231201_1200'),
    ]

    operations = [
        migrations.AddField(
            model_name='post',
            name='view_count',
            field=models.PositiveIntegerField(default=0),
        ),
        migrations.RunPython(add_view_counts, migrations.RunPython.noop),
    ]
```

## 🚀 Deployment

### Environment Configuration

#### Settings Management
```python
# blogbuster/settings/__init__.py
import os

# Determine environment
ENVIRONMENT = os.getenv('DJANGO_ENV', 'development')

if ENVIRONMENT == 'production':
    from .production import *
elif ENVIRONMENT == 'staging':
    from .staging import *
else:
    from .development import *
```

#### Environment Variables
```bash
# .env.example
DEBUG=True
SECRET_KEY=your-secret-key
DATABASE_URL=sqlite:///db.sqlite3
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
```

### CI/CD Pipeline

#### GitHub Actions Workflow
```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: [3.8, 3.9, '3.10', '3.11']

    steps:
    - uses: actions/checkout@v3
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install -r requirements-dev.txt

    - name: Run tests
      run: |
        python manage.py test --verbosity=2
        coverage run manage.py test
        coverage xml

    - name: Upload coverage
      uses: codecov/codecov-action@v3
```

## 🤝 Contributing Guidelines

### Issue Reporting

#### Bug Reports
**Title**: `Bug: Login form validation fails on mobile devices`

**Description**:
```
## Expected Behavior
Login form should validate and submit on mobile devices

## Actual Behavior
Form shows validation errors even with correct credentials

## Steps to Reproduce
1. Open login page on mobile browser
2. Enter valid credentials
3. Click "Login" button
4. See validation errors

## Environment
- Browser: Safari iOS 16.1
- Device: iPhone 13
- Django version: 4.2
- Python version: 3.11
```

#### Feature Requests
**Title**: `Feature: Add dark mode support`

**Description**:
```
## Problem
Users have requested dark mode for better readability in low-light conditions

## Solution
Implement system preference detection and manual toggle for dark mode

## Benefits
- Better user experience
- Accessibility improvement
- Modern UI trend

## Implementation Ideas
- CSS custom properties for theme variables
- JavaScript for theme switching
- Local storage for user preference
```

### Code Review Process

#### Review Checklist
- [ ] **Functionality**: Does the code work as expected?
- [ ] **Tests**: Are there adequate tests? Do they pass?
- [ ] **Documentation**: Is code documented? Are docs updated?
- [ ] **Style**: Does code follow project conventions?
- [ ] **Performance**: Any performance implications?
- [ ] **Security**: Any security concerns?
- [ ] **Compatibility**: Works on supported platforms?

#### Review Comments
```markdown
<!-- Good review comment -->
🔧 **Suggestion**: Consider using `select_related()` to reduce database queries

```python
# Instead of:
posts = Post.objects.filter(category=category)

# Use:
posts = Post.objects.select_related('author').filter(category=category)
```

<!-- Constructive feedback -->
❓ **Question**: Why did you choose this approach over the existing utility function?
```

## 📚 Resources

### Learning Resources
- **Django Documentation**: https://docs.djangoproject.com/
- **Django REST Framework**: https://www.django-rest-framework.org/
- **Django Testing**: https://docs.djangoproject.com/en/stable/topics/testing/
- **Git Workflow**: https://www.atlassian.com/git/tutorials/comparing-workflows

### Development Tools
- **Black**: Code formatting
- **Flake8**: Linting
- **MyPy**: Type checking
- **Coverage.py**: Test coverage
- **Pre-commit**: Git hooks

### Community
- **Django Forum**: https://forum.djangoproject.com/
- **Reddit r/django**: https://reddit.com/r/django
- **Discord Communities**: Various Django Discord servers

---

**Ready to contribute?** Check the [GitHub Issues](https://github.com/DataScientist-Ai/django-blog-platform/issues) for good first issues or open a new issue to discuss your ideas!
