# Architecture Overview

This document provides a comprehensive overview of Flowcase's system architecture, covering components, data flow, security model, and technical implementation details.

## 🏗️ System Overview

Flowcase is a containerized web application that provides secure browser-based access to applications running in Docker containers. It consists of several interconnected components working together to deliver a seamless container streaming experience.

> [!INFO]
> **Architecture Status:** This documentation reflects the current single-host architecture implementation. Distributed and multi-host features are planned for future releases.

### High-Level Architecture

```mermaid
graph TB
    User[👤 Users] --> LB[Load Balancer/Nginx]
    LB --> Web[🌐 Flowcase Web App]
    Web --> DB[(🗄️ Database)]
    Web --> Docker[🐳 Docker Engine]
    Docker --> Containers[📦 User Containers]
    Web --> Registry[📚 Container Registries]
    
    subgraph "Flowcase Application"
        Web --> Auth[🔐 Authentication]
        Web --> Admin[👑 Admin Panel]
        Web --> API[🔗 REST API]
        Web --> Stream[📺 Stream Handler]
    end
    
    subgraph "Container Ecosystem"
        Docker --> Guac[🖥️ Guacamole Container]
        Docker --> Apps[📱 Application Containers]
        Containers --> VNC[🖼️ VNC/RDP Streaming]
    end
```

## 🧩 Component Architecture

### Core Components

#### 1. Web Application Layer
- **Flask Application**: Main web server handling HTTP requests
- **Gunicorn**: WSGI server for production deployment
- **Nginx**: Reverse proxy and static file serving
- **Session Management**: User authentication and session handling

#### 2. Database Layer
- **SQLAlchemy ORM**: Database abstraction layer
- **SQLite**: Default database (PostgreSQL/MySQL for production)
- **Migration System**: Database schema management

#### 3. Container Orchestration
- **Docker Engine**: Container runtime and management
- **Container Registry**: Image storage and distribution
- **Network Management**: Container networking and isolation

#### 4. Streaming Infrastructure
- **Apache Guacamole**: Remote desktop protocol gateway
- **VNC/RDP**: Remote desktop protocols
- **WebSocket**: Real-time communication for streaming

### Detailed Component Breakdown

```mermaid
graph LR
    subgraph "Frontend Layer"
        HTML[HTML Templates]
        CSS[CSS Styling]
        JS[JavaScript]
        WS[WebSocket Client]
    end
    
    subgraph "Application Layer"
        Flask[Flask App]
        Routes[Route Handlers]
        Models[SQLAlchemy Models]
        Utils[Utility Functions]
    end
    
    subgraph "Infrastructure Layer"
        Gunicorn[Gunicorn WSGI]
        Nginx[Nginx Proxy]
        Docker[Docker Engine]
        DB[(Database)]
    end
    
    HTML --> Flask
    CSS --> Nginx
    JS --> Routes
    WS --> Flask
    Routes --> Models
    Models --> DB
    Utils --> Docker
    Flask --> Gunicorn
    Gunicorn --> Nginx
```

## 📊 Data Model

### Entity Relationship Diagram

```mermaid
erDiagram
    User ||--o{ DropletInstance : creates
    User }|--|| Group : belongs_to
    Group ||--o{ Permission : has
    Droplet ||--o{ DropletInstance : spawns
    Registry ||--o{ Droplet : contains
    Log }|--|| User : generated_by
    
    User {
        string id PK
        string username
        string password
        string auth_token
        datetime created_at
        string groups
    }
    
    Group {
        string id PK
        string display_name
        datetime created_at
        boolean protected
        boolean perm_admin_panel
        boolean perm_view_instances
        boolean perm_edit_instances
        boolean perm_view_users
        boolean perm_edit_users
        boolean perm_view_droplets
        boolean perm_edit_droplets
        boolean perm_view_registry
        boolean perm_edit_registry
        boolean perm_view_groups
        boolean perm_edit_groups
    }
    
    Droplet {
        string id PK
        string display_name
        string description
        string image_path
        string droplet_type
        string container_docker_image
        string container_docker_registry
        int container_cores
        int container_memory
        string container_persistent_profile_path
        string server_ip
        int server_port
        string server_username
        string server_password
    }
    
    DropletInstance {
        string id PK
        string droplet_id FK
        string user_id FK
        datetime created_at
        datetime updated_at
    }
    
    Registry {
        int id PK
        datetime created_at
        string url
    }
    
    Log {
        int id PK
        datetime created_at
        string level
        string message
    }
```

### Data Flow

#### Application Initialization Flow
```mermaid
sequenceDiagram
    participant S as Startup
    participant C as Config
    participant D as Database
    participant U as Utils
    participant Docker as Docker
    
    S->>C: configure_app()
    C->>D: Create data/ directory
    C->>D: Generate/load secret key
    C->>D: Set SQLite URI
    S->>D: db.create_all()
    S->>U: initialize_app()
    U->>D: Check .firstrun file
    U->>D: Create default groups/users
    U->>D: Create default registry
    U->>Docker: init_docker()
    U->>Docker: cleanup_containers()
    U->>Docker: pull_images() (background)
```

#### Instance Creation Flow
```mermaid
sequenceDiagram
    participant U as User
    participant W as Web App
    participant D as Docker
    participant G as Guacamole
    participant C as Container
    
    U->>W: Request Instance
    W->>W: Validate User & Droplet
    W->>D: Create Container
    D->>C: Start Application Container
    D->>G: Start Guacamole Container
    C->>G: Register VNC/RDP Service
    G->>W: Container Ready
    W->>U: Instance URL with Token
    U->>G: Connect to Stream
    G->>C: Stream Desktop
```

#### Authentication Flow
```mermaid
sequenceDiagram
    participant U as User
    participant W as Web App
    participant S as Session Store
    participant D as Database
    
    U->>W: Login Request
    W->>D: Verify Credentials (bcrypt)
    D->>W: User Data
    W->>S: Create Flask Session
    S->>W: Session Cookie
    W->>U: Set HttpOnly Cookie
    
    Note over U,D: Subsequent Requests
    U->>W: API Request with Cookie
    W->>S: Validate Session
    S->>W: User Context
    W->>D: Check Permissions
    D->>W: Permission Data
    W->>U: Authorized Response
```

## 🔐 Security Architecture

### Security Implementation

#### 1. Application Security
- **Session Management**: Flask sessions with HttpOnly cookies
- **Password Hashing**: Bcrypt for secure password storage
- **Permission System**: Group-based RBAC implemented in `utils/permissions.py`
- **Input Validation**: Flask request validation and SQLAlchemy ORM protection

#### 2. Container Security
- **Container Isolation**: Each droplet instance runs in separate Docker container
- **Resource Limits**: CPU and memory constraints per droplet configuration
- **Network Segmentation**: Docker networks for container communication
- **Host Socket**: Limited Docker socket access for container management

#### 3. Authentication & Authorization Implementation

```python
# Actual permission checking from utils/permissions.py
class Permissions:
    @staticmethod
    def check_permission(userid, permission):
        user = User.query.filter_by(id=userid).first()
        groups = user.groups.split(",")  # CSV group IDs
        
        for group in groups:
            group = Group.query.filter_by(id=group).first()
            if not group:
                continue
            if getattr(group, permission):
                return True
        return False
```

#### 4. Logging and Audit Trail

```python
# Simplified logging from utils/logger.py
def log(level: str, message: str):
    """Log to database and console"""
    log_entry = Log(level=level, message=message)
    db.session.add(log_entry)
    db.session.commit()
    
    # Console output (respects debug mode)
    print(f"[{level}] | {timestamp} | {message}")
```

## 🔍 Monitoring & Observability

### Logging Architecture

```mermaid
graph LR
    App[Application] --> Logger[utils/logger.py]
    Logger --> DB[(Database Log Table)]
    Logger --> Console[Console Output]
    Console --> Docker[Docker Logs]
    Docker --> Monitoring[Log Aggregation]
```

### Actual Logging Implementation

**Log Levels**:
- `ERROR` - System errors requiring attention
- `WARNING` - Potential issues to monitor  
- `INFO` - General operation information
- `DEBUG` - Detailed information (only shown in debug mode)

**Log Storage**:
- **Database**: `Log` table in SQLite with structured log entries
- **Console**: Standard output captured by Docker logs
- **Admin Panel**: Web interface for viewing and filtering logs

### Health Monitoring

Basic health indicators available through admin panel:
- **Docker Status**: Connection to Docker daemon
- **Database Status**: SQLite database connectivity  
- **Version Info**: Current Flowcase version
- **Resource Usage**: Basic system statistics
- **Active Instances**: Running container count

## 🐳 Container Architecture

### Container Management Implementation

#### Docker Integration (`utils/docker.py`)

```python
# Actual Docker client initialization
def init_docker():
    global docker_client
    try:
        docker_client = docker.DockerClient(base_url="unix:///var/run/docker.sock")
        docker_client.ping()
        return docker_client
    except Exception as e:
        print(f"Docker connection failed: {str(e)}")
        return None

# Container cleanup implementation
def cleanup_containers():
    """Delete any existing flowcase containers"""
    containers = docker_client.containers.list(all=True)
    for container in containers:
        regex = re.compile(r"flowcase_generated_([a-z0-9]+(-[a-z0-9]+)+)", re.IGNORECASE)
        if regex.match(container.name):
            container.stop()
            container.remove()

# Image management
def pull_images():
    """Pull docker images for droplets"""
    droplets = Droplet.query.all()
    
    # Also pull Guacamole image
    droplets.append(Droplet(
        container_docker_registry="https://index.docker.io/v1/",
        container_docker_image="flowcaseweb/flowcase-guac:" + __version__
    ))
    
    for droplet in droplets:
        # Pull images with registry prefix handling
```

#### Container Lifecycle

1. **Image Management**: Auto-pulls droplet images and Guacamole streaming image
2. **Container Creation**: Generates unique container names with `flowcase_generated_` prefix  
3. **Resource Allocation**: Applies CPU/memory limits from droplet configuration
4. **Container Cleanup**: Automatic cleanup of stopped Flowcase containers
5. **Instance Tracking**: Database records for active instances

### Container Types

**Application Containers:**
- User droplet instances (Ubuntu, applications, etc.)
- Named with pattern: `flowcase_generated_{uuid}`
- Resource limits from droplet configuration
- Ephemeral by default unless persistent volumes configured

**System Containers:**
- Guacamole gateway containers for streaming
- Flowcase web application container
- Nginx reverse proxy container

## 📡 Communication Patterns

### API Communication
- **REST APIs**: Standard HTTP/JSON for CRUD operations
- **WebSocket**: Real-time streaming and file uploads
- **Session Cookies**: Authentication state management
- **AJAX**: Asynchronous frontend updates

### Inter-Service Communication
- **Docker Socket**: Container management via Docker API
- **Database Connections**: SQLAlchemy connection pooling
- **File System**: Shared volumes for data persistence
- **Network Calls**: HTTP for external registry access

### Message Flow Patterns

#### Request-Response Pattern
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database
    
    C->>A: HTTP Request
    A->>D: Query Data
    D->>A: Return Results
    A->>C: JSON Response
```

#### Event-Driven Pattern
```mermaid
sequenceDiagram
    participant U as User Action
    participant E as Event Handler
    participant D as Docker
    participant N as Notification
    
    U->>E: Trigger Event
    E->>D: Container Operation
    D->>E: Status Update
    E->>N: Notify User
```

## 🔧 Configuration Management

### Configuration Sources

Flowcase uses a simplified configuration approach:

1. **Command Line Arguments**: `--port` and `--debug` flags via `config/config.py`
2. **Configuration File**: `config/config.py` with basic settings
3. **Environment Variables**: Limited Docker/Flask environment variables  
4. **Automatic Defaults**: Secret key and database auto-generation

### Configuration Hierarchy
```
Command Line Arguments (Highest Priority)
↓
Configuration File (config/config.py)
↓  
Environment Variables (Docker)
↓
Automatic Defaults (Lowest Priority)
```

### Current Configuration Implementation

```python
# Actual implementation from config/config.py
def configure_app(app, config=None):
    # SQLite database (auto-created)
    app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///data/flowcase.db'
    app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
    
    # Auto-generate secret key if needed
    if not os.path.exists("data/secret_key"):
        # Creates 64-character random secret
        
    # Load secret key
    with open("data/secret_key", "r") as f:
        app.secret_key = f.read()
    
    # Override with custom config if provided
    if config:
        app.config.update(config)
```

### Key Configuration Areas

#### Application Configuration
- SQLite database connection (auto-managed)
- Secret key generation and loading
- Debug mode toggle via command line
- Port configuration via command line

#### Docker Configuration  
- Container registry: Defaults to `https://registry.flowcase.org`
- Image management: Auto-pulls droplet images and Guacamole image
- Container cleanup: Automatic cleanup of Flowcase containers
- Docker socket: Required at `/var/run/docker.sock`

#### Security Configuration
- Secret key: Auto-generated 64-character random string
- Session management: Flask sessions with secure cookies
- Container isolation: Docker container security boundaries
- Permission system: Group-based RBAC implementation

## 🚀 Deployment Architecture

### Current Implementation

#### Single-Host Deployment (Current)
```yaml
# Actual docker-compose.yml structure
services:
  web:
    image: flowcaseweb/flowcase
    container_name: flowcase-web
    volumes:
      - flowcase-data:/flowcase/data
      - flowcase-nginx-data:/flowcase/nginx  
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - FLASK_APP=run.py
      - FLASK_DEBUG=0
    ports:
      - "5000"
  
  nginx:
    image: nginx:1.28-alpine
    container_name: flowcase-nginx
    volumes:
      - flowcase-nginx-data:/etc/nginx/conf.d
    ports:
      - "80:80"
    depends_on:
      - web
```

#### Initialization Process

```mermaid
graph TD
    Start[Container Start] --> CheckData{data/ exists?}
    CheckData -->|No| CreateData[Create data/ directory]
    CreateData --> CheckFirstRun{.firstrun exists?}
    CheckData -->|Yes| CheckFirstRun
    CheckFirstRun -->|No| FirstRun[First Run Setup]
    CheckFirstRun -->|Yes| LoadConfig[Load Configuration]
    FirstRun --> CreateGroups[Create Admin/User Groups]
    CreateGroups --> CreateUsers[Create Default Users]
    CreateUsers --> CreateRegistry[Create Default Registry]
    CreateRegistry --> CreateFirstRunMarker[Create .firstrun file]
    CreateFirstRunMarker --> LoadConfig
    LoadConfig --> InitDocker[Initialize Docker Client]
    InitDocker --> CleanupContainers[Cleanup Old Containers]
    CleanupContainers --> StartApp[Start Application]
    StartApp --> BackgroundTasks[Start Background Tasks]
    BackgroundTasks --> Ready[Application Ready]
```

## 📈 Scalability & Performance

### Current Limitations

**Single-Host Architecture**:
- All containers run on single Docker host
- SQLite database limits concurrent access
- No built-in load balancing or clustering
- Resource sharing among all instances

> [!IMPORTANT]
> **Scalability Constraints:** The current architecture is designed for single-host deployment. While effective for many use cases, it has inherent scalability limitations that are addressed in the planned multi-host architecture.

**Scalability Bottlenecks**:
- SQLite database concurrent connections
- Single Docker daemon resource limits  
- Network bandwidth for streaming
- Host system CPU/memory constraints

### Performance Optimization

#### Current Implementation
- **Gunicorn Workers**: Configurable worker processes
- **Container Resource Limits**: Per-droplet CPU/memory allocation
- **Image Caching**: Docker image layer caching
- **Background Tasks**: Async image pulling

> [!INFO]
> **Database Limitation:** SQLite is currently the only supported database. PostgreSQL and MySQL support are planned to address concurrent access limitations.

#### Monitoring Points
- Container resource usage via `docker stats`
- Database file size and lock contention
- Host system resources (CPU, memory, disk)
- Network bandwidth utilization

## 🔄 Data Flow Patterns

### User Registration Flow (Actual Implementation)
```mermaid
graph TD
    Admin[👑 Admin] --> CreateUser[Admin Panel → Create User]
    CreateUser --> ValidateInput[Validate Username/Password]
    ValidateInput --> CheckExists{Username exists?}
    CheckExists -->|Yes| Error[Return Error]
    CheckExists -->|No| HashPassword[Hash Password with bcrypt]
    HashPassword --> GenerateToken[Generate Auth Token]
    GenerateToken --> AssignGroups[Assign Group IDs as CSV]
    AssignGroups --> SaveDatabase[(Save to Database)]
    SaveDatabase --> Success[User Created]
```

### Actual Logging Flow
```mermaid
graph TD
    Event[Application Event] --> LogCall[log(level, message)]
    LogCall --> CreateEntry[Create Log Database Entry]
    CreateEntry --> SaveDB[(Save to Database)]
    SaveDB --> CheckDebug{Debug Mode?}
    CheckDebug -->|Yes| PrintAll[Print All Levels]
    CheckDebug -->|No| PrintNonDebug[Print Non-DEBUG Only]
    PrintAll --> Console[Console Output]
    PrintNonDebug --> Console
    Console --> DockerLogs[Docker Logs]
```

## 📚 Architecture Resources

### Implementation Files
- **Configuration**: `config/config.py` - Simple configuration management
- **Docker Integration**: `utils/docker.py` - Container management
- **Setup/Initialization**: `utils/setup.py` - First-run setup
- **Permissions**: `utils/permissions.py` - RBAC implementation  
- **Logging**: `utils/logger.py` - Database and console logging

### Key Differences from Complex Architectures
- **Simplified Configuration**: No complex environment variable system
- **Single Database**: SQLite only, no multi-database support
- **Basic Logging**: Database + console, no log aggregation
- **Single-Host Only**: No clustering or distributed deployment
- **Minimal Dependencies**: Core Flask + Docker, minimal external services

> [!ROADMAP]
> **Future Enhancements:** The architecture is designed to evolve toward distributed deployment, advanced monitoring, and enterprise features while maintaining the current simplicity for smaller deployments.

---

**Note**: This architecture documentation reflects the actual current implementation. For planned features and roadmap items, refer to the GitHub repository issues and discussions.