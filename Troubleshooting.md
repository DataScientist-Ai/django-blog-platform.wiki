# Troubleshooting Guide

Common issues and solutions for BlogBuster. If you're stuck, check this guide first!

## 🚀 Installation Issues

### "ModuleNotFoundError" when running commands

**Problem**: `python manage.py runserver` fails with import errors.

**Solutions**:
1. **Activate virtual environment**:
   ```bash
   # Windows
   venv\Scripts\activate

   # macOS/Linux
   source venv/bin/activate
   ```

2. **Reinstall requirements**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Check Python version**:
   ```bash
   python --version  # Should be 3.8+
   ```

### Database connection errors

**Problem**: `python manage.py migrate` fails.

**Solutions**:
1. **Check database file permissions** (SQLite):
   ```bash
   # Windows - ensure write permissions on db.sqlite3
   # Linux/Mac - check file ownership
   ls -la db.sqlite3
   ```

2. **Reset database** (development only):
   ```bash
   rm db.sqlite3
   python manage.py migrate
   ```

3. **PostgreSQL issues**:
   - Verify database exists
   - Check connection credentials
   - Install psycopg2: `pip install psycopg2-binary`

### Static files not loading

**Problem**: CSS/JS/images don't load in browser.

**Solutions**:
1. **Collect static files**:
   ```bash
   python manage.py collectstatic
   ```

2. **Development server**:
   ```bash
   python manage.py runserver --insecure  # For debug only
   ```

3. **Check STATIC_URL** in settings.py:
   ```python
   STATIC_URL = '/static/'
   STATICFILES_DIRS = [BASE_DIR / 'static']
   ```

## 🔧 Admin Panel Issues

### Cannot log in to admin

**Problem**: Admin login fails.

**Solutions**:
1. **Create superuser**:
   ```bash
   python manage.py createsuperuser
   ```

2. **Reset password** (Django shell):
   ```python
   from django.contrib.auth import get_user_model
   User = get_user_model()
   user = User.objects.get(username='admin')
   user.set_password('newpassword')
   user.save()
   ```

3. **Check DEBUG settings** for error details

### Admin interface not styled

**Problem**: Admin looks plain/unstyled.

**Solutions**:
1. **Collect static files**:
   ```bash
   python manage.py collectstatic
   ```

2. **Check STATIC_URL** configuration

3. **Browser cache**: Hard refresh (Ctrl+F5)

### Model not showing in admin

**Problem**: Custom model doesn't appear in admin.

**Solutions**:
1. **Register model in admin.py**:
   ```python
   from django.contrib import admin
   from .models import YourModel

   @admin.register(YourModel)
   class YourModelAdmin(admin.ModelAdmin):
       pass
   ```

2. **Restart server** after changes

3. **Check import paths**

## 📝 Content Management Issues

### Images not uploading

**Problem**: Cannot upload images in admin.

**Solutions**:
1. **Check media directory permissions**:
   ```bash
   mkdir -p media
   chmod 755 media
   ```

2. **MEDIA_URL/MEDIA_ROOT** settings:
   ```python
   MEDIA_URL = '/media/'
   MEDIA_ROOT = BASE_DIR / 'media'
   ```

3. **Pillow installation**:
   ```bash
   pip install Pillow
   ```

### Posts not appearing on homepage

**Problem**: Published posts don't show up.

**Solutions**:
1. **Check publication status**:
   - Status should be "Published"
   - Publication date should be past

2. **Clear cache** if using caching

3. **Debug template**:
   ```django
   {% for post in posts %}
     {{ post.title }} - {{ post.status }}
   {% endfor %}
   ```

### Search not working

**Problem**: Search functionality broken.

**Solutions**:
1. **Rebuild search index** (if using search app)

2. **Check database content**:
   ```python
   Post.objects.filter(title__icontains='search_term')
   ```

3. **Template includes**:
   ```django
   {% include 'search_results.html' %}
   ```

## 🎨 Frontend/Styling Issues

### Tailwind CSS not working

**Problem**: Styles not applying.

**Solutions**:
1. **Build CSS** (if using custom build):
   ```bash
   npm run build  # or equivalent
   ```

2. **Include CSS in base.html**:
   ```html
   <link href="{% static 'css/main.css' %}" rel="stylesheet">
   ```

3. **Purge settings** - ensure classes aren't purged

### Widgets not displaying

**Problem**: Homepage/sidebar widgets missing.

**Solutions**:
1. **Check admin settings**:
   - Admin → Homepage Settings
   - Admin → Sidebar Widgets

2. **Context processor**:
   ```python
   # Check context_processors.py
   def homepage_widgets(request):
       return {'widget_data': get_widget_data()}
   ```

3. **Template includes**:
   ```django
   {% include 'partials/widgets/widget_name.html' %}
   ```

### Mobile responsiveness broken

**Problem**: Site doesn't work on mobile.

**Solutions**:
1. **Viewport meta tag**:
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1">
   ```

2. **Tailwind responsive classes**:
   ```html
   <div class="md:grid md:grid-cols-2">  <!-- Example -->
   ```

3. **Test with browser dev tools**

## 🚀 Deployment Issues

### 500 Internal Server Error

**Problem**: Site crashes in production.

**Solutions**:
1. **Check logs**:
   ```bash
   # Application logs
   tail -f /var/log/application.log

   # Web server logs
   tail -f /var/log/nginx/error.log
   ```

2. **DEBUG=False** in production

3. **ALLOWED_HOSTS** setting:
   ```python
   ALLOWED_HOSTS = ['yourdomain.com', 'www.yourdomain.com']
   ```

4. **Static files**:
   ```bash
   python manage.py collectstatic --noinput
   ```

### Static files not loading in production

**Problem**: CSS/JS missing on live site.

**Solutions**:
1. **Web server configuration** (nginx example):
   ```nginx
   location /static/ {
       alias /path/to/staticfiles/;
   }
   ```

2. **STATIC_ROOT** setting:
   ```python
   STATIC_ROOT = BASE_DIR / 'staticfiles'
   ```

3. **Whitenoise** (for simple deployments):
   ```python
   MIDDLEWARE = [
       'whitenoise.middleware.WhiteNoiseMiddleware',
       # ... other middleware
   ]
   ```

### Database connection fails in production

**Problem**: Cannot connect to production database.

**Solutions**:
1. **Environment variables**:
   ```bash
   export DATABASE_URL='postgresql://user:pass@host:port/db'
   ```

2. **Connection pooling** for high traffic

3. **SSL requirements** for cloud databases

## 🐳 Docker Issues

### Container won't start

**Problem**: `docker-compose up` fails.

**Solutions**:
1. **Check Docker logs**:
   ```bash
   docker-compose logs web
   ```

2. **Build issues**:
   ```bash
   docker-compose build --no-cache
   ```

3. **Port conflicts**:
   ```bash
   # Check what's using port 8000
   netstat -tulpn | grep :8000
   ```

### Database persistence

**Problem**: Data lost when container restarts.

**Solutions**:
1. **Named volumes** in docker-compose.yml:
   ```yaml
   volumes:
     - postgres_data:/var/lib/postgresql/data
   ```

2. **Bind mounts** for development:
   ```yaml
   volumes:
     - ./data:/app/data
   ```

## 🔍 Performance Issues

### Slow page loads

**Problem**: Site is sluggish.

**Solutions**:
1. **Database optimization**:
   ```python
   # Add indexes to frequently queried fields
   class Meta:
       indexes = [
           models.Index(fields=['published_date', 'status']),
       ]
   ```

2. **Caching**:
   ```python
   from django.core.cache import cache

   # Cache expensive queries
   posts = cache.get('homepage_posts')
   if not posts:
       posts = Post.objects.published()[:10]
       cache.set('homepage_posts', posts, 300)  # 5 minutes
   ```

3. **Static file optimization**:
   - Minify CSS/JS
   - Enable compression
   - Use CDN for assets

### High memory usage

**Problem**: Server running out of memory.

**Solutions**:
1. **Optimize queries**:
   ```python
   # Use select_related/prefetch_related
   posts = Post.objects.select_related('author', 'category').prefetch_related('tags')
   ```

2. **Pagination** for large lists

3. **Image optimization**:
   ```python
   # Use django-imagekit or similar for automatic resizing
   ```

## 🔧 Development Tools

### Django Debug Toolbar

Install for development debugging:
```bash
pip install django-debug-toolbar
```

Add to settings:
```python
INSTALLED_APPS = [
    'debug_toolbar',
    # ... other apps
]

MIDDLEWARE = [
    'debug_toolbar.middleware.DebugToolbarMiddleware',
    # ... other middleware
]
```

### Logging Configuration

Add detailed logging for troubleshooting:
```python
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'level': 'DEBUG',
            'class': 'logging.FileHandler',
            'filename': 'debug.log',
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': 'DEBUG',
            'propagate': True,
        },
    },
}
```

## 📞 Getting Help

If these solutions don't work:

1. **Check existing issues** on [GitHub Issues](https://github.com/DataScientist-Ai/django-blog-platform/issues)
2. **Create a new issue** with:
   - Error messages (full traceback)
   - Steps to reproduce
   - Your environment (OS, Python version, etc.)
   - Relevant code snippets
3. **Include logs** when possible
4. **Test with minimal setup** to isolate issues

---

**Still stuck?** The BlogBuster community is here to help! 🆘
