# Admin Guide

This comprehensive guide covers all administrative functions in Flowcase, including user management, droplet configuration, system monitoring, and advanced administration tasks.

## 🔐 Admin Panel Access

### Accessing the Admin Panel

1. **Login** with an account that has admin privileges
2. **Click "Admin"** in the navigation bar (visible only to admins)
3. **Admin Panel Opens** - Full-screen modal with sidebar navigation

> [!INFO]
> **Permission Requirements:** Admin panel access requires the `perm_admin_panel` permission. Users must be assigned to groups with this permission to see admin functionality.

### Admin Panel Overview

The admin panel provides access to:
- **System Information** - Server status and resource monitoring
- **User Management** - Create, edit, and manage user accounts
- **Group Management** - Configure permissions and user groups
- **Droplet Management** - Add, configure, and manage droplets
- **Registry Management** - Manage container registries
- **Instance Management** - Monitor and control running instances
- **System Logs** - View application logs and troubleshooting

## 🖥️ System Management

### System Information Dashboard

The System tab provides an overview of:

#### **Server Status**
- **Flowcase Version** - Current application version
- **Docker Status** - Docker daemon connectivity
- **Database Status** - Database connection health
- **Uptime** - System running time

#### **Resource Monitoring**
- **CPU Usage** - Current processor utilization
- **Memory Usage** - RAM consumption
- **Disk Usage** - Storage space utilization
- **Active Containers** - Running droplet instances

#### **Container Statistics**
- **Total Instances** - All running containers
- **Active Users** - Currently connected users
- **Docker Images** - Cached container images
- **Registry Status** - Container registry connectivity

### Performance Monitoring

Monitor system performance through:

#### **Real-time Metrics**
```bash
# View container resource usage
docker stats

# Check system resources
htop
iostat

# Monitor network connections
netstat -an | grep :5000
```

#### **Log Analysis**
- Application logs in `data/flowcase.log`
- Docker container logs via `docker logs`
- System logs in Admin Panel → Logs

## 👥 User Management

### User Administration

#### **Viewing Users**
The Users tab displays:
- **Username** - User login identifier
- **Groups** - Assigned user groups
- **Created Date** - Account creation timestamp
- **Last Login** - Recent activity (if tracked)
- **Actions** - Edit, delete, reset password

> [!IMPORTANT]
> **Group Permission Inheritance:** Users inherit **ALL permissions** from **ALL assigned groups**. This is additive - if a user belongs to multiple groups, they get the combined permissions from all groups. There is no permission subtraction or override.

#### **Creating Users**

1. **Click "Add User"** in the Users tab
2. **Fill required fields:**
   - Username (unique identifier)
   - Password (temporary, user should change)
   - Groups (assign appropriate permissions)
3. **Save** to create the account
4. **Provide credentials** to the new user

> [!WARNING]
> **Password Policy:** Users cannot change their own passwords in the current version. All password changes must be done through the admin panel. Plan for secure credential distribution and regular password updates.

#### **Editing Users**

1. **Click edit icon** next to a user
2. **Modify fields:**
   - Change groups/permissions
   - Reset password
   - Update user information
3. **Save changes**

#### **Deleting Users**

1. **Click delete icon** next to a user
2. **Confirm deletion** - This action is irreversible
3. **Note**: Running instances for deleted users will be terminated

### Group Management

#### **Understanding Groups**

Groups define permissions for users:
- **Admin Group** - Full system access
- **User Group** - Basic droplet access
- **Custom Groups** - Specific permission sets

#### **Group Permissions**

| Permission | Description |
|------------|-------------|
| `perm_admin_panel` | Access to admin panel |
| `perm_view_instances` | View all user instances |
| `perm_edit_instances` | Manage all instances |
| `perm_view_users` | View user list |
| `perm_edit_users` | Create/edit/delete users |
| `perm_view_droplets` | View droplet catalog |
| `perm_edit_droplets` | Create/edit/delete droplets |
| `perm_view_registry` | View registry information |
| `perm_edit_registry` | Manage registries |
| `perm_view_groups` | View group information |
| `perm_edit_groups` | Create/edit/delete groups |

#### **Creating Groups**

1. **Navigate to Groups tab**
2. **Click "Add Group"**
3. **Configure settings:**
   - Display Name
   - Permission checkboxes
   - Protected status (prevents deletion)
4. **Save group**

#### **Default Groups**

**Admin Group** (Protected):
- All permissions enabled
- Cannot be deleted
- Full system access
- **Additive Permissions:** Users in both Admin and User groups get full admin access

**User Group** (Protected):
- Basic user permissions only
- Cannot be deleted
- Limited to using droplets
- **Safe for All Users:** Can be assigned to everyone as baseline permissions

> [!TIP]
> **Best Practice:** Assign the User group to all users as a baseline, then add specific groups (Admin, Developer, etc.) for additional permissions. This ensures consistent basic access while allowing role-specific capabilities.

## 🌊 Droplet Management

### Droplet Overview

Droplets are containerized applications users can launch. Management includes:
- Adding new droplets from registries
- Configuring droplet settings
- Managing images and resources
- Setting access controls

> [!WARNING]
> **Instance Management:** Deleting a droplet removes it from the user interface and prevents new instances, but does **not** automatically destroy existing running instances. You must manually destroy running instances if needed.

### Adding Droplets

#### **From Registry**

1. **Navigate to Registry tab**
2. **Browse available images**
3. **Click "Add"** next to desired image
4. **Configure droplet:**
   - Display Name
   - Description
   - Resource limits (CPU/Memory)
   - Image settings
5. **Save droplet**

#### **Manual Configuration**

1. **Go to Droplets tab**
2. **Click "Add Droplet"**
3. **Fill configuration:**

```yaml
Display Name: Ubuntu Desktop
Description: Full Ubuntu desktop environment
Docker Image: ubuntu:20.04-desktop
Registry: Docker Hub
CPU Cores: 2
Memory (MB): 2048
Persistent Profile: /home/user
```

### Droplet Configuration

#### **Basic Settings**
- **Display Name** - User-visible name
- **Description** - Purpose and features
- **Image Path** - Custom thumbnail (optional)
- **Type** - Container or remote server

#### **Container Settings**
- **Docker Image** - Container image name and tag
- **Registry** - Source registry URL
- **CPU Cores** - Allocated processor cores
- **Memory** - RAM allocation in MB
- **Persistent Path** - Data persistence location

#### **Advanced Configuration**

For advanced droplets, configure:

```python
# Custom environment variables
ENV_VARS = {
    'RESOLUTION': '1920x1080',
    'VNC_PASSWORD': 'generated_password',
    'NOVNC_PORT': '6080'
}

# Volume mounts
VOLUMES = {
    '/home/user/uploads': 'uploads',
    '/home/user/persistent': 'user_data'
}

# Port mappings
PORTS = {
    '6080/tcp': None,  # Auto-assign VNC port
    '80/tcp': None     # Auto-assign HTTP port
}
```

### Managing Droplet Images

#### **Image Pulling**

Flowcase automatically pulls images, but you can manage this:

1. **Automatic Pulling** - Configured in background
2. **Manual Refresh** - Force pull latest versions
3. **Image Cleanup** - Remove unused images

#### **Registry Configuration**

Configure multiple registries:

```python
REGISTRIES = [
    {
        'name': 'Docker Hub',
        'url': 'https://index.docker.io/v1/',
        'public': True,
        'credentials': None
    },
    {
        'name': 'Private Registry',
        'url': 'https://registry.company.com',
        'public': False,
        'credentials': {
            'username': 'registry_user',
            'password': 'registry_pass'
        }
    }
]
```

## 🚀 Instance Management

### Instance Overview

Monitor and manage all running droplet instances:

#### **Instance Information**
- **Instance ID** - Unique identifier
- **User** - Instance owner
- **Droplet** - Source droplet name
- **Status** - Running, starting, stopping
- **Created** - Launch timestamp
- **Resources** - CPU/Memory usage

#### **Instance Actions**

**View Instance:**
- Access running instance directly
- Monitor performance metrics
- View connection logs

**Destroy Instance:**
- Terminate running container
- Free allocated resources
- Remove persistent data (if configured)

### Bulk Instance Management

#### **Mass Operations**

```bash
# Stop all instances for maintenance
for instance in $(docker ps --filter "name=flowcase_generated_" --format "{{.Names}}"); do
    docker stop $instance
done

# Clean up orphaned containers
docker container prune

# Remove unused images
docker image prune
```

#### **Resource Management**

Monitor resource usage:

```bash
# View resource consumption by instance
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"

# Check disk usage
df -h
du -sh data/*
```

## 📊 System Monitoring

### Log Management

#### **Application Logs**

Access logs through Admin Panel → Logs:
- **Filter by level** - ERROR, WARNING, INFO, DEBUG
- **Search functionality** - Find specific events
- **Pagination** - Navigate large log files
- **Export logs** - Download for analysis

#### **Log Levels**

- **ERROR** - System errors requiring attention
- **WARNING** - Potential issues to monitor
- **INFO** - General operation information
- **DEBUG** - Detailed troubleshooting information

#### **External Log Analysis**

For production environments:

```bash
# Tail live logs
tail -f data/flowcase.log

# Search for errors
grep "ERROR" data/flowcase.log | tail -20

# Monitor Docker logs
docker logs -f flowcase-web

# System resource logs
journalctl -u docker.service | tail -20
```

### Performance Optimization

#### **Database Maintenance**

```python
# Regular database optimization
from __init__ import db

# Vacuum SQLite database
db.engine.execute('VACUUM')

# Analyze query performance
db.engine.execute('ANALYZE')

# Check database size
import os
db_size = os.path.getsize('data/flowcase.db')
print(f"Database size: {db_size / 1024 / 1024:.2f} MB")
```

#### **Container Optimization**

```bash
# Clean up unused resources
docker system prune -a

# Remove stopped containers
docker container prune

# Remove unused images
docker image prune

# Remove unused volumes
docker volume prune
```

## 🔒 Security Administration

### User Security

#### **Password Policies**

Implement security best practices:

```python
# Password requirements (future enhancement)
PASSWORD_POLICY = {
    'min_length': 8,
    'require_uppercase': True,
    'require_lowercase': True,
    'require_digits': True,
    'require_special': True,
    'max_age_days': 90
}
```

> [!INFO]
> **Current Limitations:** Password complexity enforcement and automatic expiration are not yet implemented. Administrators must manually enforce password policies and remind users to update passwords regularly.

#### **Session Management**

Monitor user sessions:
- Track active sessions
- Force logout capabilities (planned)
- Session timeout configuration (planned)
- Concurrent session limits (planned)

> [!INFO]
> **Session Control:** Advanced session management features are planned for future releases. Currently, sessions persist until logout or secret key changes.

### System Security

#### **Access Control**

- **Network isolation** - Container network separation
- **File permissions** - Proper file system security
- **Docker security** - Container runtime security
- **SSL/TLS** - Encrypted communication

#### **Audit Logging**

Track administrative actions:

```python
# Example audit log entry
{
    'timestamp': '2024-01-15T10:30:00Z',
    'admin_user': 'admin',
    'action': 'user_created',
    'target': 'new_user',
    'ip_address': '192.168.1.100',
    'result': 'success'
}
```

## 🛠️ Maintenance Tasks

### Regular Maintenance

#### **Daily Tasks**
- Check system resource usage
- Review error logs
- Monitor active instances
- Verify backup completion

#### **Weekly Tasks**
- Update Docker images
- Clean up unused containers
- Database maintenance
- Security updates

#### **Monthly Tasks**
- Full system backup
- Performance analysis
- User access review
- Capacity planning

### Backup and Recovery

#### **Data Backup**

```bash
#!/bin/bash
# Backup script example

BACKUP_DIR="/backup/flowcase/$(date +%Y-%m-%d)"
mkdir -p $BACKUP_DIR

# Backup database
cp data/flowcase.db $BACKUP_DIR/

# Backup configuration
tar -czf $BACKUP_DIR/config.tar.gz config/ docker-compose.yml

# Backup user data
tar -czf $BACKUP_DIR/data.tar.gz data/

echo "Backup completed: $BACKUP_DIR"
```

#### **Disaster Recovery**

```bash
#!/bin/bash
# Recovery script example

BACKUP_DIR="/backup/flowcase/2024-01-15"

# Stop services
docker compose down

# Restore database
cp $BACKUP_DIR/flowcase.db data/

# Restore configuration
tar -xzf $BACKUP_DIR/config.tar.gz

# Restart services
docker compose up -d

echo "Recovery completed"
```

## 🔧 Troubleshooting

### Common Admin Issues

#### **Docker Connection Problems**

```bash
# Check Docker daemon status
systemctl status docker

# Test Docker connectivity
docker version
docker ps

# Restart Docker service
sudo systemctl restart docker
```

#### **Database Issues**

```bash
# Check database file permissions
ls -la data/flowcase.db

# Test database connectivity
sqlite3 data/flowcase.db ".schema"

# Backup before repairs
cp data/flowcase.db data/flowcase.db.backup
```

#### **Performance Problems**

```bash
# Monitor system resources
htop
iotop
netstat -tulpn

# Check Docker resource usage
docker system df
docker stats

# Analyze logs for bottlenecks
grep "slow\|timeout\|error" data/flowcase.log
```

### Advanced Troubleshooting

#### **Container Debugging**

```bash
# Access running container
docker exec -it flowcase_generated_xxxx /bin/bash

# Check container logs
docker logs flowcase_generated_xxxx

# Inspect container configuration
docker inspect flowcase_generated_xxxx
```

#### **Network Diagnostics**

```bash
# Check port connectivity
netstat -tulpn | grep :5000
telnet localhost 5000

# Test Docker networking
docker network ls
docker network inspect flowcase_default_network
```

## 📋 Admin Checklist

### Daily Checklist
- [ ] Check system status dashboard
- [ ] Review error logs
- [ ] Monitor resource usage
- [ ] Verify backup completion
- [ ] Check running instances

### Weekly Checklist
- [ ] Update Docker images
- [ ] Clean up unused resources
- [ ] Review user access
- [ ] Update system packages
- [ ] Performance analysis

### Monthly Checklist
- [ ] Full system backup
- [ ] Security audit
- [ ] Capacity planning
- [ ] Update documentation
- [ ] Review and rotate logs

## 🆘 Emergency Procedures

### System Recovery

**Service Outage:**
1. Check Docker service status
2. Restart containers if needed
3. Verify database connectivity
4. Check network configuration

**Data Corruption:**
1. Stop all services immediately
2. Restore from latest backup
3. Verify data integrity
4. Restart services gradually

**Security Breach:**
1. Isolate affected systems
2. Change all passwords
3. Review access logs
4. Update security measures

## 📞 Support Resources

### Documentation
- [Troubleshooting Guide](Troubleshooting)
- [Configuration Reference](Configuration)
- [API Documentation](API-Documentation)

### Community
- GitHub Issues
- Community Forums
- Developer Chat

### Professional Support
- Enterprise support options
- Consulting services
- Custom development

---

**Remember**: Always test changes in a development environment before applying to production systems.