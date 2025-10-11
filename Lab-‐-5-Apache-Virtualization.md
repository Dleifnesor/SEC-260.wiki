# Apache Virtual Hosts Configuration

## I. Initial Virtual Host Setup

### 1. Install and Start Apache
```bash
sudo dnf install httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

### 2. Create Virtual Hosts Directory Structure
```bash
sudo mkdir -p /var/www/vhosts
sudo mkdir -p /var/www/vhosts/rosenfield.com/html
```

### 3. Create Index File
```bash
sudo nano /var/www/vhosts/rosenfield.com/html/index.html
```
```html
Hello from rosenfield.com
```

### 4. Configure Virtual Host
```bash
sudo nano /etc/httpd/conf.d/rosenfield.com.conf
```
```apache
<VirtualHost *:80>
    DocumentRoot "/var/www/vhosts/rosenfield.com/html"
    ServerName rosenfield.com
    ServerAlias www.rosenfield.com
    <Directory /var/www/vhosts/rosenfield.com/html>
        AllowOverride All
        Options Indexes FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
```

### 5. Restart Apache
```bash
sudo systemctl restart httpd
```

### 6. Get Server IP Address
```bash
ip addr show
```
Look for the `inet` line under your network interface (e.g., `ensi8`). Note this IP address for client configuration.

Example output:
```
inet 10.0.17.153/24 brd 10.0.17.255 scope global dynamic noprefixroute ensi8
```
Your server IP: **10.0.17.153**

## II. Second Virtual Host

### 1. Create Directory and Index
```bash
sudo mkdir -p /var/www/vhosts/daniel.com/html
sudo nano /var/www/vhosts/daniel.com/html/index.html
```
```html
Hello from daniel.com
```

### 2. Configure Virtual Host
```bash
sudo nano /etc/httpd/conf.d/daniel.com.conf
```
```apache
<VirtualHost *:80>
    DocumentRoot "/var/www/vhosts/daniel.com/html"
    ServerName daniel.com
    ServerAlias www.daniel.com
    <Directory /var/www/vhosts/daniel.com/html>
        AllowOverride All
        Options Indexes FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
```

### 3. Restart Apache
```bash
sudo systemctl restart httpd
```

## III. Client Configuration

### 1. Edit Hosts File

**Linux (Kali):**
```bash
sudo nano /etc/hosts
```

**Windows:**
```
C:\Windows\System32\drivers\etc\hosts
```

Add entries (replace with your server IP):
```
10.0.17.153    daniel.com
10.0.17.153    rosenfield.com
```

### 2. Test with Telnet
```bash
telnet 10.0.17.153 80
GET / HTTP/1.1
Host: rosenfield.com
[press enter twice]
```

Repeat for `daniel.com`

### 3. Test with Web Browser
Navigate to:
- `http://daniel.com`
- `http://rosenfield.com`

## Submission Requirements

1. Screenshots of webpages loaded OR successful telnet sessions

<img width="409" height="616" alt="image" src="https://github.com/user-attachments/assets/53017e36-b7ea-4968-8100-1b912f9ed14f" />

2. Screenshots of `cat` output from both vhost config files:
   ```bash
   cat /etc/httpd/conf.d/daniel.com.conf
   cat /etc/httpd/conf.d/rosenfield.com.conf
   ```

<img width="671" height="445" alt="image" src="https://github.com/user-attachments/assets/1c5dfe84-62ef-418d-a92c-84581c9e297a" />
