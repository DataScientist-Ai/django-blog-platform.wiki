# Deployment Guide

Learn how to deploy BlogBuster to production environments for a live blog that can handle real traffic.

## 🎯 Deployment Options

### Quick Reference

| Method | Difficulty | Cost | Best For |
|--------|------------|------|----------|
| **Heroku** | Easy | Free/Paid | Quick prototyping |
| **DigitalOcean** | Medium | $5-50/month | Small-medium blogs |
| **AWS** | Hard | Variable | High-traffic sites |
| **Docker** | Medium | Variable | Full control |

## 🚀 Heroku Deployment (Easiest)

### Prerequisites
- Heroku account ([heroku.com](https://heroku.com))
- Git repository
- Heroku CLI installed

### Step 1: Prepare Your App

Create `Procfile` in project root:
```
web: gunicorn blogbuster.wsgi --log-file -
```

Create `runtime.txt`:
```
python-3.11.4
```

Update `settings.py` for production:
```python
import os

DEBUG = False
SECRET_KEY = os.environ.get('SECRET_KEY')

ALLOWED_HOSTS = [
    'your-app-name.herokuapp.com',
    '.herokuapp.com'
]

# Database
import dj_database_url
DATABASES = {
    'default': dj_database_url.config(default='sqlite:///db.sqlite3')
}

# Static files
STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')

# Whitenoise for static files
MIDDLEWARE.insert(1, 'whitenoise.middleware.WhiteNoiseMiddleware')

STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```

### Step 2: Deploy

```bash
# Install Heroku CLI and login
heroku login

# Create Heroku app
heroku create your-blogbuster-app

# Add PostgreSQL database
heroku addons:create heroku-postgresql:hobby-dev

# Set environment variables
heroku config:set SECRET_KEY=your-secret-key-here
heroku config:set DEBUG=False

# Deploy
git push heroku main

# Run migrations
heroku run python manage.py migrate

# Create superuser
heroku run python manage.py createsuperuser

# Open your app
heroku open
```

### Step 3: Domain Setup (Optional)

```bash
# Add custom domain
heroku domains:add www.yourdomain.com

# Configure DNS (point to Heroku's DNS target)
# Check with: heroku domains
```

## 🐳 Docker Deployment

### Using Docker Compose (Recommended)

#### Production docker-compose.yml

```yaml
version: '3.8'

services:
  web:
    build: .
    command: gunicorn blogbuster.wsgi:application --bind 0.0.0.0:8000
    volumes:
      - static_volume:/home/app/web/staticfiles
      - media_volume:/home/app/web/media
    expose:
      - 8000
    environment:
      - DEBUG=False
      - SECRET_KEY=your-production-secret-key
      - DATABASE_URL=postgresql://blogbuster:password@db:5432/blogbuster
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:15
    volumes:
      - postgres_data:/var/lib/postgresql/data/
    environment:
      - POSTGRES_DB=blogbuster
      - POSTGRES_USER=blogbuster
      - POSTGRES_PASSWORD=password
    restart: unless-stopped

  nginx:
    build: ./nginx
    volumes:
      - static_volume:/home/app/web/staticfiles
      - media_volume:/home/app/web/media
    ports:
      - "80:80"
    depends_on:
      - web
    restart: unless-stopped

volumes:
  postgres_data:
  static_volume:
  media_volume:
```

#### Nginx Configuration

Create `nginx/Dockerfile`:
```dockerfile
FROM nginx:1.23-alpine

COPY nginx.conf /etc/nginx/nginx.conf
```

Create `nginx/nginx.conf`:
```nginx
events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    upstream app {
        server web:8000;
    }

    server {
        listen 80;
        server_name yourdomain.com www.yourdomain.com;

        location / {
            proxy_pass http://app;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $host;
            proxy_redirect off;
        }

        location /static/ {
            alias /home/app/web/staticfiles/;
            expires 1y;
            add_header Cache-Control "public, immutable";
        }

        location /media/ {
            alias /home/app/web/media/;
            expires 30d;
            add_header Cache-Control "public";
        }
    }
}
```

### Step-by-Step Docker Deployment

#### 1. Prepare Production Settings

Create `blogbuster/settings/production.py`:
```python
from .base import *

DEBUG = False
SECRET_KEY = os.environ.get('SECRET_KEY')

ALLOWED_HOSTS = [
    'yourdomain.com',
    'www.yourdomain.com',
    'server-ip'
]

# Database
DATABASES = {
    'default': dj_database_url.config(
        default='sqlite:///db.sqlite3',
        conn_max_age=600
    )
}

# Security
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True

# Static files
STATIC_URL = '/static/'
STATIC_ROOT = '/home/app/web/staticfiles'

MIDDLEWARE.insert(1, 'whitenoise.middleware.WhiteNoiseMiddleware')
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'

# Email
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = os.environ.get('EMAIL_USER')
EMAIL_HOST_PASSWORD = os.environ.get('EMAIL_PASSWORD')
```

#### 2. Environment Variables

Create `.env.prod`:
```bash
SECRET_KEY=your-production-secret-key
DEBUG=False
DATABASE_URL=postgresql://blogbuster:password@db:5432/blogbuster
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
```

#### 3. Deploy to Server

```bash
# On your server
git clone https://github.com/yourusername/blogbuster.git
cd blogbuster

# Copy environment file
cp .env.example .env.prod

# Build and run
docker-compose -f docker-compose.prod.yml up -d --build

# Run migrations
docker-compose -f docker-compose.prod.yml exec web python manage.py migrate

# Collect static files
docker-compose -f docker-compose.prod.yml exec web python manage.py collectstatic --noinput

# Create superuser
docker-compose -f docker-compose.prod.yml exec web python manage.py createsuperuser
```

## ☁️ DigitalOcean Deployment

### App Platform (Easiest)

1. **Connect Repository**
   - Go to DigitalOcean App Platform
   - Connect your GitHub repository
   - Select BlogBuster project

2. **Configure App**
   - **Runtime**: Python 3.11
   - **Build Command**: `./build.sh`
   - **Run Command**: `gunicorn blogbuster.wsgi`
   - **Environment Variables**:
     - `DEBUG=False`
     - `SECRET_KEY=your-secret-key`
     - `DATABASE_URL=${db.DATABASE_URL}`

3. **Database Setup**
   - Add PostgreSQL database
   - Choose development plan ($7/month)

4. **Domain Setup**
   - Add custom domain
   - Configure DNS records

### Droplet Deployment (Full Control)

#### Server Setup
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install required packages
sudo apt install python3 python3-pip postgresql nginx redis-server -y

# Install pipenv
pip3 install pipenv
```

#### Application Setup
```bash
# Clone repository
git clone https://github.com/yourusername/blogbuster.git
cd blogbuster

# Install dependencies
pipenv install --deploy

# Environment variables
export SECRET_KEY=your-secret-key
export DEBUG=False
export DATABASE_URL=postgresql://blogbuster:password@localhost/blogbuster

# Database setup
sudo -u postgres createdb blogbuster
sudo -u postgres createuser blogbuster
sudo -u postgres psql -c "ALTER USER blogbuster PASSWORD 'password';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE blogbuster TO blogbuster;"

# Run migrations
pipenv run python manage.py migrate

# Collect static files
pipenv run python manage.py collectstatic --noinput

# Create superuser
pipenv run python manage.py createsuperuser
```

#### Gunicorn Setup
```bash
# Install gunicorn
pipenv install gunicorn

# Create systemd service
sudo nano /etc/systemd/system/blogbuster.service
```

Add to service file:
```ini
[Unit]
Description=BlogBuster Django App
After=network.target

[Service]
User=your-user
Group=www-data
WorkingDirectory=/home/your-user/blogbuster
Environment="PATH=/home/your-user/.local/share/virtualenvs/blogbuster/bin"
ExecStart=/home/your-user/.local/share/virtualenvs/blogbuster/bin/gunicorn --workers 3 --bind unix:/home/your-user/blogbuster/blogbuster.sock blogbuster.wsgi:application

[Install]
WantedBy=multi-user.target
```

```bash
# Enable and start service
sudo systemctl enable blogbuster
sudo systemctl start blogbuster
```

#### Nginx Configuration
```bash
sudo nano /etc/nginx/sites-available/blogbuster
```

Add configuration:
```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    location = /favicon.ico { access_log off; log_not_found off; }

    location /static/ {
        alias /home/your-user/blogbuster/staticfiles/;
    }

    location /media/ {
        alias /home/your-user/blogbuster/media/;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/your-user/blogbuster/blogbuster.sock;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/blogbuster /etc/nginx/sites-enabled
sudo nginx -t
sudo systemctl reload nginx
```

#### SSL with Let's Encrypt
```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx -y

# Get SSL certificate
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

## 🔧 Post-Deployment Checklist

### Security
- [ ] Change default admin URL (optional)
- [ ] Set up regular backups
- [ ] Configure firewall (ufw)
- [ ] Enable fail2ban
- [ ] Set up monitoring (optional)

### Performance
- [ ] Enable gzip compression
- [ ] Set up CDN for static files (optional)
- [ ] Configure caching headers
- [ ] Optimize database queries
- [ ] Set up monitoring

### SEO & Analytics
- [ ] Submit sitemap to Google Search Console
- [ ] Set up Google Analytics
- [ ] Configure social media meta tags
- [ ] Test all pages for proper loading

### Content
- [ ] Create essential pages (About, Contact, Privacy)
- [ ] Set up 404 and 500 error pages
- [ ] Configure email settings
- [ ] Test all forms and functionality

## 🔍 Monitoring & Maintenance

### Essential Monitoring
```bash
# Check application status
sudo systemctl status blogbuster

# Check nginx status
sudo systemctl status nginx

# View application logs
sudo journalctl -u blogbuster -f

# View nginx logs
sudo tail -f /var/log/nginx/error.log
```

### Backup Strategy
```bash
# Database backup
pg_dump blogbuster > backup_$(date +%Y%m%d_%H%M%S).sql

# Media files backup
tar -czf media_backup_$(date +%Y%m%d_%H%M%S).tar.gz media/

# Full application backup
tar -czf full_backup_$(date +%Y%m%d_%H%M%S).tar.gz \
    --exclude='__pycache__' \
    --exclude='*.log' \
    --exclude='staticfiles' \
    .
```

### Update Process
```bash
# Pull latest changes
git pull origin main

# Install new dependencies
pipenv install

# Run migrations
pipenv run python manage.py migrate

# Collect static files
pipenv run python manage.py collectstatic --noinput

# Restart services
sudo systemctl restart blogbuster
sudo systemctl reload nginx
```

## 🆘 Troubleshooting Deployment

### Common Issues

#### 502 Bad Gateway
```
# Check if application is running
sudo systemctl status blogbuster

# Check socket permissions
ls -la /home/user/blogbuster/blogbuster.sock

# Check nginx error logs
sudo tail -f /var/log/nginx/error.log
```

#### Static Files Not Loading
```
# Check static files directory
ls -la /home/user/blogbuster/staticfiles/

# Collect static files
python manage.py collectstatic --noinput

# Check nginx configuration
sudo nginx -t
sudo systemctl reload nginx
```

#### Database Connection Issues
```
# Test database connection
python manage.py dbshell

# Check database service
sudo systemctl status postgresql

# Verify connection string
python manage.py check --database default
```

---

**Deployment complete?** Don't forget to [[set up analytics|Analytics]] and [[optimize for SEO|SEO Optimization]]!
