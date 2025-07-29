# Frequently Asked Questions (FAQ)

This FAQ addresses the most common questions about Flowcase installation, configuration, usage, and troubleshooting.

## 🚀 Getting Started

### What is Flowcase?

**Q: What exactly is Flowcase?**

A: Flowcase is an open-source container streaming platform that allows you to run applications in Docker containers and stream them directly to users' web browsers. It's a free alternative to Kasm Workspaces, providing secure, browser-based access to applications without requiring any client-side software installation.

**Q: How does Flowcase work?**

A: Flowcase works by:
1. Running applications inside isolated Docker containers
2. Using VNC/RDP protocols to capture the desktop/application output
3. Streaming the visual output to web browsers via WebSocket connections
4. Handling user input (mouse, keyboard) and sending it back to the container

**Q: What are "droplets"?**

A: Droplets are pre-configured containerized applications or desktop environments that users can launch. Each droplet represents a specific application (like Ubuntu Desktop, VS Code, etc.) with its own configuration, resource requirements, and container image.

### System Requirements

**Q: What are the minimum system requirements?**

A: 
- **OS**: Linux, Windows, or macOS
- **RAM**: 2GB minimum, 4GB+ recommended
- **Storage**: 5GB free space minimum
- **CPU**: x86_64 architecture
- **Software**: Docker 20.0+ with Docker Compose

**Q: Can I run Flowcase on a Raspberry Pi?**

A: While technically possible on ARM-based systems, Flowcase is primarily designed for x86_64 architecture. Performance may be limited on ARM devices like Raspberry Pi, especially when running multiple instances.

**Q: How many concurrent users can Flowcase support?**

A: This depends on:
- Server resources (CPU, RAM, bandwidth)
- Types of applications being streamed
- User activity levels

As a rough guide:
- Small deployment: 5-10 concurrent users on 4GB RAM
- Medium deployment: 20-50 concurrent users on 16GB RAM
- Large deployment: 100+ users with proper scaling

## 📦 Installation & Setup

### Installation Questions

**Q: Do I need to install anything on client computers?**

A: No! That's the beauty of Flowcase. Users only need a modern web browser (Chrome, Firefox, Safari, Edge). No additional software or plugins are required on client devices.

**Q: Can I install Flowcase without Docker?**

A: No, Docker is a core requirement. Flowcase relies heavily on Docker for container management, isolation, and the entire streaming infrastructure.

**Q: The installation seems stuck at "docker compose up". What should I do?**

A: This usually means Docker is downloading container images, which can take time depending on your internet connection. You can:
```bash
# Check progress
docker compose logs -f

# Or run in foreground to see output
docker compose up
```

**Q: I get "permission denied" errors during installation. How do I fix this?**

A: Add your user to the Docker group:
```bash
sudo usermod -aG docker $USER
# Logout and login again, or run:
newgrp docker
```

### Configuration Questions

**Q: How do I change the default port from 80?**

A: Edit your `docker-compose.yml` file:
```yaml
ports:
  - "8080:80"  # Change 80 to your desired port
```

**Q: Can I use a custom domain name?**

A: Yes! Configure your reverse proxy (Nginx/Apache) to point to Flowcase, and set up DNS records for your domain. See the [Configuration Guide](Configuration) for details.

**Q: Where are the default login credentials?**

A: Check the container logs on first startup:
```bash
docker compose logs web | grep -A 10 "Created default users"
```

> [!CRITICAL]
> **One-Time Display:** Default credentials are only shown during first startup and **cannot be recovered** if lost. Always save these credentials immediately or change them after first login.

## 👥 Users & Administration

### User Management

**Q: How do I create new users?**

A: Only administrators can create users:
1. Login as admin
2. Go to Admin Panel → Users
3. Click "Add User"
4. Fill in username, password, and assign groups

**Q: Can users change their own passwords?**

A: Currently, password changes must be done by administrators through the admin panel. Self-service password changes are planned for future releases.

> [!INFO]
> **Current Limitation:** Users cannot change their own passwords in the current version. This is a planned feature for future releases. Administrators must handle all password changes through the admin panel.

**Q: What's the difference between Admin and User groups?**

A: 
- **Admin Group**: Full system access, can manage users, droplets, and system settings
- **User Group**: Basic access, can only launch and use droplets

**Q: Can I integrate with LDAP/Active Directory?**

A: LDAP integration is planned for future releases but not currently available. Currently, Flowcase uses its own internal user database.

> [!ROADMAP]
> **Authentication Roadmap:** LDAP/Active Directory integration, SSO support, and external authentication providers are all planned features for future releases. Currently, only internal user management is supported.

### Permissions

**Q: How do permissions work in Flowcase?**

A: Flowcase uses a group-based permission system:
- Users belong to one or more groups
- Groups have specific permissions (view/edit users, droplets, etc.)
- A user's effective permissions are the combination of all their groups

> [!TIP]
> **Permission Strategy:** Permissions from multiple groups are additive - users get all permissions from all assigned groups combined.

**Q: Can I create custom permission groups?**

A: Yes! Administrators can create custom groups with specific permission combinations in Admin Panel → Groups.

## 🌊 Droplets & Containers

### Droplet Management

**Q: How do I add new applications/droplets?**

A: Administrators can add droplets via:
1. Admin Panel → Registry (browse available images)
2. Admin Panel → Droplets → Add Droplet (manual configuration)

**Q: Can I create my own droplet images?**

A: Yes! You can:
1. Create custom Docker images with your applications
2. Push them to a registry (Docker Hub, private registry)
3. Add them as droplets in Flowcase

**Q: How much resources should I allocate to droplets?**

A: Recommended starting points:
- **Light applications**: 1 CPU core, 1GB RAM
- **Desktop environments**: 2 CPU cores, 2GB RAM
- **Heavy applications**: 4+ CPU cores, 4GB+ RAM

**Q: Can users access files between different droplet instances?**

A: By default, no. Each instance is isolated. However, you can configure persistent volumes or shared storage for specific use cases.

> [!IMPORTANT]
> **File Persistence:** Most droplets use temporary storage by default. Only droplets specifically configured with persistent storage by administrators will preserve files between sessions. Always check with your administrator about which droplets support persistence.

### Container Issues

**Q: Why do my droplet instances keep stopping?**

A: Common causes:
- Resource limits exceeded (CPU/memory)
- Application crashes inside container
- Docker daemon issues
- Insufficient system resources

Check container logs: `docker logs <container_name>`

**Q: Can I connect to a droplet instance via SSH?**

A: Droplets are designed for browser-based access. However, for troubleshooting, administrators can access containers:
```bash
docker exec -it flowcase_generated_xxx bash
```

## 🔧 Technical Questions

### Performance

**Q: Why is my streaming performance poor?**

A: Common causes and solutions:
- **Network**: Check bandwidth and latency
- **Resolution**: Lower the screen resolution
- **Browser**: Close unnecessary tabs, try different browsers
- **Resources**: Ensure adequate server CPU/RAM

**Q: Can I improve video quality?**

A: You can:
- Increase container memory allocation
- Use higher resolution settings
- Ensure sufficient bandwidth
- Optimize network configuration

**Q: How do I monitor system performance?**

A: Use these commands:
```bash
# Container resource usage
docker stats

# System resources
htop

# Flowcase logs
docker compose logs -f
```

### Security

**Q: Is Flowcase secure for production use?**

A: Flowcase includes several security features:
- Container isolation
- User authentication and authorization
- Session management
- Network security

However, as it's in development, review security thoroughly for production use.

> [!WARNING]
> **Production Security:** While Flowcase includes security measures, it's still in development. Features like password complexity enforcement, session timeouts, and advanced audit logging are planned for future releases.

**Q: How do I enable HTTPS/SSL?**

A: Set up a reverse proxy (Nginx) with SSL certificates. See the [Configuration Guide](Configuration#ssl-tls-configuration) for detailed instructions.

**Q: Can I use Flowcase on the public internet?**

A: Yes, but ensure proper security measures:
- Enable HTTPS
- Use strong passwords
- Configure firewall rules
- Regular security updates
- Consider VPN access for sensitive environments

### Data & Storage

**Q: Where is user data stored?**

A: 
- **Database**: `data/flowcase.db` (user accounts, droplets, settings)
- **Logs**: Container logs and `data/flowcase.log`
- **User files**: Inside container instances (ephemeral by default)

**Q: How do I backup Flowcase data?**

A: Backup these components:
```bash
# Database and configuration
cp data/flowcase.db backup/
cp docker-compose.yml backup/
cp -r config/ backup/

# Container volumes (if using persistent storage)
docker run --rm -v flowcase_data:/data -v $(pwd):/backup alpine tar czf /backup/data.tar.gz /data
```

**Q: Are user files persistent between sessions?**

A: By default, no. Container data is ephemeral. For persistence, configure persistent volumes in droplet settings.

> [!IMPORTANT]
> **File Persistence:** Most droplets use temporary storage by default. Only droplets specifically configured with persistent storage by administrators will preserve files between sessions. Always check with your administrator about which droplets support persistence.

## 🔄 Troubleshooting

### Common Issues

**Q: I can't access Flowcase from other computers on my network. Why?**

A: Check:
1. Firewall settings (allow port 80/443)
2. Docker port binding (ensure `0.0.0.0:80:80` not `127.0.0.1:80:80`)
3. Network connectivity

**Q: The admin panel shows "Docker not connected". How do I fix this?**

A: 
1. Verify Docker is running: `sudo systemctl status docker`
2. Check Docker socket: `ls -la /var/run/docker.sock`
3. Restart Flowcase: `docker compose restart`

**Q: I see "Database locked" errors. What should I do?**

A: 
```bash
# Stop containers
docker compose down

# Check file permissions
chmod 644 data/flowcase.db

# Restart
docker compose up -d
```

**Q: My containers start but show a black screen. Why?**

A: This usually indicates VNC/display issues:
1. Check container logs for errors
2. Restart the container
3. Verify the container image supports VNC

### Getting Help

**Q: Where can I get support?**

A: 
1. **Documentation**: Check the [wiki](Home) first
2. **GitHub Issues**: Report bugs and request features
3. **Community**: GitHub Discussions and forums
4. **Troubleshooting**: Detailed [troubleshooting guide](Troubleshooting)

**Q: How do I report a bug?**

A: 
1. Check existing [GitHub issues](https://github.com/flowcase/flowcase/issues)
2. Gather diagnostic information:
   ```bash
   docker compose ps
   docker compose logs --tail=50
   uname -a
   docker --version
   ```
3. Create a new issue with detailed information

**Q: Can I contribute to Flowcase development?**

A: Absolutely! See the [Contributing Guide](Contributing) for information on:
- Code contributions
- Documentation improvements
- Bug reports and feature requests
- Testing and feedback

## 🚀 Advanced Usage

### Scaling & Production

**Q: How do I scale Flowcase for more users?**

A: Scaling strategies:
1. **Vertical scaling**: Increase CPU/RAM on existing server
2. **Horizontal scaling**: Multiple Flowcase instances with load balancer
3. **Database scaling**: PostgreSQL with clustering
4. **Container distribution**: Spread containers across multiple hosts

**Q: Can I use Flowcase in Kubernetes?**

A: While possible, Flowcase is currently designed for Docker Compose. Kubernetes support is being considered for future versions.

**Q: How do I set up high availability?**

A: For HA setup:
1. Multiple Flowcase instances behind load balancer
2. Shared database (PostgreSQL cluster)
3. Shared storage for persistent data
4. Health checks and automatic failover

### Customization

**Q: Can I customize the Flowcase interface?**

A: Currently, customization options are limited. You can:
- Modify CSS files in the static directory
- Customize templates (with development knowledge)
- Contribute improvements to the project

**Q: How do I add custom applications?**

A: Create Docker images with your applications:
1. Build image with your app + VNC/desktop environment
2. Push to a registry
3. Add as droplet in Flowcase admin panel

**Q: Can I integrate Flowcase with other systems?**

A: Yes, through:
- REST API for programmatic access
- Database integration for user management
- Custom authentication providers (future feature)

## 📈 Future Features

**Q: What features are planned for future releases?**

A: Planned features include:
- LDAP/Active Directory integration
- Self-service password changes
- Enhanced monitoring and metrics
- Kubernetes support
- Plugin system
- Advanced networking features
- Session management controls
- Password complexity enforcement

> [!ROADMAP]
> **Development Priority:** Authentication improvements (LDAP, self-service passwords) and monitoring features are high priority items for upcoming releases.

**Q: Is there a roadmap available?**

A: Check the GitHub repository for:
- Project roadmap
- Issue tracker for planned features
- Community discussions about future development

**Q: How can I request new features?**

A: 
1. Check existing [GitHub issues](https://github.com/flowcase/flowcase/issues)
2. Search for similar feature requests
3. Create a new feature request with detailed use case
4. Participate in community discussions

---

## 📞 Still Need Help?

If your question isn't answered here:

1. **Search the Documentation**: Check other wiki pages
2. **Browse GitHub Issues**: Someone might have asked similar questions
3. **Ask the Community**: GitHub Discussions
4. **Report Issues**: Create a GitHub issue for bugs or problems

**Remember**: The Flowcase community is here to help! Don't hesitate to ask questions or contribute to discussions.

---

**💡 Tip**: Bookmark this FAQ and check back regularly as we add new questions and answers based on community feedback!