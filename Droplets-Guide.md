# Droplets Guide

This guide helps users understand droplets in Flowcase - what they are, how to use them, and how to get the most out of your containerized applications.

## 🌊 Understanding Droplets

### What are Droplets?

Droplets are ready-to-use applications and desktop environments that you can launch instantly through your web browser. Think of them as pre-configured software packages that run in isolated containers, providing you with secure, consistent access to applications without needing to install anything on your device.

> [!INFO]
> **Administrator Configuration:** Droplets are created and configured by system administrators. Users can launch available droplets but cannot create or modify droplet configurations themselves.

### How Droplets Work

1. **Container Technology**: Each droplet runs in its own isolated Docker container
2. **Browser Access**: Applications stream directly to your web browser
3. **No Installation**: No software required on your local device
4. **Instant Launch**: Applications start quickly and are ready to use
5. **Secure Isolation**: Each session is completely separated from others

### Types of Droplets

#### Desktop Environments
- **Full Operating Systems**: Complete Linux desktops (Ubuntu, Debian)
- **Lightweight Desktops**: Minimal environments for basic tasks
- **Specialized Environments**: Configured for specific workflows

#### Development Tools
- **Code Editors**: VS Code, Vim, Emacs with extensions
- **IDEs**: Complete development environments
- **Notebooks**: Jupyter, R Studio, data science tools
- **Build Environments**: Compilers, SDKs, development toolchains

#### Business Applications
- **Office Suites**: LibreOffice, document editors
- **Graphics Software**: GIMP, drawing applications
- **Browsers**: Secure, isolated web browsing
- **Communication**: Chat clients, video conferencing tools

#### Specialized Software
- **Scientific Applications**: Research and analysis tools
- **Educational Software**: Learning and training applications
- **Creative Tools**: Music, video, and art creation software

## 🚀 Using Droplets

### Launching a Droplet

1. **Browse Available Droplets** on your dashboard
2. **Click on a Droplet** you want to use
3. **Review Information** in the popup modal:
   - Application description
   - Resource requirements
   - Expected performance
4. **Click "Launch"** to start your instance
5. **Wait for Provisioning** (usually 30-60 seconds)
6. **Automatic Redirect** to your running application

### Understanding the Launch Process

#### What Happens When You Launch
1. **Container Creation**: System creates a new isolated container
2. **Resource Allocation**: CPU and memory assigned to your instance
3. **Application Startup**: Software initializes within the container
4. **Network Configuration**: Streaming connection established
5. **Ready to Use**: Application appears in your browser

#### Typical Launch Times
- **Simple Applications**: 15-30 seconds
- **Desktop Environments**: 30-60 seconds
- **Complex Software**: 60-120 seconds
- **Large Applications**: 2-3 minutes

### Working with Multiple Droplets

#### Running Multiple Instances
- **Simultaneous Use**: Launch several droplets at once
- **Resource Sharing**: System allocates resources fairly
- **Independent Sessions**: Each instance operates separately
- **Browser Tabs**: Open each instance in different tabs

#### Managing Your Instances
- **Dashboard View**: See all running instances at bottom of dashboard
- **Quick Access**: Click thumbnails to connect instantly
- **Instance Control**: Destroy instances when finished
- **Resource Monitoring**: Check usage and performance

## 🎮 Interacting with Droplets

### Browser Interface

#### Main Display Area
- **Application Window**: Full application interface
- **Responsive Design**: Adapts to browser window size
- **Quality Adjustment**: Automatic optimization for connection speed

#### Control Panel
- **Sidebar Access**: Click handle on left side to open/close
- **Connection Controls**: Reconnect, disconnect options
- **Settings Panel**: Adjust display and input preferences
- **File Management**: Upload and download capabilities

### Input Methods

#### Keyboard Input
- **Standard Typing**: Works like local applications
- **Keyboard Shortcuts**: Application shortcuts function normally
- **Special Keys**: Function keys, Ctrl+Alt combinations supported
- **Copy/Paste**: Browser clipboard integration (where supported)

#### Mouse Interaction
- **Point and Click**: Standard mouse operations
- **Right-Click Menus**: Context menus work as expected
- **Scroll Wheels**: Scrolling functions normally
- **Drag and Drop**: File operations within applications

#### Touch Support (Mobile)
- **Touch Navigation**: Tap to click, touch gestures
- **Pinch to Zoom**: Zoom in/out on content
- **Virtual Keyboard**: On-screen keyboard for text input
- **Gesture Controls**: Two-finger right-click equivalent

### Display Options

#### Resolution Settings
- **Automatic**: Matches your browser window size
- **Fixed Resolutions**: Choose specific dimensions
- **Custom Settings**: Set exact pixel dimensions
- **Orientation Support**: Portrait/landscape options

#### Quality Adjustments
- **Connection Speed**: Automatic optimization
- **Manual Override**: Force higher/lower quality
- **Bandwidth Saving**: Reduce quality for slow connections
- **Full Quality**: Maximum visual fidelity

## 📁 File Management

### Uploading Files to Droplets

#### Using the Control Panel
1. **Open Control Panel** (click left sidebar handle)
2. **Navigate to Upload Section**
3. **Choose Upload Method**:
   - Drag and drop files directly
   - Click browse to select files
   - Multiple file selection supported
4. **Monitor Upload Progress**
5. **Files Appear** in designated folder within droplet

#### File Upload Considerations
- **File Size Limits**: Check with administrator for limits
- **File Types**: Most file types supported
- **Upload Location**: Usually `/home/user/uploads/` or similar
- **Processing Time**: Large files may take time to upload

### Downloading Files from Droplets

#### File Access Methods
1. **Application Save**: Use application's save/export features
2. **File Browser**: Use built-in file manager if available
3. **Control Panel**: Download through Flowcase interface
4. **Direct Access**: Right-click files for download options

#### Common Download Locations
- **Desktop Files**: `/home/user/Desktop/`
- **Documents**: `/home/user/Documents/`
- **Downloads**: `/home/user/Downloads/`
- **Application Output**: Varies by application

### File Persistence

#### Session Storage
- **Default Behavior**: Files are temporary by default
- **Session Duration**: Files persist during your session
- **Instance Destruction**: Files deleted when instance ends
- **Important**: Save important work externally

#### Persistent Storage (If Configured)
- **Administrator Setup**: Some droplets may have persistent storage
- **User Profile**: Personal files may be preserved
- **Application Settings**: Preferences saved between sessions
- **Data Folders**: Specific directories maintained

> [!WARNING]
> **Storage Limitations:** Most droplets use temporary storage by default. Check with your administrator about which droplets (if any) have persistent storage enabled. Never assume your files will be saved between sessions unless explicitly confirmed.

## ⚙️ Customizing Your Experience

### Display Preferences

#### Screen Resolution
- **Auto-Detection**: System detects optimal resolution
- **Manual Selection**: Choose from preset options
- **Custom Resolution**: Enter specific dimensions
- **Performance Balance**: Higher resolution uses more bandwidth

#### Visual Quality
- **Automatic Mode**: Adapts to network conditions
- **High Quality**: Best visual experience
- **Performance Mode**: Optimized for speed
- **Bandwidth Saving**: Reduced quality for slow connections

### Keyboard and Input

#### Keyboard Layout
- **Language Support**: Multiple keyboard layouts
- **Regional Settings**: Localized key mappings
- **Special Characters**: International character support
- **Input Methods**: Alternative input methods where supported

#### Mouse Sensitivity
- **Pointer Speed**: Adjust mouse movement sensitivity
- **Click Response**: Fine-tune click responsiveness
- **Scroll Settings**: Customize scroll wheel behavior
- **Touch Sensitivity**: Mobile device touch responsiveness

### Audio Configuration

#### Audio Streaming
- **Enable/Disable**: Turn audio on/off
- **Volume Control**: Adjust output volume
- **Quality Settings**: Balance quality vs. bandwidth
- **Device Selection**: Choose audio output device (if supported)

## 📱 Mobile and Tablet Usage

### Mobile Browser Support

#### Supported Devices
- **iOS**: iPhone and iPad with Safari or Chrome
- **Android**: Phones and tablets with Chrome or Firefox
- **Browser Requirements**: Modern HTML5-capable browsers
- **Performance**: Newer devices provide better experience

#### Mobile-Specific Features
- **Touch Interface**: Optimized for touch interaction
- **Virtual Keyboard**: On-screen keyboard support
- **Orientation Support**: Portrait and landscape modes
- **Gesture Controls**: Multi-touch gestures for navigation

### Mobile Best Practices

#### Optimal Usage
- **Landscape Orientation**: Better screen real estate
- **Stable Connection**: Wi-Fi recommended over cellular
- **Close Other Apps**: Free up device resources
- **Good Lighting**: For better screen visibility

#### Touch Interaction Tips
- **Tap to Click**: Single tap acts as left-click
- **Long Press**: Acts as right-click
- **Two-Finger Scroll**: Scroll up/down in applications
- **Pinch Zoom**: Zoom in/out on content

## 🔧 Troubleshooting

### Common Issues

#### Connection Problems
**Symptoms**: Cannot connect to droplet, loading issues
**Solutions**:
- Refresh browser page
- Check internet connection
- Try different browser
- Clear browser cache
- Restart droplet instance

#### Display Issues
**Symptoms**: Black screen, distorted display, poor quality
**Solutions**:
- Adjust resolution settings
- Change quality settings
- Try fullscreen mode
- Check network bandwidth
- Restart browser

#### Input Problems
**Symptoms**: Keyboard not working, mouse issues
**Solutions**:
- Click in application window
- Check browser focus
- Try different input method
- Refresh connection
- Check for browser extensions interfering

#### Performance Issues
**Symptoms**: Slow response, lag, choppy video
**Solutions**:
- Lower resolution settings
- Reduce quality settings
- Close other browser tabs
- Check system resources
- Test network speed

### Getting Help

#### Self-Help Steps
1. **Refresh Page**: Solves many temporary issues
2. **Try Different Browser**: Test compatibility
3. **Check Network**: Ensure stable internet connection
4. **Restart Instance**: Destroy and re-launch droplet
5. **Clear Cache**: Remove temporary browser files

#### When to Contact Support
- Persistent connection failures
- Repeated application crashes
- Performance issues after troubleshooting
- File upload/download problems
- Feature requests or suggestions

#### Information to Provide
- **Droplet Name**: Which application you're using
- **Browser**: Type and version
- **Operating System**: Your device OS
- **Error Messages**: Exact text of any errors
- **Steps to Reproduce**: How to recreate the problem

## 💡 Tips for Best Experience

### Performance Optimization

#### Network Connection
- **Wired Connection**: Ethernet preferred over Wi-Fi
- **Bandwidth**: Higher bandwidth improves quality
- **Latency**: Lower ping times improve responsiveness
- **Stability**: Consistent connection prevents interruptions

#### Browser Optimization
- **Close Tabs**: Reduce browser memory usage
- **Disable Extensions**: Some extensions may interfere
- **Update Browser**: Use latest browser version
- **Hardware Acceleration**: Enable if available

### Productivity Tips

#### Workflow Organization
- **Multiple Instances**: Use different applications simultaneously
- **Browser Bookmarks**: Save direct links to frequently used droplets
- **Tab Management**: Organize instances in browser tabs
- **Session Planning**: Plan resource usage for multiple applications

#### Data Management
- **Regular Saves**: Save work frequently within applications
- **External Backup**: Download important files regularly
- **Cloud Integration**: Use cloud storage when possible
- **File Organization**: Keep files organized within droplets

### Security Awareness

#### Best Practices
- **Log Out**: Always log out when finished
- **Secure Networks**: Use trusted network connections
- **Sensitive Data**: Be cautious with confidential information
- **Shared Computers**: Don't save passwords or credentials

> [!INFO]
> **Account Security:** Users cannot change their own passwords in the current version. Contact your administrator for password changes or account security concerns. Always use secure networks when accessing Flowcase.

---

**Ready to get started?** Return to your [Dashboard](/) to explore available droplets and launch your first application!