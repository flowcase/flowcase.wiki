# Welcome to Flowcase Wiki

![Flowcase](https://img.shields.io/badge/Status-Development-yellow)
![License](https://img.shields.io/badge/license-MIT-blue)
![Docker](https://img.shields.io/badge/Docker-Required-blue)

**Flowcase** is a cutting-edge open-source container streaming platform that serves as a free and completely open-source alternative to Kasm Workspaces, enabling secure container streaming for your applications.

## 🌊 What is Flowcase?

Flowcase allows you to run applications inside Docker containers and stream them directly to users' web browsers. This enables:

- **Secure Application Delivery**: Isolate applications in containers while providing browser-based access
- **Zero Client Installation**: Users access applications through any modern web browser
- **Centralized Management**: Administrators control application deployment and user access
- **Resource Efficiency**: Dynamic container allocation based on demand

## ✨ Key Features

### 🔓 **Open Source & Free**
- MIT licensed and completely free
- Community-driven development
- No vendor lock-in

### 🔒 **Secure Streaming**
- Container isolation for security
- Web-based access without client software
- Encrypted communication

### 👥 **User Management**
- Role-based access control
- Group-based permissions
- Authentication system

### 🎛️ **Admin Dashboard**
- Comprehensive administration panel
- User and droplet management
- System monitoring and logs

### 🐳 **Docker Integration**
- Native Docker container support
- Registry integration
- Dynamic resource allocation

### 🌐 **Cross-Platform**
- Supports Windows, Linux, and macOS
- Browser-based client interface
- Mobile device compatibility

## 📚 Documentation Structure

### Getting Started
- **[Installation](Installation)** - Step-by-step setup guide
- **[Configuration](Configuration)** - Configuration options and settings
- **[Quick Start](Quick-Start)** - Get up and running quickly

### User Documentation
- **[User Guide](User-Guide)** - How to use Flowcase as an end user
- **[Droplets Guide](Droplets-Guide)** - Understanding and using droplets

### Administration
- **[Admin Guide](Admin-Guide)** - Complete administrator documentation
- **[User Management](User-Management)** - Managing users and permissions
- **[Droplet Management](Droplet-Management)** - Creating and managing droplets

### Technical Documentation
- **[API Documentation](API-Documentation)** - REST API reference
- **[Architecture](Architecture)** - System architecture overview
- **[Container Lifecycle](Container-Lifecycle)** - Detailed container management
- **[Registry System](Registry-System)** - Registry and droplet distribution
- **[Development Guide](Development-Guide)** - Contributing to Flowcase

### Support
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[Contributing](Contributing)** - How to contribute to the project

## 🚀 Quick Navigation

| I want to... | Go to |
|--------------|-------|
| Install Flowcase | [Installation Guide](Installation) |
| Configure my setup | [Configuration Guide](Configuration) |
| Use droplets as a user | [User Guide](User-Guide) |
| Manage users and system | [Admin Guide](Admin-Guide) |
| Develop or contribute | [Development Guide](Development-Guide) |
| Troubleshoot issues | [Troubleshooting](Troubleshooting) |

## ⚠️ Development Status

> [!CAUTION]
> This project is still in development and is not yet ready for production use. We do not currently support upgrading from older versions. Please use with caution.

> [!IMPORTANT]
> **First-Time Setup:** On initial startup, Flowcase generates random passwords for default admin and user accounts. These passwords are **only shown once** in container logs and are **not recoverable** if lost. Always save these credentials securely or change them immediately after first login.

> [!WARNING]
> **Data Persistence:** Ensure the `data/` directory is properly mounted as a persistent volume in your Docker setup. Loss of this directory results in complete data reset, including all users, droplets, and system configuration.

## 🆘 Need Help?

- 📖 Check the [FAQ](FAQ) for common questions
- 🐛 Report issues on [GitHub Issues](https://github.com/flowcase/flowcase/issues)
- 💬 Join our community discussions
- 📧 Security issues: security@flowcase.org

## 📄 License

Flowcase is released under the [MIT License](https://github.com/flowcase/flowcase/blob/main/LICENSE).

---

<div align="center">
Made with ❤️ by the Flowcase Team
</div>