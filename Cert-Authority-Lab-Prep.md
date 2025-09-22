# Joyce 310 CA diagram

<img width="1420" height="1049" alt="image" src="https://github.com/user-attachments/assets/d9e72c01-3128-49a9-b0ae-bfddc206c764" />

***

# Rocky Linux Certificate Authority VM Configuration

## Overview
This guide walks through configuring a Rocky Linux VM to serve as a Certificate Authority (CA) for Joyce310.com. This VM will be separate from your web server and will be used to generate and sign certificates.

## Prerequisites
- Fresh Rocky Linux VM installation
- Root or sudo access
- Network connectivity

## Configuration Steps

### 1. Check and Record IP Address

First, identify and record your VM's IP address for future reference:

```bash
# Check IP address
ip addr show

# Or use the older command
ifconfig
```


### 2. Change Hostname to ca-Daniel

Update the system hostname to follow the naming convention:

```bash
# Set the hostname
sudo hostnamectl set-hostname ca-daniel

# Verify the change
hostnamectl status

# Update /etc/hosts file to include the new hostname
sudo nano /etc/hosts
```

Add this line to `/etc/hosts` 
```
10.0.17.10    ca-daniel ca-daniel.localdomain
```

### 3. Verify SSH Service Status

Ensure SSH daemon is running and will start automatically:

```bash
# Check if SSH is running
sudo systemctl status sshd

# If not running, start it
sudo systemctl start sshd

# Enable SSH to start on boot
sudo systemctl enable sshd

# Verify it's enabled
sudo systemctl is-enabled sshd
```

Expected output should show `active (running)` and `enabled`.

### 4. Configure Firewall for SSH Access

Update the firewall to permanently allow SSH (port 22) connections:

```bash
# Check current firewall status
sudo firewall-cmd --state

# Check current rules
sudo firewall-cmd --list-all

# Add SSH service permanently
sudo firewall-cmd --permanent --add-service=ssh

# Or explicitly add port 22 if needed
sudo firewall-cmd --permanent --add-port=22/tcp

# Reload firewall to apply changes
sudo firewall-cmd --reload

# Verify SSH is allowed
sudo firewall-cmd --list-services
sudo firewall-cmd --list-ports
```
<img width="706" height="139" alt="image" src="https://github.com/user-attachments/assets/f088e6cf-fdfa-421e-8fd0-171d84b290f0" />

### 5. System Updates and Security

Perform basic system maintenance:

```bash
# Update all packages
sudo dnf update -y

# Install essential tools for CA operations
sudo dnf install -y openssl nano wget curl

# Check system information
cat /etc/rocky-release
uname -a
```

### 6. Test SSH/SCP Connectivity

Test SSH access from another machine to ensure everything is working:

```bash
# From another machine, test SSH connection
ssh username@[10.0.17.10]

# Test SCP file transfer (from another machine)
# Create a test file first
echo "SCP test successful" > test.txt
scp test.txt username@[10.0.17.10]:~/
```

### 7. Additional Security Considerations

For a production CA, consider these additional security measures:

```bash
# Create a dedicated CA user (optional but recommended)
sudo useradd -m -s /bin/bash ca-admin
sudo passwd ca-admin

# Set up proper directory structure for CA operations
sudo mkdir -p /etc/pki/ca/{private,certs,newcerts,crl}
sudo chmod 700 /etc/pki/ca/private
```

## Verification Checklist

- [ ] VM hostname is set to `ca-daniel`
- [ ] IP address is recorded: `___________________`
- [ ] SSH service is running and enabled
- [ ] Firewall allows SSH (port 22)
- [ ] System is updated
- [ ] SSH/SCP connectivity tested successfully
- [ ] OpenSSL is installed and ready for CA operations

<img width="952" height="645" alt="image" src="https://github.com/user-attachments/assets/d191c5e2-d8c6-4012-b91c-342a1ace2aec" />


## Troubleshooting

### Common Issues:

**SSH Connection Refused:**
```bash
# Check if SSH is actually running
sudo systemctl status sshd

# Check firewall rules
sudo firewall-cmd --list-all
```

**Hostname Not Updating:**
```bash
# Reboot the system
sudo reboot

# Or restart systemd-hostnamed
sudo systemctl restart systemd-hostnamed
```

**SCP Permission Denied:**
```bash
# Check SSH key permissions
chmod 600 ~/.ssh/id_rsa

# Verify user has proper permissions
ls -la /home/username/
```

## Important Notes

- Keep this CA VM separate from your web server for security
- The IP address will be needed for transferring certificates
- SSH access is crucial for securely transferring CA certificates and CSRs
- This VM will serve as the root of trust for your PKI infrastructure

---

**Configuration completed by:** Daniel Rosenfield  
**Date:** [Current Date]  
**VM Purpose:** Certificate Authority for Joyce310.com PKI Infrastructure