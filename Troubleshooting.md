# Troubleshooting Guide

This comprehensive guide helps diagnose and resolve common issues with Flowcase. It's organized by category with step-by-step solutions and diagnostic procedures.

## 🔍 Quick Diagnosis

### Health Check Commands

Before diving into specific issues, run these basic health checks:

```bash
# Check Docker service status
docker --version
docker ps

# Check Flowcase container status
docker compose ps

# View recent logs
docker compose logs --tail=50

# Check disk space
df -h

# Check system resources
free -h
```

### System Status Indicators

| Component | Check Command | Healthy Status |
|-----------|---------------|----------------|
| Docker | `docker ps` | Shows running containers |
| Database | SQLite file exists | `data/flowcase.db` present |
| Web Service | `curl localhost:5000` | Returns HTTP response |
| Container Network | `docker network ls` | Shows networks |
| First Run | Check marker file | `data/.firstrun` exists after startup |

> [!IMPORTANT]
> **Critical Files:** The `data/` directory contains all essential system data. Loss of `data/secret_key`, `data/flowcase.db`, or `data/.firstrun` can cause system-wide issues.

## 🚫 Installation Issues

### First-Run and Initialization Issues

#### Issue: "Default users not created" or "Cannot login"
**Symptoms:**
- No default admin/user accounts
- Login fails with any credentials
- Empty user database

**Solutions:**
1. **Check first-run status:**
   ```bash
   # Check if first-run file exists
   ls -la data/.firstrun
   
   # If missing, initialization may have failed
   docker compose logs web | grep -i "initializing\|created default"
   ```

2. **Force re-initialization:**
   ```bash
   # Stop containers
   docker compose down
   
   # Remove first-run marker and database
   rm data/.firstrun
   rm data/flowcase.db
   
   # Restart (will trigger first-run setup)
   docker compose up -d
   
   # Watch for default user creation
   docker compose logs -f web | grep -A 10 "Created default users"
   ```

3. **Manual user creation (if needed):**
   ```bash
   # Access container shell
   docker compose exec web bash
   
   # Create admin user manually
   python3 -c "
   from __init__ import create_app, db
   from routes.auth import create_user
   from models.user import Group
   
   app = create_app()
   with app.app_context():
       admin_group = Group.query.filter_by(display_name='Admin').first()
       user_group = Group.query.filter_by(display_name='User').first()
       groups = f'{admin_group.id},{user_group.id}'
       create_user('admin', 'your_password', groups)
       print('Admin user created with password: your_password')
   "
   ```

#### Issue: "Database initialization failed"
**Symptoms:**
- Container starts but no database file created
- SQL errors in logs
- Application fails to start
- Missing default users or groups

**Solutions:**
```bash
# Check data directory permissions
ls -la data/
chmod 755 data/

# Ensure data directory is writable in container
docker compose exec web ls -la /flowcase/data/

# Check for conflicting database files
rm data/flowcase.db-*

# Restart with clean database
docker compose down
rm data/flowcase.db data/.firstrun
docker compose up -d

# Monitor initialization logs
docker compose logs -f web | grep -E "(Initializing|Created default)"
```

**First-Run Process Verification:**
```bash
# Check if first-run marker exists
ls -la data/.firstrun

# If missing, check initialization logs
docker compose logs web | grep -A 15 "Initializing Flowcase"

# Expected output should include:
# - "Created default users:"
# - Admin and user passwords
# - Default registry creation
```

#### Issue: "Registry initialization failed"
**Symptoms:**
- Admin panel shows no registries
- Cannot browse droplets
- Registry tab is empty

**Solutions:**
```bash
# Check if default registry was created
docker compose exec web python3 -c "
from __init__ import create_app, db
from models.registry import Registry

app = create_app()
with app.app_context():
    registries = Registry.query.all()
    print(f'Found {len(registries)} registries')
    for reg in registries:
        print(f'Registry: {reg.url}')
"

# Manually create default registry if missing
docker compose exec web python3 -c "
from __init__ import create_app, db
from models.registry import Registry

app = create_app()
with app.app_context():
    if Registry.query.count() == 0:
        registry = Registry(url='https://registry.flowcase.org')
        db.session.add(registry)
        db.session.commit()
        print('Default registry created')
"
```

### Docker Installation Problems

#### Issue: "docker: command not found"
**Symptoms:**
- Docker commands fail
- Cannot start containers

**Solutions:**
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install docker.io docker-compose

# CentOS/RHEL
sudo yum install docker docker-compose

# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER
# Logout and login again
```

#### Issue: "Permission denied while trying to connect to Docker daemon"
**Symptoms:**
- Docker commands require sudo
- Permission errors

**Solutions:**
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Apply group changes (logout/login or run):
newgrp docker

# Fix socket permissions if needed
sudo chmod 666 /var/run/docker.sock
```

### Container Startup Issues

#### Issue: "Port already in use"
**Symptoms:**
- `docker compose up` fails
- Error: "bind: address already in use"

**Solutions:**
```bash
# Find process using port 80
sudo lsof -i :80
sudo netstat -tulpn | grep :80

# Kill conflicting process
sudo kill -9 <PID>

# Or change port in docker-compose.yml
ports:
  - "8080:80"  # Use port 8080 instead
```

#### Issue: "No space left on device"
**Symptoms:**
- Container creation fails
- Disk full errors

**Solutions:**
```bash
# Check disk usage
df -h
docker system df

# Clean up Docker resources
docker system prune -a

# Remove unused images
docker image prune -a

# Remove unused volumes
docker volume prune
```

## 🌐 Web Interface Issues

### Cannot Access Dashboard

#### Issue: "This site can't be reached"
**Symptoms:**
- Browser cannot connect
- Connection timeout errors

**Diagnostic Steps:**
```bash
# Check if containers are running
docker compose ps

# Check port binding
docker port flowcase-web

# Test local connection
curl -I http://localhost:80

# Check firewall rules
sudo ufw status  # Ubuntu
sudo firewall-cmd --list-all  # CentOS
```

**Solutions:**
1. **Container not running:**
   ```bash
   docker compose up -d
   ```

2. **Wrong port:**
   - Check docker-compose.yml port configuration
   - Access using correct port (e.g., http://localhost:8080)

3. **Firewall blocking:**
   ```bash
   # Ubuntu
   sudo ufw allow 80

   # CentOS
   sudo firewall-cmd --permanent --add-port=80/tcp
   sudo firewall-cmd --reload
   ```

### Login Issues

#### Issue: "Invalid username or password"
**Symptoms:**
- Cannot login with default credentials
- Authentication failures

**Solutions:**
1. **Find default credentials:**
   ```bash
   # Check container logs for default passwords
   docker compose logs web | grep -A 10 "Created default users"
   ```

2. **Reset admin password:**
   ```bash
   # Access container shell
   docker compose exec web bash

   # Reset password in Python shell
   python3 -c "
   from __init__ import create_app, db
   from models.user import User
   from flask_bcrypt import Bcrypt
   
   app = create_app()
   bcrypt = Bcrypt(app)
   
   with app.app_context():
       admin = User.query.filter_by(username='admin').first()
       if admin:
           admin.password = bcrypt.generate_password_hash('newpassword').decode('utf-8')
           db.session.commit()
           print('Password reset to: newpassword')
   "
   ```

> [!WARNING]
> **Password Recovery:** Default passwords are only shown once during first startup and cannot be recovered. If lost, you must either reset the database or manually reset passwords as shown above.

#### Issue: "Session expired" or frequent logouts
**Symptoms:**
- Users get logged out unexpectedly
- Session timeouts

**Solutions:**
1. **Check secret key:**
   ```bash
   # Verify secret key exists and is consistent
   ls -la data/secret_key
   cat data/secret_key
   ```

2. **Restart application:**
   ```bash
   docker compose restart web
   ```

> [!CRITICAL]
> **Secret Key Loss:** If the `data/secret_key` file is lost or corrupted, ALL existing user sessions become invalid and users must log in again. This file must be included in backups and must persist across container restarts.

#### Issue: "Lost Secret Key Recovery"
**Symptoms:**
- Secret key file missing or corrupted
- All users logged out simultaneously
- Sessions not persisting

**Recovery Steps:**
1. **If you have a backup:**
   ```bash
   # Stop containers
   docker compose down
   
   # Restore secret key from backup
   cp backup/secret_key data/secret_key
   chmod 600 data/secret_key
   
   # Restart
   docker compose up -d
   ```

2. **If no backup (ALL SESSIONS LOST):**
   ```bash
   # Stop containers
   docker compose down
   
   # Generate new secret key (invalidates all sessions)
   openssl rand -hex 32 > data/secret_key
   chmod 600 data/secret_key
   
   # Restart
   docker compose up -d
   
   # Notify all users they need to log in again
   ```

> [!WARNING]
> **Session Impact:** Generating a new secret key invalidates ALL user sessions. Users will need to log in again with their existing credentials.

## 🐳 Container Issues

### Droplet Instance Problems

#### Issue: Instances fail to start
**Symptoms:**
- "Error creating instance" messages
- Containers exit immediately
- "Insufficient memory" or "Insufficient CPU cores" errors
- "Docker image not found" messages

**Diagnostic Steps:**
```bash
# Check Docker daemon status
sudo systemctl status docker

# List all containers (including stopped)
docker ps -a

# Check failed container logs
docker logs <container_name>

# Check Docker events
docker events --since 10m

# Check Flowcase application logs for specific errors
docker compose logs web | grep -E "(ERROR|WARNING)"
```

**Common Error Messages and Solutions:**

1. **"Insufficient memory to start this droplet"**
   - Flowcase enforces memory limits (85% of total RAM)
   - Check current usage: `free -h`
   - Stop unnecessary instances or reduce droplet memory allocation

2. **"Insufficient CPU cores to start this droplet"**
   - Flowcase allows 2x CPU oversubscription
   - Check system: `nproc` (CPU cores available)
   - Reduce droplet CPU allocation or stop other instances

3. **"Docker image not found. Image might still be downloading."**
   - Images are pulled automatically in background
   - Check image status: `docker images`
   - Manually pull image: `docker pull <image_name>`

4. **"Docker service is not available"**
   - Docker daemon connection failed
   - Restart Flowcase: `docker compose restart`
   - Check Docker socket: `ls -la /var/run/docker.sock`

**Solutions:**
1. **Resource constraints:**
   ```bash
   # Check available resources
   free -h
   df -h

   # Reduce container resource limits
   # Edit droplet configuration in admin panel
   # Set lower CPU/Memory values
   ```

2. **Image pull failures:**
   ```bash
   # Manually pull the image
   docker pull ubuntu:20.04

   # Check registry connectivity
   ping registry.hub.docker.com
   ```

3. **Network issues:**
   ```bash
   # Recreate Docker network
   docker compose down
   docker network prune
   docker compose up -d
   ```

#### Issue: Instances start but cannot connect
**Symptoms:**
- Instance appears running but streaming fails
- VNC connection errors

**Solutions:**
1. **Check container services:**
   ```bash
   # Access container
   docker exec -it flowcase_generated_xxx bash

   # Check VNC process
   ps aux | grep vnc

   # Check listening ports
   netstat -tulpn | grep :59
   ```

2. **Restart streaming services:**
   ```bash
   # Inside container
   supervisorctl restart all

   # Or restart the entire container
   docker restart flowcase_generated_xxx
   ```

### Container Resource Issues

#### Issue: High CPU or memory usage
**Symptoms:**
- System slowdown
- Container crashes
- Out of memory errors

**Diagnostic Steps:**
```bash
# Monitor resource usage
docker stats

# Check system resources
htop
iostat 1

# Check container logs for memory errors
docker logs <container_name> 2>&1 | grep -i memory
```

**Solutions:**
1. **Adjust resource limits:**
   ```bash
   # In admin panel, edit droplet settings:
   # - Reduce CPU cores
   # - Lower memory allocation
   # - Set appropriate limits
   ```

2. **Scale down instances:**
   ```bash
   # Stop unnecessary instances
   # Limit concurrent instances per user
   ```

## 🗄️ Database Issues

### Database Connection Problems

#### Issue: "Database locked" or connection errors
**Symptoms:**
- Application cannot start
- Database error messages

**Solutions:**
1. **SQLite database locked:**
   ```bash
   # Check if database file exists
   ls -la data/flowcase.db

   # Check file permissions
   chmod 644 data/flowcase.db

   # Stop all containers and restart
   docker compose down
   docker compose up -d
   ```

2. **Database corruption:**
   ```bash
   # Backup current database
   cp data/flowcase.db data/flowcase.db.backup

   # Check database integrity
   sqlite3 data/flowcase.db "PRAGMA integrity_check;"

   # If corrupted, restore from backup or reinitialize
   ```

#### Issue: "No such table" errors
**Symptoms:**
- Database schema missing
- Application fails to start

**Solutions:**
```bash
# Delete database to trigger recreation
docker compose down
rm data/flowcase.db
rm data/.firstrun

# Restart to recreate database
docker compose up -d

# Check logs for table creation
docker compose logs web | grep -i "table\|database"
```

## 🔗 Network and Connectivity Issues

### Registry Connection Problems

#### Issue: Cannot pull container images
**Symptoms:**
- "Image not found" errors
- Registry timeout errors

**Diagnostic Steps:**
```bash
# Test registry connectivity
ping registry.hub.docker.com
curl -I https://registry.hub.docker.com

# Check DNS resolution
nslookup registry.hub.docker.com

# Test image pull manually
docker pull hello-world
```

**Solutions:**
1. **DNS issues:**
   ```bash
   # Add DNS servers to Docker daemon
   sudo nano /etc/docker/daemon.json
   ```
   ```json
   {
     "dns": ["8.8.8.8", "8.8.4.4"]
   }
   ```
   ```bash
   sudo systemctl restart docker
   ```

2. **Proxy configuration:**
   ```bash
   # Configure HTTP proxy for Docker
   sudo mkdir -p /etc/systemd/system/docker.service.d
   sudo nano /etc/systemd/system/docker.service.d/http-proxy.conf
   ```
   ```ini
   [Service]
   Environment="HTTP_PROXY=http://proxy.company.com:8080"
   Environment="HTTPS_PROXY=http://proxy.company.com:8080"
   Environment="NO_PROXY=localhost,127.0.0.1"
   ```

### Port and Firewall Issues

#### Issue: External access blocked
**Symptoms:**
- Local access works, external doesn't
- Connection refused from other machines

**Solutions:**
1. **Configure firewall:**
   ```bash
   # Ubuntu (UFW)
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp

   # CentOS (firewalld)
   sudo firewall-cmd --permanent --add-service=http
   sudo firewall-cmd --permanent --add-service=https
   sudo firewall-cmd --reload
   ```

2. **Check binding configuration:**
   ```yaml
   # In docker-compose.yml, ensure correct binding
   ports:
     - "0.0.0.0:80:80"  # Bind to all interfaces
   ```

## 📱 Browser and Client Issues

### Streaming Problems

#### Issue: Black screen or no video
**Symptoms:**
- Instance loads but shows black screen
- No desktop visible

**Solutions:**
1. **Refresh the connection:**
   ```javascript
   // In browser console
   location.reload();
   ```

2. **Check container display:**
   ```bash
   # Access container
   docker exec -it flowcase_generated_xxx bash

   # Check X server
   echo $DISPLAY
   ps aux | grep X

   # Restart display manager
   supervisorctl restart xvfb
   ```

#### Issue: Poor performance or lag
**Symptoms:**
- Slow response times
- Laggy mouse/keyboard input

**Solutions:**
1. **Reduce resolution:**
   - Lower the resolution in droplet settings
   - Use 1280x720 instead of 1920x1080

2. **Check network:**
   ```bash
   # Test bandwidth
   speedtest-cli

   # Check latency
   ping your-flowcase-server
   ```

3. **Browser optimization:**
   - Close unnecessary tabs
   - Disable browser extensions
   - Use hardware acceleration

### File Upload Issues

#### Issue: File uploads fail
**Symptoms:**
- Upload progress stops
- "Upload failed" errors

**Solutions:**
1. **Check file size limits:**
   ```bash
   # Check container logs for size limit errors
   docker compose logs web | grep -i "size\|limit"
   ```

2. **Increase upload limits:**
   ```python
   # In config/config.py
   app.config['MAX_CONTENT_LENGTH'] = 100 * 1024 * 1024  # 100MB
   ```

3. **Check disk space:**
   ```bash
   # Check available space
   df -h

   # Clean up if needed
   docker system prune
   ```

## 🔧 Performance Issues

### System Slowdown

#### Issue: Overall system performance degradation
**Symptoms:**
- Slow response times
- High resource usage
- System instability

**Diagnostic Steps:**
```bash
# System monitoring
top
htop
iotop

# Docker resource usage
docker stats --no-stream

# Check log file sizes
du -sh data/
ls -lah data/flowcase.log
```

**Solutions:**
1. **Resource cleanup:**
   ```bash
   # Clean Docker resources
   docker system prune -a

   # Rotate logs
   truncate -s 0 data/flowcase.log

   # Restart services
   docker compose restart
   ```

2. **Performance tuning:**
   ```bash
   # Adjust Gunicorn workers
   # Edit gunicorn.conf.py
   workers = 2  # Reduce if needed
   ```

## 📊 Monitoring and Diagnostics

### Log Analysis

#### Viewing Application Logs
```bash
# Real-time logs
docker compose logs -f web

# Error logs only
docker compose logs web | grep -i error

# Last 100 lines
docker compose logs --tail=100 web

# Specific time range
docker compose logs --since="2024-01-15T10:00:00" web

# Filter by log level (Flowcase specific)
docker compose logs web | grep -E "\[(ERROR|WARNING|INFO|DEBUG)\]"
```

#### Flowcase Log Levels and Meanings

**ERROR** - System errors requiring immediate attention:
- Docker connection failures
- Container creation failures
- Database errors
- Resource exhaustion

**WARNING** - Potential issues to monitor:
- Docker image not found (during pulling)
- Nginx reload failures
- Container stop/remove errors

**INFO** - Normal operation information:
- Application initialization
- User login events
- Instance creation/destruction
- Container state changes

**DEBUG** - Detailed troubleshooting (only shown with `--debug` flag):
- Detailed resource calculations
- Container configuration details
- Network setup information

#### Database Logs

Flowcase stores logs in the database for web-based viewing:
```bash
# Access admin panel logs through web interface
# Admin Panel → Logs

# Or query database directly
docker compose exec web python3 -c "
from __init__ import create_app, db
from models.log import Log

app = create_app()
with app.app_context():
    logs = Log.query.order_by(Log.created_at.desc()).limit(20).all()
    for log in logs:
        print(f'[{log.level}] {log.created_at} - {log.message}')
"
```

#### System Diagnostics
```bash
# Container health
docker compose ps
docker inspect flowcase-web

# Network diagnostics
docker network ls
docker network inspect flowcase_default_network

# Volume diagnostics
docker volume ls
docker volume inspect flowcase_flowcase-data
```

### Performance Monitoring

#### Resource Monitoring
```bash
# Continuous monitoring
watch -n 1 'docker stats --no-stream'

# System resources
watch -n 1 'free -h && df -h'

# Process monitoring
top -p $(pgrep -d, -f flowcase)
```

## 🆘 Emergency Procedures

### Complete System Recovery

#### If Flowcase is completely broken:
```bash
# 1. Stop all services
docker compose down

# 2. Backup data
cp -r data/ data.backup/

# 3. Clean up Docker
docker system prune -a

# 4. Restart fresh
docker compose up -d

# 5. Check logs
docker compose logs -f
```

#### Database Recovery:
```bash
# 1. Stop services
docker compose down

# 2. Backup current database
cp data/flowcase.db data/flowcase.db.broken

# 3. Remove database to recreate
rm data/flowcase.db
rm data/.firstrun

# 4. Restart (creates new database)
docker compose up -d
```

### Getting Help

#### Information to Collect
When reporting issues, include:

```bash
# System information
uname -a
docker --version
docker compose version

# Flowcase status
docker compose ps
docker compose logs --tail=50

# System resources
df -h
free -h

# Error messages
# Copy exact error text and screenshots
```

#### Log Collection Script
```bash
#!/bin/bash
# collect_logs.sh - Gather diagnostic information

echo "=== Flowcase Diagnostic Information ===" > flowcase_diagnostic.txt
echo "Date: $(date)" >> flowcase_diagnostic.txt
echo "" >> flowcase_diagnostic.txt

echo "=== System Info ===" >> flowcase_diagnostic.txt
uname -a >> flowcase_diagnostic.txt
docker --version >> flowcase_diagnostic.txt
docker compose version >> flowcase_diagnostic.txt
echo "" >> flowcase_diagnostic.txt

echo "=== Docker Status ===" >> flowcase_diagnostic.txt
docker compose ps >> flowcase_diagnostic.txt
echo "" >> flowcase_diagnostic.txt

echo "=== Recent Logs ===" >> flowcase_diagnostic.txt
docker compose logs --tail=100 >> flowcase_diagnostic.txt
echo "" >> flowcase_diagnostic.txt

echo "=== System Resources ===" >> flowcase_diagnostic.txt
df -h >> flowcase_diagnostic.txt
free -h >> flowcase_diagnostic.txt

echo "Diagnostic information saved to flowcase_diagnostic.txt"
```

## 📞 Support Resources

### Documentation
- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Admin Guide](Admin-Guide)
- [User Guide](User-Guide)

### Community Support
- [GitHub Issues](https://github.com/flowcase/flowcase/issues)
- [GitHub Discussions](https://github.com/flowcase/flowcase/discussions)
- Community Forums
- Discord/IRC channels

### Professional Support
- Enterprise support contracts
- Consulting services
- Custom development

---

## 📋 Quick Reference

### Common Commands
```bash
# Restart Flowcase
docker compose restart

# View logs
docker compose logs -f

# Clean up resources
docker system prune

# Reset database
rm data/flowcase.db data/.firstrun && docker compose restart

# Check container status
docker compose ps
```

### Useful Directories
- **Configuration**: `config/config.py`
- **Database**: `data/flowcase.db`
- **Logs**: Container logs via `docker compose logs`
- **Docker Compose**: `docker-compose.yml`

---

**Remember**: Always backup your data before making significant changes or attempting recovery procedures.