# Quick Start Guide

Get Flowcase up and running in minutes! This guide covers the essential steps to install, configure, and start using Flowcase.

> [!IMPORTANT]
> **Critical First-Run Information:** Flowcase generates random passwords for default accounts that are **only shown once** in container logs. Make sure to save these credentials immediately or you may lose access to your system.

## ⚡ 5-Minute Setup

### Step 1: Install Docker

**Ubuntu/Debian:**
```bash
sudo apt update && sudo apt install docker.io docker-compose
sudo usermod -aG docker $USER
# Logout and login again
```

**CentOS/RHEL:**
```bash
sudo yum install docker docker-compose
sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker $USER
```

**Windows/Mac:** Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop)

### Step 2: Install Flowcase

```bash
# Create directory
mkdir flowcase && cd flowcase

# Download compose file
curl -L https://raw.githubusercontent.com/flowcase/flowcase/main/docker-compose.yml -o docker-compose.yml

# Start Flowcase
docker compose up -d
```

### Step 3: Access & Login

1. **Open browser**: Navigate to `http://localhost:80`
2. **Get credentials**: Check logs for default login
   ```bash
   docker compose logs web | grep -A 10 "Created default users"
   ```
3. **Login**: Use the admin credentials from the logs

**Important**: Flowcase automatically creates default users on first run:
- **Admin user**: `admin` with a randomly generated password
- **Regular user**: `user` with a randomly generated password  

The passwords are displayed in the container logs during initial startup and will look like:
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
> **Save These Credentials Immediately!** These passwords are **not recoverable** if lost. If you lose access, you must reset the database or follow the manual user creation process in the Troubleshooting Guide.

> [!IMPORTANT]
> **Data Persistence:** The `data/` directory contains your database, secret keys, and configuration. Ensure this directory is persistent across container restarts:
> ```bash
> # Verify data directory is mounted as volume
> docker compose ps
> docker inspect flowcase-web | grep -A 5 Mounts
> ```

## 🎯 First Steps

### Access the Dashboard
- You'll see the main dashboard with available droplets
- If no droplets are shown, you'll need to add some (admin only)
- The system starts with a default registry pointing to `https://registry.flowcase.org`

### Add Your First Droplet (Admin)
1. Click **"Admin"** in the top navigation
2. Go to **Registry** tab  
3. Browse available applications from the default Flowcase registry
4. Click **"Add"** next to a droplet you want to use
5. Configure settings and save

**Note**: The system automatically pulls the `flowcaseweb/flowcase-guac` image for streaming functionality.

### Launch Your First Instance
1. Return to the main dashboard
2. Click on a droplet
3. Click **"Launch"** in the popup
4. Wait for the instance to start
5. You'll be redirected to the running application

### Manage Running Instances
- Running instances appear at the bottom of the dashboard
- Click thumbnails to connect or destroy instances
- Each instance runs independently

## 🔧 Basic Configuration

### Change Default Port
Edit `docker-compose.yml`:
```yaml
ports:
  - "8080:80"  # Use port 8080 instead of 80
```

### Enable HTTPS
1. Set up reverse proxy (Nginx/Apache)
2. Configure SSL certificates
3. See [Configuration Guide](Configuration) for details

### Add Users (Admin Only)
1. Admin Panel → Users
2. Click "Add User"
3. Fill username, password, assign groups
4. Save user

## 📱 Quick Tips

### For End Users
- **No software needed**: Just use your web browser
- **Multiple instances**: You can run several droplets simultaneously
- **File uploads**: Use the sidebar in droplet instances
- **Mobile friendly**: Works on tablets and phones

### For Administrators
- **Default groups**: Admin (full access) and User (basic access)
- **Resource limits**: Set CPU/memory limits per droplet
- **Monitor usage**: Check Admin Panel → System for stats
- **Logs**: Use `docker compose logs` for troubleshooting

## 🚫 Common Issues

### Can't Access Dashboard
```bash
# Check if running
docker compose ps

# Check port binding
docker port flowcase-web

# Restart if needed
docker compose restart
```

### Login Not Working
```bash
# Get default credentials again
docker compose logs web | grep -A 10 "Created default users"

# Reset if needed
docker compose down
rm data/flowcase.db data/.firstrun
docker compose up -d
```

### Instances Won't Start
```bash
# Check Docker status
docker ps

# Check available resources
free -h && df -h

# Check logs
docker compose logs -f
```

## 🎯 Next Steps

### Learn More
- **[User Guide](User-Guide)**: Complete user documentation
- **[Admin Guide](Admin-Guide)**: System administration
- **[Configuration](Configuration)**: Advanced setup options

### Get Help
- **[FAQ](FAQ)**: Common questions and answers
- **[Troubleshooting](Troubleshooting)**: Detailed problem solving
- **[GitHub Issues](https://github.com/flowcase/flowcase/issues)**: Report problems

### Customize Your Setup
- **Add custom droplets**: Create your own application containers
- **Configure registries**: Add private container registries
- **Set up SSL**: Secure your installation
- **Scale up**: Deploy for multiple users

## ⚠️ Important Notes

- **Development Status**: Flowcase is in active development
- **Production Use**: Test thoroughly before production deployment
- **Backups**: Regularly backup your `data/` directory
- **Updates**: Pull latest images regularly
- **Security**: Change default passwords immediately after first login

## 🚀 Quick Commands Reference

```bash
# Start Flowcase
docker compose up -d

# Stop Flowcase
docker compose down

# View logs
docker compose logs -f

# Restart services
docker compose restart

# Update to latest
docker compose pull && docker compose up -d

# Check status
docker compose ps

# Clean up resources
docker system prune
```

---

**🎉 Congratulations!** You now have Flowcase running. Start by launching your first droplet and exploring the platform.

**Need help?** Check the [FAQ](FAQ) or ask in [GitHub Discussions](https://github.com/flowcase/flowcase/discussions).