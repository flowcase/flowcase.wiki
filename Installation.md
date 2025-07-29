# Installation Guide

This guide will walk you through installing Flowcase on your system. Flowcase runs in Docker containers and can be deployed in various configurations.

> [!IMPORTANT]
> **Data Persistence Requirements:** Flowcase requires persistent storage for the `data/` directory to maintain user accounts, configurations, and session keys across restarts. Plan your volume mounting strategy carefully before installation.

## 📋 Prerequisites

Before installing Flowcase, ensure you have the following:

### System Requirements
- **Operating System**: Linux, Windows, or macOS
- **RAM**: Minimum 2GB, Recommended 4GB+
- **Storage**: At least 5GB free space
- **CPU**: x86_64 architecture

### Required Software
- **Docker**: Version 20.0+ with Docker Compose
- **Internet Connection**: For downloading container images
- **Admin/Root Access**: Required for Docker operations

### Docker Installation

#### Linux (Ubuntu/Debian)
```bash
# Update package index
sudo apt update

# Install Docker
sudo apt install docker.io docker-compose

# Add user to docker group
sudo usermod -aG docker $USER

# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker
```

#### Linux (CentOS/RHEL)
```bash
# Install Docker
sudo yum install docker docker-compose

# Start Docker service
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER
```

#### Windows
1. Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)
2. Install and restart your computer
3. Enable WSL 2 integration if prompted

#### macOS
1. Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop)
2. Install the application
3. Start Docker Desktop

## 🚀 Quick Installation

### Method 1: Docker Compose (Recommended)

1. **Create a directory for Flowcase:**
   ```bash
   mkdir flowcase
   cd flowcase
   ```

2. **Download the docker-compose.yml file:**
   ```bash
   curl -L https://raw.githubusercontent.com/flowcase/flowcase/refs/heads/main/docker-compose.yml -o docker-compose.yml
   ```

3. **Start Flowcase:**
   ```bash
   docker compose up -d
   ```

4. **Access Flowcase:**
   Open your browser and navigate to `http://localhost:80`

> [!WARNING]
> **Volume Persistence:** The default docker-compose.yml includes proper volume mounting for data persistence. If you modify the compose file, ensure the `data/` directory remains persistent via named volumes or bind mounts.

### Method 2: Development Setup

For development or testing with live code changes:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/flowcase/flowcase.git
   cd flowcase
   ```

2. **Start in development mode:**
   ```bash
   docker compose -f docker-compose.dev.yml up -d
   ```

## 🔧 Installation Options

### Production Deployment

For production use, customize the deployment:

1. **Create a custom docker-compose.yml:**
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
         - "5000:5000"
       networks:
         - flowcase_network

     nginx:
       image: nginx:1.28-alpine
       container_name: flowcase-nginx
       restart: unless-stopped
       volumes:
         - flowcase-nginx-data:/etc/nginx/conf.d
         - ./nginx.conf:/etc/nginx/nginx.conf:ro
       ports:
         - "80:80"
         - "443:443"
       depends_on:
         - web
       networks:
         - flowcase_network

   networks:
     flowcase_network:
       driver: bridge

   volumes:
     flowcase-data:
       external: false
     flowcase-nginx-data:
       external: false
   ```

2. **Configure environment variables:**
   ```bash
   # Create .env file
   echo "FLASK_DEBUG=0" > .env
   echo "FLASK_ENV=production" >> .env
   ```

### Reverse Proxy Setup

If using a reverse proxy (recommended for production):

1. **Nginx Configuration:**
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           proxy_pass http://localhost:5000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   }
   ```

2. **Apache Configuration:**
   ```apache
   <VirtualHost *:80>
       ServerName your-domain.com
       
       ProxyPreserveHost On
       ProxyPass / http://localhost:5000/
       ProxyPassReverse / http://localhost:5000/
   </VirtualHost>
   ```

## 🔐 SSL/TLS Configuration

For secure access in production:

1. **Using Certbot (Let's Encrypt):**
   ```bash
   # Install certbot
   sudo apt install certbot python3-certbot-nginx

   # Obtain certificate
   sudo certbot --nginx -d your-domain.com
   ```

2. **Manual SSL Configuration:**
   ```nginx
   server {
       listen 443 ssl;
       server_name your-domain.com;
       
       ssl_certificate /path/to/certificate.crt;
       ssl_certificate_key /path/to/private.key;
       
       location / {
           proxy_pass http://localhost:5000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   }
   ```

## 📊 Post-Installation

### First Run Setup

1. **Check container status:**
   ```bash
   docker compose ps
   ```

2. **View logs:**
   ```bash
   docker compose logs -f
   ```

3. **Find default credentials:**
   Look for output similar to:
   ```
   Created default users:
   -----------------------
   Username: admin
   Password: AbCdEf123456789
   -----------------------
   Username: user
   Password: XyZ789AbCdEf123
   -----------------------
   ```

> [!WARNING]
> **One-Time Password Display:** These credentials are only shown during first startup and cannot be recovered if lost. Save them immediately or change them after first login.

### Verify Installation

1. **Access the web interface:**
   - Navigate to `http://localhost:80`
   - Login with admin credentials
   - Verify the dashboard loads

2. **Check Docker integration:**
   - Go to Admin Panel → System
   - Verify Docker status shows as "Connected"

3. **Test droplet creation:**
   - Add a test droplet from the registry
   - Attempt to launch an instance

## 🔧 Troubleshooting Installation

### Common Issues

**Docker permission denied:**
```bash
sudo usermod -aG docker $USER
# Logout and login again
```

**Port already in use:**
```bash
# Change port in docker-compose.yml
ports:
  - "8080:80"  # Use port 8080 instead
```

**Container fails to start:**
```bash
# Check logs
docker compose logs web

# Check Docker socket permissions
ls -la /var/run/docker.sock
```

**Cannot access web interface:**
- Check firewall settings
- Verify Docker containers are running
- Check port binding configuration

## 📁 Directory Structure

After installation, your directory structure should look like:

```
flowcase/
├── docker-compose.yml
├── data/                    # ⚠️ CRITICAL: Must be persistent
│   ├── flowcase.db         # SQLite database - all user data
│   ├── secret_key          # Flask session encryption key
│   └── .firstrun           # Initialization marker
└── nginx/
    └── conf.d/             # Dynamic nginx configurations
```

> [!CRITICAL]
> **Backup Strategy:** The `data/` directory contains ALL user data, configurations, and encryption keys. Regular backups of this directory are essential:
> ```bash
> # Create backup
> tar -czf flowcase-backup-$(date +%Y%m%d).tar.gz data/
> 
> # Restore from backup
> tar -xzf flowcase-backup-YYYYMMDD.tar.gz
> ```

## 🔄 Updating Flowcase

To update to the latest version:

```bash
# Pull latest images
docker compose pull

# Restart services
docker compose down
docker compose up -d
```

## 🗑️ Uninstallation

To completely remove Flowcase:

```bash
# Stop and remove containers
docker compose down

# Remove volumes (WARNING: This deletes all data)
docker volume rm flowcase_flowcase-data flowcase_flowcase-nginx-data

# Remove images
docker rmi flowcaseweb/flowcase nginx:1.28-alpine
```

## 📞 Need Help?

If you encounter issues during installation:

1. Check the [Troubleshooting Guide](Troubleshooting)
2. Review the [FAQ](FAQ)
3. Create an issue on [GitHub](https://github.com/flowcase/flowcase/issues)

---

**Next Steps:** After installation, check out the [Configuration Guide](Configuration) to customize your Flowcase setup.