# Registry System Documentation

This guide provides detailed technical documentation about Flowcase's container registry system, including how registries work, registry management, and droplet distribution.

## 🏪 Registry Overview

Flowcase uses a registry system to distribute and manage droplet (container) images. Registries serve as catalogs of available applications and desktop environments that users can launch.

### Registry Types

1. **Flowcase Official Registry** - Default registry with curated droplets
2. **Docker Hub** - Public Docker registry integration
3. **Private Registries** - Custom organizational repositories (planned)
4. **Custom Registries** - Self-hosted solutions (planned)

> [!INFO]
> **Current Implementation:** Flowcase currently supports public registries without authentication. Private registry authentication and advanced registry features are planned for future releases.

## 🔧 Registry Implementation

### Database Model

Registries are stored in the `Registry` table:

```python
# From models/registry.py
class Registry(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    created_at = db.Column(db.DateTime, server_default=func.now())
    url = db.Column(db.String(255), nullable=False)
```

### Default Registry Creation

During first-run initialization:

```python
# From utils/setup.py - create_default_registry()
def create_default_registry():
    """Create default registry if none exists"""
    if Registry.query.count() == 0:
        flowcase_registry = Registry(url="https://registry.flowcase.org")
        db.session.add(flowcase_registry)
        db.session.commit()
```

## 📡 Registry API Integration

### Registry Information Fetching

Flowcase queries registries for metadata and available droplets:

```python
# From routes/admin.py - api_admin_registry()
try:
    import requests
    info = requests.get(f"{registry.url}/info.json").json()
    droplets = requests.get(f"{registry.url}/droplets.json").json()
except:
    info = {"name": "Failed to get info"}
    droplets = []
    log("ERROR", f"Failed to get registry info from {registry.url}")
```

### Expected Registry API Endpoints

A Flowcase-compatible registry must provide:

#### 1. Registry Information (`/info.json`)
```json
{
    "name": "Registry Name",
    "description": "Registry description",
    "version": "1.0",
    "maintainer": "admin@example.com",
    "website": "https://example.com"
}
```

#### 2. Droplet Catalog (`/droplets.json`)
```json
[
    {
        "name": "Ubuntu Desktop",
        "description": "Full Ubuntu desktop environment",
        "image": "ubuntu:20.04-desktop",
        "category": "Desktop Environment",
        "version": "20.04",
        "size": "1.2GB",
        "ports": ["6901", "4901", "4902"],
        "environment": ["DISPLAY", "VNC_RESOLUTION"],
        "persistent_paths": ["/home/user"],
        "requirements": {
            "memory": 2048,
            "cpu": 2,
            "storage": "2GB"
        },
        "tags": ["ubuntu", "desktop", "vnc"],
        "documentation": "https://example.com/docs/ubuntu",
        "icon": "https://example.com/icons/ubuntu.png"
    }
]
```

## 🛠️ Registry Management

### Adding Registries

Administrators can add registries through the admin panel:

```python
# From routes/admin.py - api_admin_edit_registry()
@admin_bp.route('/registry', methods=['POST', 'DELETE'])
@login_required
def api_admin_edit_registry():
    if request.method == 'POST':
        url = request.json.get('url')
        if not url:
            return jsonify({"success": False, "error": "URL is required"}), 400
            
        registry = Registry(url=url)
        db.session.add(registry)
        db.session.commit()
        
        return jsonify({"success": True, "message": "Registry added successfully"})
```

### Registry Validation

When adding a registry, Flowcase performs basic validation:

1. **URL Format Check** - Ensures valid URL format
2. **Connectivity Test** - Attempts to fetch `/info.json`
3. **API Compatibility** - Verifies expected JSON structure

### Removing Registries

```python
# DELETE method in api_admin_edit_registry()
if request.method == 'DELETE':
    registry_id = request.json.get('registry_id')
    registry = Registry.query.filter_by(id=registry_id).first()
    
    if not registry:
        return jsonify({"success": False, "error": "Registry not found"}), 404
        
    db.session.delete(registry)
    db.session.commit()
```

## 🐳 Image Management

### Image Pulling Strategy

Flowcase automatically pulls images from registries:

```python
# From utils/docker.py - pull_images()
def pull_images():
    """Pull docker images for droplets"""
    droplets = Droplet.query.all()
    
    # Add Guacamole image for streaming
    droplets.append(Droplet(
        container_docker_registry="https://index.docker.io/v1/",
        container_docker_image="flowcaseweb/flowcase-guac:" + __version__
    ))
    
    for droplet in droplets:
        if droplet.container_docker_image is None:
            continue
            
        log("INFO", f"Pulling Docker image {droplet.container_docker_image}")
        
        # Handle registry prefixes
        if droplet.container_docker_registry and "docker.io" not in droplet.container_docker_registry:
            registry = droplet.container_docker_registry.rstrip("/")
            image = f"{registry}/{droplet.container_docker_image}"
        else:
            image = droplet.container_docker_image
            
        # Extract tag or use 'latest'
        tag = image.split(":")[-1] if ":" in image else "latest"
        
        try:
            docker_client.images.pull(image, tag)
        except Exception as e:
            log("ERROR", f"Error pulling Docker image {droplet.container_docker_image}: {e}")
```

### Registry Priority and Image Resolution

**Image Resolution Order:**
1. **Explicit Registry** - If droplet specifies a registry URL
2. **Docker Hub** - Default for images without registry prefix
3. **Local Images** - Already downloaded images take precedence

**Registry URL Handling:**
```python
# Registry URL normalization
if droplet.container_docker_registry and "docker.io" not in droplet.container_docker_registry:
    # Custom registry: prepend registry URL
    image_name = f"{registry_url}/{image_name}"
else:
    # Docker Hub: use image name directly
    image_name = droplet.container_docker_image
```

## 📋 Droplet Creation from Registry

### Registry Browsing Flow

1. **Admin accesses Registry tab** in admin panel
2. **System fetches registry data** via HTTP requests
3. **Available droplets displayed** with metadata
4. **Admin clicks "Add"** to create droplet from registry

### Droplet Configuration Mapping

When creating a droplet from registry data:

```python
# Mapping registry JSON to Droplet model
new_droplet = Droplet(
    display_name=registry_droplet["name"],
    description=registry_droplet["description"],
    container_docker_image=registry_droplet["image"],
    container_docker_registry=registry.url,
    container_cores=registry_droplet["requirements"]["cpu"],
    container_memory=registry_droplet["requirements"]["memory"],
    droplet_type="container",  # Default type
    image_path=registry_droplet.get("icon", "/static/img/droplet_default.jpg")
)
```

## 🔐 Registry Security

### Authentication Support

**Public Registries:**
- No authentication required
- Direct HTTP/HTTPS access
- Examples: Docker Hub, Flowcase official registry

**Private Registries:**
- HTTP Basic Auth (planned feature)
- Token-based authentication (planned feature)
- TLS certificate validation

> [!INFO]
> **Authentication Status:** Private registry authentication is planned for future releases. Currently, only public registries are supported.

### Security Considerations

1. **HTTPS Enforcement** - Registries should use HTTPS
2. **Content Validation** - Validate JSON structure
3. **Image Verification** - Verify image signatures (future)
4. **Access Control** - Limit registry access to admins

> [!WARNING]
> **Security Limitations:** Image signature verification and advanced security features are planned but not yet implemented. Currently, basic HTTPS and JSON validation are the primary security measures.

## 🌐 Default Flowcase Registry

### Official Registry Structure

The default Flowcase registry (`https://registry.flowcase.org`) provides:

**Curated Droplets:**
- Desktop environments (Ubuntu, CentOS, Windows)
- Development tools (VS Code, IDEs)
- Applications (browsers, office suites)
- System utilities

**Quality Assurance:**
- Tested image compatibility
- Security updates
- Performance optimization
- Documentation and support

### Registry Metadata Example

```json
{
    "name": "Flowcase Official Registry",
    "description": "Curated collection of Flowcase droplets",
    "version": "1.0",
    "maintainer": "team@flowcase.org",
    "website": "https://flowcase.org",
    "categories": [
        "Desktop Environment",
        "Development Tools", 
        "Productivity Apps",
        "System Utilities"
    ],
    "total_droplets": 25,
    "last_updated": "2024-01-15T10:30:00Z"
}
```

## 🏗️ Creating Custom Registries

### Setting Up a Custom Registry

#### 1. Create Registry Structure
```
my-registry/
├── info.json          # Registry metadata
├── droplets.json      # Droplet catalog
├── icons/             # Droplet icons
│   ├── app1.png
│   └── app2.png
└── docs/              # Documentation
    ├── app1.md
    └── app2.md
```

#### 2. Configure Web Server
```nginx
# Nginx configuration for registry
server {
    listen 80;
    server_name registry.company.com;
    
    location / {
        root /var/www/registry;
        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods "GET, OPTIONS";
        add_header Access-Control-Allow-Headers "Content-Type";
    }
    
    location ~ \.(json)$ {
        add_header Content-Type application/json;
    }
}
```

#### 3. Populate Registry Data
```json
{
    "name": "Company Registry",
    "description": "Internal application registry",
    "version": "1.0",
    "maintainer": "admin@company.com"
}
```

#### 4. Add to Flowcase
```bash
# Through admin panel or API
curl -X POST http://flowcase.company.com/api/admin/registry \
  -H "Content-Type: application/json" \
  -d '{"url": "https://registry.company.com"}' \
  -b cookies.txt
```

### Registry Best Practices

**Image Management:**
- Use semantic versioning for image tags
- Provide multiple architecture support
- Optimize image size and layers
- Include comprehensive metadata

**Security:**
- Scan images for vulnerabilities
- Sign images with digital signatures
- Use HTTPS for all communications
- Implement access controls

**Documentation:**
- Provide clear installation instructions
- Document required environment variables
- Include troubleshooting guides
- Maintain changelogs

## 🔍 Registry Troubleshooting

### Common Registry Issues

#### 1. Registry Connection Failures
```bash
# Test registry connectivity
curl -I https://registry.example.com/info.json

# Check Flowcase logs
docker compose logs web | grep "Failed to get registry info"

# Test from container
docker compose exec web curl https://registry.example.com/info.json
```

#### 2. Invalid Registry Format
```bash
# Validate JSON structure
curl https://registry.example.com/info.json | python3 -m json.tool

# Check required fields
curl https://registry.example.com/droplets.json | jq '.[0] | keys'
```

#### 3. Image Pull Failures
```bash
# Check image availability
docker pull <registry>/<image>:<tag>

# Verify registry authentication
docker login <registry>

# Check Flowcase image pulling logs
docker compose logs web | grep "Error pulling Docker image"
```

### Registry Monitoring

**Health Checks:**
```bash
# Registry availability check
curl -f https://registry.example.com/info.json

# Droplet count verification
curl https://registry.example.com/droplets.json | jq 'length'

# Response time monitoring
time curl https://registry.example.com/info.json
```

**Error Patterns to Monitor:**
- HTTP timeout errors
- JSON parsing failures
- Image pull failures
- Registry authentication issues

## 📊 Registry Analytics

### Usage Tracking

Flowcase logs registry interactions:

```python
# Registry access logging
log("INFO", f"Fetching registry info from {registry.url}")
log("ERROR", f"Failed to get registry info from {registry.url}")
log("INFO", f"Pulling Docker image {droplet.container_docker_image}")
```

### Performance Metrics

Monitor these registry-related metrics:
- Registry response times
- Image pull success rates
- Droplet creation from registry
- Registry availability uptime

---

This registry system documentation provides comprehensive information about how Flowcase manages and interacts with container registries for droplet distribution and management.