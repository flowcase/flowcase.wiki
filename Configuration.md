# Configuration Guide

This guide covers how to configure Flowcase for your specific needs, including environment variables, database settings, security options, and advanced configurations.

## 📁 Configuration Files

Flowcase configuration is managed through several files:

- `config/config.py` - Main application configuration
- `docker-compose.yml` - Container orchestration
- `gunicorn.conf.py` - WSGI server configuration
- `.env` - Environment variables (optional)

## 🔐 Initial Security Setup

### Changing Default Admin Password

**Critical First Step:** After installation, immediately change the default admin password:

1. **Find Default Credentials:**
   ```bash
   docker compose logs web | grep -A 10 "Created default users"
   ```

2. **Login and Change Password:**
   - Access Flowcase web interface
   - Login with default admin credentials
   - Go to Admin Panel → Users
   - Click edit icon next to admin user
   - Set new secure password
   - Save changes

3. **Verify Access:**
   - Logout and login with new password
   - Ensure admin panel access works

> [!WARNING]
> **Password Policy:** Currently, users cannot change their own passwords. Only administrators can reset/change passwords through the admin panel. Self-service password changes are planned for future releases.

## 🌍 Environment Variables

### Core Application Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `FLASK_APP` | `run.py` | Flask application entry point |
| `FLASK_DEBUG` | `0` | Enable debug mode (0=off, 1=on) |
| `FLASK_ENV` | `production` | Flask environment |

### Database Configuration

Flowcase currently uses SQLite by default with automatic configuration:

```python
# Automatic SQLite database path in config/config.py
SQLALCHEMY_DATABASE_URI = 'sqlite:///' + os.path.join(os.getcwd(), 'data', 'flowcase.db')
SQLALCHEMY_TRACK_MODIFICATIONS = False
```

The database is automatically created in the `data/` directory during first run.

> [!INFO]
> **Database Support:** Flowcase currently supports **SQLite only**. PostgreSQL and MySQL support are planned for future releases but are not yet implemented. SQLite is sufficient for most deployments up to moderate scale.

### Docker Integration

| Variable | Default | Description |
|----------|---------|-------------|
| `DOCKER_HOST` | `unix:///var/run/docker.sock` | Docker daemon socket |
| `GUNICORN_WORKER_ID` | Auto-generated | Worker process identifier |

## ⚙️ Application Configuration

### Basic Setup

The application automatically handles most configuration through `config/config.py`. On first run, it will:

1. **Create data directory**: `data/` folder for database and files
2. **Generate secret key**: Random 64-character secret stored in `data/secret_key`
3. **Initialize database**: SQLite database at `data/flowcase.db`
4. **Create first-run marker**: `data/.firstrun` file to track initialization

### Configuration Implementation

The current implementation in `config/config.py` includes:

```python
def configure_app(app, config=None):
    # Database configuration (SQLite only currently)
    app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///' + os.path.join(os.getcwd(), 'data', 'flowcase.db')
    app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
    
    # Ensure data directory exists
    os.makedirs("data", exist_ok=True)
    
    # Automatic secret key management
    if not os.path.exists("data/secret_key"):
        with open("data/secret_key", "w") as f:
            f.write(''.join(random.choice(string.ascii_letters + string.digits) for i in range(64)))
    
    with open("data/secret_key", "r") as f:
        app.secret_key = f.read()
    
    # Custom configuration override
    if config:
        app.config.update(config)
    
    return app  # Function returns the configured app
```

### Command Line Argument Parsing

The actual `parse_args()` function implementation:

```python
def parse_args():
    parser = argparse.ArgumentParser()
    parser.add_argument('--port', type=int, default=5000)
    parser.add_argument('--debug', action='store_true')
    
    return parser.parse_known_args()[0]
```

**Note**: The function uses `parse_known_args()[0]` to ignore unknown arguments, which is important for compatibility with other tools.

### Command Line Arguments

Flowcase supports these command line arguments via `config/config.py`:

```bash
# Start with custom port
python run.py --port 8080

# Enable debug mode
python run.py --debug
```

Note: In production Docker deployment, these are typically set via environment variables.

## 🐳 Docker Configuration

### Basic Docker Compose

```yaml
services:
  web:
    image: flowcaseweb/flowcase:latest
    container_name: flowcase-web
    restart: unless-stopped
    volumes:
      - flowcase-data:/flowcase/data
      - flowcase-nginx-data:/flowcase/nginx
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FLASK_APP=run.py
      - FLASK_DEBUG=0
    ports:
      - "5000"
    networks:
      - default_network
```

### Development Configuration

```yaml
services:
  web:
    build:
      context: .
      dockerfile: web.Dockerfile
    image: flowcaseweb/flowcase:develop
    container_name: flowcase-web-dev
    volumes:
      - .:/flowcase  # Mount source code for development
      - flowcase-data:/flowcase/data
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FLASK_APP=run.py
      - FLASK_DEBUG=1
    command: python run.py --debug
```

### Resource Limits

```yaml
services:
  web:
    # ... other configuration
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 512M
```

## 🔐 Security Configuration

### Secret Key Management

Flowcase automatically generates a secret key on first run, stored in `data/secret_key`. The implementation:

```python
# Automatic secret key generation (from config/config.py)
if not os.path.exists("data/secret_key"):
    with open("data/secret_key", "w") as f:
        f.write(''.join(random.choice(string.ascii_letters + string.digits) for i in range(64)))

with open("data/secret_key", "r") as f:
    app.secret_key = f.read()
```

For production, you can manually replace this file:

```bash
# Generate a strong secret key
openssl rand -hex 32 > data/secret_key
chmod 600 data/secret_key
```

> [!CRITICAL]
> **Secret Key Persistence:** If the secret key is lost or changed, all existing user sessions will be invalidated and users must log in again. Ensure this file is included in your backup strategy.

### Session Management

- **Session Cookies:** HttpOnly cookies for security
- **Session Timeout:** Sessions persist until logout or secret key change
- **Multi-Session:** Users can have multiple browser sessions simultaneously

### HTTPS Configuration

To enable HTTPS, set up a reverse proxy (Nginx/Apache) in front of Flowcase:

#### Nginx SSL Termination
```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    # SSL Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    
    location / {
        proxy_pass http://flowcase-web:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## 🗄️ Database Configuration

### SQLite (Default)

Flowcase currently uses SQLite exclusively with automatic configuration:

```python
# Automatic SQLite configuration in config/config.py
SQLALCHEMY_DATABASE_URI = 'sqlite:///' + os.path.join(os.getcwd(), 'data', 'flowcase.db')
```

The database file is created automatically in the `data/` directory during first run.

### Database Initialization

The application automatically handles database initialization through `utils/setup.py`:

1. **First Run Detection**: Checks for `data/.firstrun` file
2. **Schema Creation**: Creates all necessary tables via `db.create_all()`
3. **Default Data**: Creates default users, groups, and registry
4. **Completion Marker**: Creates `.firstrun` file to prevent re-initialization

### Database Maintenance

```bash
# Access database directly
sqlite3 data/flowcase.db

# Backup database
cp data/flowcase.db data/flowcase.db.backup

# Reset database (will recreate on restart)
rm data/flowcase.db data/.firstrun
docker compose restart
```

## 🚀 Performance Configuration

### Gunicorn Settings

The actual `gunicorn.conf.py` configuration:

```python
import os
import multiprocessing

bind = "0.0.0.0:5000"

workers = multiprocessing.cpu_count() * 2 + 1
worker_class = "sync"
worker_connections = 1000

max_requests = 1000
max_requests_jitter = 50

timeout = 30
keepalive = 2

accesslog = "-"
errorlog = "-"
loglevel = "info"

proc_name = "flowcase"

preload_app = True
```

## 🐳 Container Configuration

### Default Registry

Flowcase automatically creates a default registry entry. Based on the actual setup implementation, the system initially points to:

```
https://registry.flowcase.org
```

This registry contains pre-built droplet images for common applications.

### Droplet Image Management

The system automatically pulls images for droplets including:
- User-configured droplet images from registries
- The Guacamole streaming image: `flowcaseweb/flowcase-guac:{version}`

Image pulling happens automatically in the background via `utils/docker.py`, with the `pull_images()` function running periodically.

## 📊 Logging Configuration

### Application Logging

Flowcase uses a simple logging system implemented in `utils/logger.py`:

```python
def log(level: str, message: str):
    """Log a message to the database and console"""
    # Stores logs in database (Log model)
    # Prints to console (respects debug mode)
```

**Log Levels**:
- `ERROR` - System errors requiring attention
- `WARNING` - Potential issues to monitor  
- `INFO` - General operation information
- `DEBUG` - Detailed troubleshooting (only in debug mode)

**Log Storage**:
- Database: `Log` table in SQLite database
- Console: Standard output (Docker logs)

### Debug Mode Logging

Enable debug logging with:
```bash
# Command line
python run.py --debug

# Docker environment
FLASK_DEBUG=1
```

## 🔧 Advanced Configuration

### Custom Configuration Override

You can override default configuration by passing a config dictionary:

```python
# In your custom startup script
from __init__ import create_app

custom_config = {
    'DEBUG': True,
    'CUSTOM_SETTING': 'custom_value'
}

app = create_app(custom_config)
```

### First Run Behavior

On first startup, Flowcase automatically:

1. **Creates default groups**: Admin (full permissions) and User (basic permissions)
2. **Creates default users**: 
   - Username: `admin` (16-character random password, assigned to Admin+User groups)
   - Username: `user` (16-character random password, assigned to User group only)
3. **Creates default registry**: Points to `https://registry.flowcase.org`
4. **Creates first-run marker**: `data/.firstrun` file to prevent re-initialization
5. **Displays credentials**: Shows generated passwords in console logs

**First-Run Detection Process**:
```python
# From utils/setup.py - initialize_app()
if not os.path.exists("data/.firstrun"):
    with open("data/.firstrun", "w") as f:
        f.write("")
    
    # Create default groups, users and registry
    create_default_groups()
    create_default_users()
    create_default_registry()
```

### Finding Default Credentials

```bash
# Check container logs for generated passwords
docker compose logs web | grep -A 10 "Created default users"

# Expected output format:
# Created default users:
# -----------------------
# Username: admin
# Password: AbCdEf123456789
# -----------------------
# Username: user
# Password: XyZ789AbCdEf123
# -----------------------
```

> [!WARNING]
> **Password Recovery:** These passwords are **not stored anywhere** and **cannot be recovered** if lost. If you lose access:
> 1. Reset database: `rm data/flowcase.db data/.firstrun && docker compose restart`
> 2. Or manually create admin user via container shell (see Troubleshooting Guide)

## 📋 Configuration Checklist

Before going to production:

- [ ] Change default admin password immediately after first login
- [ ] Configure HTTPS/SSL with reverse proxy
- [ ] Set up proper backup for `data/` directory
- [ ] Configure log monitoring
- [ ] Set resource limits in Docker Compose
- [ ] Secure Docker socket access
- [ ] Configure firewall rules
- [ ] Test disaster recovery procedures

## 🆘 Troubleshooting Configuration

### Common Issues

**Secret key regeneration on restart:**
- Ensure `data/secret_key` file persists across container restarts
- Check Docker volume mounting for `data/` directory

**Database not found:**
- Verify `data/` directory exists and is writable
- Check if `data/.firstrun` file exists (delete to reinitialize)

**Docker socket errors:**
- Verify `/var/run/docker.sock` is mounted in container
- Check Docker socket permissions on host system

**Default users not created:**
- Check if `data/.firstrun` exists (delete to recreate)
- Review container logs for initialization errors

### Configuration Validation

```bash
# Check if configuration is valid
docker compose config

# Test database connection
docker compose exec web python -c "
from __init__ import create_app, db
app = create_app()
with app.app_context():
    try:
        db.engine.execute('SELECT 1')
        print('Database connection: OK')
    except Exception as e:
        print(f'Database error: {e}')
"
```

## 📞 Need Help?

For configuration assistance:

1. Check the [Troubleshooting Guide](Troubleshooting)
2. Review example configurations in the repository
3. Ask questions in [GitHub Discussions](https://github.com/flowcase/flowcase/discussions)

---

**Next Steps:** After configuration, learn how to use Flowcase in the [User Guide](User-Guide) or manage the system in the [Admin Guide](Admin-Guide).