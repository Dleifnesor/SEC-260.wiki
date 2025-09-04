# Installing a Simple Rocky OS Web Server

## Prerequisites
- Rocky Linux VM running in Proxmox
- Access to VM console or SSH

## Part 1: Initial System Setup

### 1. VM Setup
1. In Proxmox, select the Rocky VM (refer to Proxmox Guide on Canvas Homepage)
2. Power on VM, then login using default Champuser credentials (Canvas Homepage)

### 2. System Configuration
After logging in, perform these steps to secure and personalize your system:

1. **Create** a new user with its own password, which you will not forget:
   ```bash
   sudo useradd -m YourFirstName && sudo passwd YourFirstName
   ```

2. **Add** your new user to the wheel group (Rocky's "admin" group):
   ```bash
   sudo usermod -aG wheel YourFirstName
   ```

3. **Change** your root account's default password & do not forget it:
   ```bash
   sudo passwd root
   ```

4. **Change** your system's hostname permanently:
   ```bash
   sudo hostnamectl set-hostname YourLastNameVM
   ```

5. **Moment of Truth** – Type `exit` to close the login session and log out

6. Log back in with your new user account, and you should see something similar to:
   ```
   [NewAccount@Hostname ~]$
   ```

## Part 2: Apache/HTTPD Installation

### 1. Network Verification
1. Via CLI, run `ip addr` to confirm you have a non-loopback IPv4 address (we'll use this IPv4 later)
2. Test connectivity: `ping -c1 google.com` to validate 0% packet loss for good measure #ZeroTrust

### 2. Install Apache
If network connectivity was successful, install Apache/httpd:
```bash
sudo dnf install -y httpd
```
*Note: This may take a moment*

### 3. Configure Apache Service
Enable the HTTP Daemon to start on boot, start the Apache service, and check its status (all in one command):
```bash
sudo systemctl enable httpd && sudo systemctl start httpd && sudo systemctl status httpd | grep -i "active"
```
Look for:
- The created symlink 
- The "active (running)" status – it's now ALIVE! 🎉

### 4. Configure Firewall
1. Allow HTTP through the firewall:
   ```bash
   sudo firewall-cmd --permanent --add-port=80/tcp
   ```

2. Reload firewall configuration:
   ```bash
   sudo firewall-cmd --reload
   ```

3. Verify that firewall port is open:
   ```bash
   sudo firewall-cmd --query-port=80/tcp
   ```
   *Should report "yes"*

### Troubleshooting
If you encounter issues, check Apache error logs for clues:
```bash
sudo journalctl -u httpd
```

## Part 3: Testing Your Server

### 1. Command Line Testing
On the web server, let's curl it:
```bash
curl -s http://Your_IP_Here | grep -i "powered by rocky linux"
```

### 2. Install Additional Packages
Prepare Rocky to use applications like a web browser by installing needed packages:

```bash
# Install core plugins
sudo dnf install -y dnf-plugins-core

# Install EPEL repository
sudo dnf install -y epel-release

# Enable CRB repository
sudo dnf config-manager --set-enabled crb

# Update system (this will take a bit, so launch and enjoy snack time)
sudo dnf update -y

# Install Lynx text-based web browser
sudo dnf install -y lynx
```

### 3. Browser Testing
1. Launch your Lynx web browser using your IPv4 address discovered earlier:
   ```bash
   lynx http://Your_IP_Here
   ```

2. Parse through the text, particularly the first two sentences

3. You should see an Apache default test page via Lynx

## Submission Requirements
- **Submit screen capture of curl's command output**
- **Submit screen capture of Apache's Test Page**

## Common Issues and Solutions

### Service Failed to Start
If `systemctl start httpd` fails:

1. Check configuration syntax:
   ```bash
   sudo httpd -t
   ```

2. Reset SELinux contexts:
   ```bash
   sudo restorecon -Rv /etc/httpd/
   sudo restorecon -Rv /var/www/
   ```

3. Check if port 80 is already in use:
   ```bash
   sudo ss -tulpn | grep :80
   ```

4. Reset systemd:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl reset-failed httpd
   ```

### Permission Issues
If you encounter permission problems:
```bash
sudo chown -R apache:apache /var/www/
sudo chmod -R 755 /var/www/html/
```

## Next Steps
Once your web server is running, you can:
- Add custom HTML files to `/var/www/html/`
- Configure virtual hosts in `/etc/httpd/conf.d/`
- Enable HTTPS with SSL certificates
- Install additional modules as needed

## Resources
- [[Apache HTTP Server Documentation](https://httpd.apache.org/docs/)](https://httpd.apache.org/docs/)
- [[Rocky Linux Documentation](https://docs.rockylinux.org/)](https://docs.rockylinux.org/)
- [[RHEL System Administrator's Guide](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/system_administrators_guide/)](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/system_administrators_guide/)