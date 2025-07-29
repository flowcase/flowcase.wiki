# User Management Guide

This guide covers comprehensive user management in Flowcase, including creating, managing, and organizing users and permissions.

## 👥 User Overview

Flowcase uses a group-based permission system where:
- Users are assigned to one or more groups
- Groups define permissions through boolean flags
- Users inherit all permissions from their assigned groups

> [!IMPORTANT]
> **Permission Inheritance:** User permissions are **additive** across all assigned groups. If a user belongs to multiple groups, they receive the **combined permissions** from all groups. There is no permission subtraction or conflict resolution - users always get the maximum permissions available from their group memberships.

## 🔐 User Administration

### Accessing User Management

1. **Login** as an administrator
2. **Navigate** to Admin Panel → Users
3. **View** all users in the system

> [!INFO]
> **Required Permissions:** User management requires `perm_view_users` to view the user list and `perm_edit_users` to create, modify, or delete users.

### User Information Display

Each user shows:
- **Username** - Unique login identifier
- **Groups** - Assigned permission groups (displayed as group names)
- **Created Date** - Account creation timestamp
- **Actions** - Edit, delete, and manage options

## ➕ Creating Users

### Step-by-Step User Creation

1. **Click "Add User"** in the Users section
2. **Fill Required Information**:
   - **Username**: Must be unique, alphanumeric characters
   - **Password**: Temporary password (users cannot change themselves)
   - **Groups**: Select appropriate permission groups
3. **Save User** to create the account
4. **Provide Credentials** to the new user securely

> [!WARNING]
> **Password Limitations:** Users **cannot change their own passwords** in the current version. All password changes must be performed by administrators through the admin panel. Plan for secure credential distribution and a process for password update requests.

### Best Practices for User Creation

- **Strong Passwords**: Use complex temporary passwords
- **Appropriate Groups**: Start with minimal permissions, expand as needed
- **Documentation**: Keep records of user purposes and access levels
- **Security**: Deliver credentials through secure channels

## ✏️ Editing Users

### Modifying User Accounts

1. **Click Edit Icon** next to the user
2. **Update Fields**:
   - Change group assignments
   - Reset passwords
   - Modify user information
3. **Save Changes** to apply updates

### Common Edit Operations

#### Changing User Groups
- **Add Groups**: Assign additional permissions
- **Remove Groups**: Reduce access levels
- **Replace Groups**: Complete permission overhaul

> [!TIP]
> **Group Strategy:** Consider assigning the "User" group to all users as a baseline, then adding specific role groups (Admin, Developer, Support) for additional permissions. This ensures consistent basic access.

#### Password Resets
- **Generate New Password**: Create secure temporary password
- **Notify User**: Inform user of password change
- **Force Change**: Require user to update on next login (planned feature)

> [!INFO]
> **Future Enhancement:** Self-service password changes and forced password updates on next login are planned for future releases.

## 🗑️ Deleting Users

### User Deletion Process

1. **Select User** to delete
2. **Click Delete Icon** next to the user
3. **Confirm Deletion** - This action is irreversible
4. **Automatic Cleanup**: System terminates user's running instances

### Important Considerations

⚠️ **Before Deleting Users**:
- **Data Backup**: Ensure important user data is preserved
- **Instance Termination**: All running instances will be destroyed
- **Access Transfer**: Transfer any shared resources if needed
- **Notification**: Inform affected users of account removal

## 👑 Group Management

### Understanding Groups

Flowcase includes two default groups:

#### Admin Group (Protected)
- **Full System Access**: All permissions enabled
- **Cannot be Deleted**: Protected status prevents removal
- **Administrative Tasks**: User management, system configuration
- **Resource Management**: Full droplet and instance control

#### User Group (Protected)
- **Basic Access**: Limited to using droplets
- **Cannot be Deleted**: Protected status prevents removal
- **Droplet Usage**: Launch and manage own instances
- **Restricted Access**: No administrative functions

### Creating Custom Groups

1. **Navigate to Groups** section in admin panel
2. **Click "Add Group"**
3. **Configure Group Settings**:
   - **Display Name**: Human-readable group name
   - **Protection Status**: Prevent accidental deletion
   - **Permissions**: Check appropriate permission boxes
4. **Save Group** to create

### Group Permissions Reference

| Permission | Description | Use Case |
|------------|-------------|----------|
| `perm_admin_panel` | Access admin interface | System administrators |
| `perm_view_users` | View user list | User managers, auditors |
| `perm_edit_users` | Create/modify/delete users | HR, IT administrators |
| `perm_view_instances` | View all instances | Monitoring, support |
| `perm_edit_instances` | Manage all instances | System operators |
| `perm_view_droplets` | View available droplets | All users typically |
| `perm_edit_droplets` | Create/modify droplets | Application managers |
| `perm_view_registry` | View registry information | DevOps, developers |
| `perm_edit_registry` | Manage container registries | Infrastructure admins |
| `perm_view_groups` | View group information | Auditors, managers |
| `perm_edit_groups` | Create/modify groups | Security administrators |

### Example Custom Groups

#### Developer Group
```
Permissions:
✓ perm_view_droplets
✓ perm_edit_droplets
✓ perm_view_registry
✓ perm_edit_registry
✗ perm_admin_panel
✗ perm_edit_users
```

#### Support Team Group
```
Permissions:
✓ perm_view_users
✓ perm_view_instances
✓ perm_edit_instances
✓ perm_view_droplets
✗ perm_edit_users
✗ perm_edit_droplets
```

#### Manager Group
```
Permissions:
✓ perm_admin_panel
✓ perm_view_users
✓ perm_view_instances
✓ perm_view_droplets
✓ perm_view_groups
✗ perm_edit_users (depending on policy)
```

> [!EXAMPLE]
> **Real-World Scenario:** A user assigned to both "User" and "Developer" groups would have permissions to use droplets (from User group) AND create/edit droplets and manage registries (from Developer group). The permissions combine automatically.

## 🔒 Security Best Practices

### Password Management

- **Strong Policies**: Encourage complex passwords
- **Regular Updates**: Periodic password changes (manual process currently)
- **Secure Distribution**: Safe credential delivery
- **Account Monitoring**: Track unusual access patterns

> [!LIMITATION]
> **Current Constraints:** Password complexity enforcement, automatic expiration, and self-service changes are not yet implemented. These features are planned for future releases.

### Permission Management

- **Principle of Least Privilege**: Start with minimal access
- **Regular Audits**: Review user permissions periodically
- **Role-Based Access**: Use groups for consistent permissions
- **Documentation**: Record permission decisions and changes

### User Lifecycle Management

#### Onboarding New Users
1. **Assess Needs**: Determine required access level
2. **Create Account**: Minimal permissions initially
3. **Training**: Ensure user understands system
4. **Gradual Access**: Increase permissions as needed

#### Managing Existing Users
1. **Regular Reviews**: Quarterly permission audits
2. **Access Updates**: Modify permissions based on role changes
3. **Activity Monitoring**: Track usage patterns
4. **Feedback Collection**: User experience and needs assessment

#### Offboarding Users
1. **Immediate Disable**: Suspend access immediately
2. **Data Preservation**: Backup important user data
3. **Access Transfer**: Reassign critical resources
4. **Account Deletion**: Remove after data migration

## 📊 User Monitoring

### Tracking User Activity

Currently available monitoring:
- **Login Records**: Track authentication events
- **Instance Usage**: Monitor droplet instance creation
- **Permission Usage**: Review administrative actions
- **System Logs**: Check admin panel logs for user actions

### Audit Trail Best Practices

- **Regular Log Reviews**: Weekly examination of user activities
- **Anomaly Detection**: Watch for unusual usage patterns
- **Documentation**: Record significant user management decisions
- **Compliance**: Maintain records for security audits

## 🛠️ Troubleshooting User Issues

### Common User Problems

#### Login Issues
**Symptoms**: User cannot authenticate
**Solutions**:
- Verify username spelling
- Reset password
- Check group assignments
- Review session cookies

#### Permission Denied Errors
**Symptoms**: User cannot access features
**Solutions**:
- Review group permissions
- Check permission inheritance
- Verify group assignments
- Update user groups if needed

#### Missing Features
**Symptoms**: Expected functionality not visible
**Solutions**:
- Confirm user group permissions
- Check admin panel access
- Verify current user session
- Review system logs for errors

### Administrative Issues

#### Cannot Create Users
- Verify admin permissions
- Check database connectivity
- Review system logs
- Ensure unique usernames

#### Group Assignment Problems
- Confirm group exists
- Check group permissions
- Verify user ID validity
- Review database integrity

## 📋 User Management Checklist

### Daily Tasks
- [ ] Review new user requests
- [ ] Monitor login failures
- [ ] Check system notifications
- [ ] Respond to user support requests

### Weekly Tasks
- [ ] Audit user permissions
- [ ] Review user activity logs
- [ ] Update user documentation
- [ ] Clean up inactive accounts

### Monthly Tasks
- [ ] Comprehensive permission audit
- [ ] User access review
- [ ] Security policy updates
- [ ] Training needs assessment

## 🆘 Emergency Procedures

### Security Incidents

#### Compromised Account
1. **Immediate Actions**: Disable affected user
2. **Investigation**: Review access logs
3. **Remediation**: Reset passwords, review permissions
4. **Documentation**: Record incident details

#### Mass Account Issues
1. **Assessment**: Determine scope of problem
2. **Communication**: Notify affected users
3. **Resolution**: Apply systematic fixes
4. **Prevention**: Update policies to prevent recurrence

### System Recovery

#### Database Corruption
1. **Stop Services**: Halt user creation/modification
2. **Restore Backup**: Use latest clean database backup
3. **Verify Integrity**: Check user accounts and permissions
4. **Resume Operations**: Restart normal operations

---

**Next Steps**: After setting up users, configure [Droplet Management](Droplet-Management) to provide applications for your users.