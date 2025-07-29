# Droplet Management Guide

This guide covers comprehensive droplet management in Flowcase, including creating, configuring, and maintaining containerized applications.

## 🌊 Droplet Overview

Droplets are pre-configured containerized applications or desktop environments that users can launch and access through their web browsers. Each droplet represents a specific application configuration with defined resource requirements and container settings.

### What are Droplets?

- **Containerized Applications**: Docker-based isolated environments
- **User-Accessible**: Available for users to launch as instances
- **Resource-Defined**: CPU, memory, and storage specifications
- **Registry-Sourced**: Images pulled from container registries

> [!INFO]
> **Admin-Only Management:** Only administrators with `perm_edit_droplets` permission can create, modify, or delete droplets. Regular users can only launch available droplets as instances.

## 🔧 Droplet Administration

### Accessing Droplet Management

1. **Login** as an administrator with `perm_edit_droplets` permission
2. **Navigate** to Admin Panel → Droplets
3. **View** all configured droplets in the system

### Droplet Information Display

Each droplet shows:
- **Display Name** - User-visible application name
- **Description** - Purpose and features description
- **Type** - Container or remote server type
- **Image** - Docker image and registry information
- **Resources** - CPU cores and memory allocation
- **Actions** - Edit, delete, and management options

## ➕ Adding Droplets

### Method 1: From Registry

**Easiest method for pre-built applications:**

1. **Navigate** to Admin Panel → Registry
2. **Browse** available images from configured registries
3. **Click "Add"** next to desired application
4. **Configure** droplet settings:
   - **Display Name**: User-friendly name
   - **Description**: Application purpose and features
   - **Resource Limits**: CPU cores and memory
   - **Image Settings**: Usually pre-filled
5. **Save** to create the droplet

### Method 2: Manual Configuration

**For custom or private images:**

1. **Go to** Admin Panel → Droplets
2. **Click "Add Droplet"**
3. **Fill Complete Configuration**:

```yaml
Display Name: Custom Application
Description: Internal company application
Docker Image: myregistry.company.com/custom-app:v1.2
Registry: https://myregistry.company.com
CPU Cores: 2
Memory (MB): 2048
Persistent Profile: /home/user
```

## ⚙️ Droplet Configuration

### Basic Settings

#### Display Information
- **Display Name**: Clear, descriptive name users will see
- **Description**: Helpful explanation of application purpose
- **Image Path**: Optional custom thumbnail image
- **Type**: Currently supports "container" type

#### Example Display Settings
```
Display Name: "Visual Studio Code"
Description: "Web-based code editor with extensions"
Image Path: "/static/img/vscode.jpg"
Type: "container"
```

### Container Settings

#### Docker Configuration
- **Docker Image**: Full image name with tag (e.g., `ubuntu:20.04-desktop`)
- **Registry URL**: Source registry (e.g., `https://index.docker.io/v1/`)
- **Cores**: CPU cores allocated to container (1-8 recommended)
- **Memory**: RAM in MB (1024-8192 recommended)

#### Example Container Settings
```
Docker Image: "codercom/code-server:latest"
Registry: "https://index.docker.io/v1/"
CPU Cores: 2
Memory: 2048 MB
```

### Advanced Configuration

#### Persistent Storage
- **Profile Path**: Directory for user data persistence
- **Volume Mapping**: Custom mount points for data
- **Storage Limits**: Disk space allocations

```bash
# Example persistent configuration
Persistent Profile Path: "/home/coder"
# This preserves user files and settings between sessions
```

> [!IMPORTANT]
> **Storage Behavior:** By default, all droplet instances use **ephemeral storage** - files are lost when instances are destroyed. Persistent storage must be explicitly configured per droplet and requires proper host directory setup and permissions.

> [!WARNING]
> **Host Directory Requirements:** Persistent storage paths must exist on the Docker host and be accessible to the Docker daemon. Incorrect permissions can prevent container startup.

#### Resource Management
- **CPU Limits**: Prevent resource exhaustion
- **Memory Limits**: Avoid system impact
- **Network Configuration**: Container networking settings

```yaml
Resources:
  CPU: "2.0"      # 2 full CPU cores
  Memory: "2048M" # 2GB RAM
  Disk: "10G"     # 10GB storage (if configured)
```

## 📋 Droplet Types and Examples

### Desktop Environments

#### Ubuntu Desktop
```yaml
Display Name: "Ubuntu Desktop"
Description: "Full Ubuntu desktop environment with common applications"
Docker Image: "ubuntu:20.04-desktop"
CPU Cores: 2
Memory: 2048
Persistent Profile: "/home/ubuntu"
```

#### XFCE Desktop
```yaml
Display Name: "Lightweight Desktop"
Description: "XFCE desktop environment for low-resource usage"
Docker Image: "debian:xfce-vnc"
CPU Cores: 1
Memory: 1024
Persistent Profile: "/home/user"
```

### Development Tools

#### Visual Studio Code
```yaml
Display Name: "VS Code"
Description: "Web-based Visual Studio Code with extensions"
Docker Image: "codercom/code-server:latest"
CPU Cores: 2
Memory: 2048
Persistent Profile: "/home/coder"
```

#### Jupyter Notebook
```yaml
Display Name: "Jupyter Lab"
Description: "Python development environment with Jupyter"
Docker Image: "jupyter/scipy-notebook:latest"
CPU Cores: 2
Memory: 3072
Persistent Profile: "/home/jovyan"
```

### Business Applications

#### LibreOffice
```yaml
Display Name: "LibreOffice Suite"
Description: "Complete office productivity suite"
Docker Image: "libreoffice/online:latest"
CPU Cores: 1
Memory: 1536
Persistent Profile: "/home/user/Documents"
```

#### Web Browser
```yaml
Display Name: "Secure Browser"
Description: "Isolated web browsing environment"
Docker Image: "firefox/standalone-firefox:latest"
CPU Cores: 1
Memory: 1024
Persistent Profile: "/home/user/Downloads"
```

## 🔄 Managing Existing Droplets

### Editing Droplets

1. **Select Droplet** to modify
2. **Click Edit Icon**
3. **Update Configuration**:
   - Change resource allocations
   - Update image versions
   - Modify descriptions
   - Adjust persistent storage
4. **Save Changes**

### Important Editing Considerations

⚠️ **Before Modifying Active Droplets**:
- **Running Instances**: Changes don't affect currently running instances
- **Resource Changes**: May require instance restart to take effect
- **Image Updates**: New instances will use updated image
- **Testing**: Verify changes work before users depend on them

### Deleting Droplets

1. **Select Droplet** to remove
2. **Click Delete Icon**
3. **Confirm Deletion**
4. **Automatic Actions**:
   - Removes droplet from user interface
   - Stops accepting new instance requests
   - Existing instances continue running until terminated

> [!WARNING]
> **Instance Cleanup:** Deleting a droplet does NOT automatically destroy running instances. You must manually destroy active instances through Admin Panel → Instances if needed. This prevents data loss from accidental droplet deletion.

## 🐳 Container Image Management

### Image Sources

#### Public Registries
- **Docker Hub**: `https://index.docker.io/v1/`
- **Quay.io**: `https://quay.io`
- **GitHub Container Registry**: `https://ghcr.io`

#### Private Registries
- **Corporate Registries**: Internal company images
- **Custom Registries**: Self-hosted solutions
- **Cloud Registries**: AWS ECR, Azure ACR, Google GCR

### Image Requirements

For droplets to work properly, container images should include:

#### VNC/Remote Desktop Support
```dockerfile
# Essential for desktop applications
RUN apt-get install -y \
    tigervnc-standalone-server \
    tigervnc-xorg-extension \
    supervisor
```

#### Display Configuration
```dockerfile
# Set up display environment
ENV DISPLAY=:1
EXPOSE 5901

# VNC password and startup
RUN mkdir ~/.vnc
RUN echo "password" | vncpasswd -f > ~/.vnc/passwd
RUN chmod 600 ~/.vnc/passwd
```

#### Application Installation
```dockerfile
# Install your application
RUN apt-get install -y your-application

# Configure application settings
COPY app-config/ /etc/your-app/
```

### Creating Custom Images

#### Basic Structure
```dockerfile
FROM ubuntu:20.04

# Install desktop environment
RUN apt-get update && apt-get install -y \
    ubuntu-desktop-minimal \
    tigervnc-standalone-server \
    supervisor

# Install your application
RUN apt-get install -y your-custom-app

# Configure VNC and supervisor
COPY supervisord.conf /etc/supervisor/conf.d/
COPY startup.sh /usr/local/bin/

EXPOSE 5901
CMD ["supervisord", "-c", "/etc/supervisor/supervisord.conf"]
```

#### Testing Custom Images
```bash
# Build image
docker build -t my-custom-droplet .

# Test locally
docker run -d -p 5901:5901 my-custom-droplet

# Verify VNC connection
vncviewer localhost:5901

# Add to Flowcase after testing
```

## 📊 Registry Management

### Default Registry

Flowcase automatically configures the default registry:
- **URL**: `https://registry.flowcase.org`
- **Purpose**: Official Flowcase droplet images
- **Content**: Pre-built application containers

### Adding Custom Registries

1. **Navigate** to Admin Panel → Registry
2. **Click "Add Registry"**
3. **Enter Registry URL**: `https://your-registry.com`
4. **Save Registry**
5. **Browse Available Images**: Refresh to see new images

### Registry Authentication

For private registries requiring authentication:
```bash
# Docker login on host system
docker login your-private-registry.com

# Images will be accessible to Flowcase
```

## 🔍 Monitoring and Maintenance

### Image Updates

#### Automatic Updates
- Flowcase automatically pulls latest images periodically
- Background process updates image cache
- New instances use updated images automatically

> [!INFO]
> **Update Timing:** Image pulling happens in the background via the `pull_images()` function. The frequency depends on container restart cycles and manual triggers.

#### Manual Updates
```bash
# Force image pull
docker pull ubuntu:20.04-desktop

# Restart Flowcase to refresh cache
docker compose restart
```

### Resource Monitoring

#### Instance Resource Usage
```bash
# Monitor running containers
docker stats

# Check specific droplet instances
docker stats --filter "name=flowcase_generated_*"
```

#### System Resources
- **CPU Usage**: Monitor server load
- **Memory Usage**: Prevent overallocation
- **Disk Space**: Manage image storage
- **Network Bandwidth**: Track streaming usage

> [!TIP]
> **Resource Planning:** The system enforces 85% memory limit and 2x CPU oversubscription. Plan droplet resource allocations accordingly to support expected concurrent users.

### Cleanup Operations

#### Unused Images
```bash
# Remove unused Docker images
docker image prune

# Remove specific old images
docker rmi old-image:tag
```

#### Storage Management
```bash
# Check Docker disk usage
docker system df

# Clean up all unused resources
docker system prune -a
```

## 🛠️ Troubleshooting Droplets

### Common Issues

#### Droplet Won't Start
**Symptoms**: Instance creation fails
**Solutions**:
- Verify image exists and is accessible
- Check resource availability on host
- Review Docker logs for errors
- Validate image compatibility

#### Black Screen in Browser
**Symptoms**: Instance starts but shows no display
**Solutions**:
- Verify VNC service in container
- Check display configuration
- Review container logs
- Test image manually with VNC client

#### Performance Issues
**Symptoms**: Slow response or poor quality
**Solutions**:
- Increase CPU/memory allocation
- Check host system resources
- Optimize image size and configuration
- Review network bandwidth

### Advanced Troubleshooting

#### Container Debugging
```bash
# Access running instance
docker exec -it flowcase_generated_xxx bash

# Check VNC process
ps aux | grep vnc

# Verify display setup
echo $DISPLAY
```

#### Image Analysis
```bash
# Inspect image configuration
docker inspect your-droplet-image

# Test image manually
docker run -it --rm your-droplet-image bash
```

## 📋 Droplet Management Checklist

### Daily Tasks
- [ ] Monitor instance creation success rates
- [ ] Check system resource usage
- [ ] Review user feedback on applications
- [ ] Verify registry connectivity

### Weekly Tasks
- [ ] Update container images
- [ ] Clean up unused images
- [ ] Review droplet performance metrics
- [ ] Test new application versions

### Monthly Tasks
- [ ] Audit available droplets vs. user needs
- [ ] Plan new application additions
- [ ] Review and update resource allocations
- [ ] Conduct security scans of images

## 🚀 Best Practices

### Droplet Design
- **Resource Efficiency**: Right-size CPU and memory
- **User Experience**: Clear names and descriptions
- **Security**: Use trusted, updated images
- **Performance**: Optimize for streaming usage

### Image Management
- **Version Control**: Tag images with versions
- **Security**: Regular security updates
- **Size Optimization**: Minimize image size
- **Documentation**: Document custom images

### User Experience
- **Intuitive Names**: Clear application identification
- **Helpful Descriptions**: Explain purpose and features
- **Resource Balance**: Adequate performance without waste
- **Testing**: Verify functionality before deployment

---

**Next Steps**: After configuring droplets, review the [User Guide](User-Guide) to understand the end-user experience.