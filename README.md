# <div align="center">🌊 **Flowcase**</div>

<div align="center">

![Flowcase](https://img.shields.io/badge/Status-Development-yellow)
![License](https://img.shields.io/badge/license-MIT-blue)
![Docker](https://img.shields.io/badge/Docker-Required-blue)

**A cutting-edge open-source container streaming platform**

</div>

> [!CAUTION]
> This project is still in development and is not yet ready for production use. We do not currently support upgrading from older versions. Please use with caution.

## What is Flowcase?

**Flowcase** is a free and completely open-source alternative to Kasm Workspaces, enabling secure container streaming for your applications.

Flowcase allows you to run applications inside Docker containers and stream them directly to users' web browsers using VNC/RDP protocols and Apache Guacamole streaming technology.

## Features

<div align="center">

| Open-Source | Secure Streaming | User-Friendly | Customizable | Multi-Platform |
|:-------------:|:------------------:|:----------------:|:--------------:|:--------------:|
| Completely free and community-driven | Stream applications securely using Docker | Easy to deploy and manage | Supports customization for various use cases | Supports Windows, Linux, and macOS |

</div>

### 🔓 **Open Source & Free**
- MIT licensed and completely free
- Community-driven development
- No vendor lock-in

### 🔒 **Secure Streaming**
- Container isolation for security
- Web-based access without client software
- Encrypted communication via HTTPS
- Group-based permission system

### 👥 **User Management**
- Role-based access control (RBAC)
- Group-based permissions with granular controls
- Default Admin and User groups
- Authentication with bcrypt password hashing

### 🎛️ **Admin Dashboard**
- Comprehensive administration panel
- User and droplet management
- System monitoring and logs stored in database
- Registry management for container images

### 🐳 **Docker Integration**
- Native Docker container support
- Automatic image pulling from registries
- Dynamic resource allocation (CPU/Memory)
- Container lifecycle management

### 🌐 **Cross-Platform**
- Supports Windows, Linux, and macOS hosts
- Browser-based client interface (no client installation)
- Mobile device compatibility

## Architecture Overview

Flowcase uses a simplified architecture:

- **Flask Web Application**: Main application with SQLite database
- **Docker Integration**: Direct Docker socket communication
- **Guacamole Streaming**: `flowcaseweb/flowcase-guac` container for VNC/RDP streaming
- **Nginx Reverse Proxy**: Static file serving and load balancing
- **Single-Host Deployment**: All services run on one Docker host

## Prerequisites

Before getting started, ensure you have:

- Docker and Docker Compose installed on your machine
- Sudo/root access
- Basic knowledge of container management

## Setup Instructions

### 1. Download the `docker-compose.yml` file and place it in a folder of your choice.

```shell
curl -L https://raw.githubusercontent.com/flowcase/flowcase/refs/heads/main/docker-compose.yml -o docker-compose.yml
```

### 2. Launch with Docker Compose

```shell
docker compose up -d
```

> [!NOTE]
> Default admin and user logins will be displayed in the terminal output on initial startup.

**To find default credentials:**
```shell
docker compose logs web | grep -A 10 "Created default users"
```

### 3. Access Flowcase

Open your browser and navigate to:

```
http://localhost:80
```

## First Run Behavior

On initial startup, Flowcase automatically:

1. **Creates data directory**: `data/` folder for database and files
2. **Generates secret key**: Random 64-character secret stored in `data/secret_key`
3. **Initializes database**: SQLite database at `data/flowcase.db`
4. **Creates default groups**: Admin (full permissions) and User (basic permissions)
5. **Creates default users**: Admin and user accounts with random passwords
6. **Creates default registry**: Points to `https://registry.flowcase.org`
7. **Creates first-run marker**: `data/.firstrun` file to prevent re-initialization

> [!IMPORTANT]
> **Password Recovery:** The default admin and user passwords are **only displayed once** in the container logs during first startup. These passwords are **not recoverable** if lost. If you lose access, you must reset the database or manually create a new admin user as described in the Troubleshooting Guide.

> [!WARNING]
> **Data Persistence:** The `data/` directory (including `flowcase.db`, `secret_key`, and `.firstrun`) **must be persisted** across container restarts and upgrades. If these files are lost, all user data, settings, and sessions will be reset to defaults.

## Key Components

### Database
- **SQLite**: Simple file-based database (`data/flowcase.db`)
- **Auto-creation**: Database and tables created automatically
- **No external dependencies**: No PostgreSQL/MySQL setup required currently

### Logging
- **Database storage**: Logs stored in SQLite `