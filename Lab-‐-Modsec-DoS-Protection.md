# Mod_Evasive Lab - Rocky Linux Apache Web Server

## Overview

This lab demonstrates the installation and configuration of mod_evasive on an Apache web server running Rocky Linux. The mod_evasive module provides protection against DoS, DDoS, and brute force attacks by monitoring and blocking suspicious IP addresses.

**Server IP:** 10.0.17.153

**Important Note for Rocky Linux 9:** mod_evasive is not available in the standard Rocky Linux 9 EPEL repositories. This guide provides multiple installation options including compiling from source, using older RPM packages, or alternative tools like fail2ban or mod_qos.

## Quick Start (After Successful Compilation)

If you've already successfully compiled mod_evasive20.so, here's what to do:

1. **Verify the module exists:**
```bash
ls -la /usr/lib64/httpd/modules/mod_evasive20.so
```

2. **Check if LoadModule was auto-added:**
```bash
grep -r "evasive20" /etc/httpd/conf*
```

3. **Add configuration to httpd.conf:**
```bash
sudo vi /etc/httpd/conf/httpd.conf
```

Add after the LoadModule line:
```apache
<IfModule mod_evasive20.c>
    DOSHashTableSize 3097
    DOSPageCount 2
    DOSPageInterval 1
    DOSSiteCount 50
    DOSSiteInterval 1
    DOSBlockingPeriod 10
    DOSLogDir "/tmp"
</IfModule>
```

4. **Restart Apache and verify:**
```bash
sudo systemctl restart httpd
sudo httpd -M | grep evasive
```

5. **Continue to Step 3 for testing**

### How mod_evasive Works

The module creates an internal dynamic table of IP addresses and URIs, denying any single IP address from:

- Requesting the same page more than a few times per second
- Making more than 50 concurrent requests on the same child per second
- Making any requests while temporarily blocklisted

When these conditions are met, a 403 response is sent and the IP address is logged.

## Pre-Lab Setup

### Remove Apache Testing Page

1. Edit the welcome configuration file:
```bash
sudo vi /etc/httpd/conf.d/welcome.conf
```

2. Comment out all lines between `<LocationMatch...` and `</Directory>` by adding `#` at the start of each line

3. Ensure you have at least an `index.html` file in `/var/www/html`:
```bash
ls -la /var/www/html/index.html
```

4. Restart Apache:
```bash
sudo systemctl restart httpd
```

5. Verify web server access:
```bash
curl http://10.0.17.153
```

## Step 1 - Installing mod_evasive

### Install EPEL Repository and mod_evasive

**Note:** mod_evasive is not available in Rocky Linux 9 EPEL repositories. We have several alternatives:

#### Option 1: Compile from Source (Recommended)

1. Install required dependencies:
```bash
sudo dnf install epel-release -y
sudo dnf install httpd-devel gcc make wget unzip git -y
```

2. Download and compile mod_evasive:
```bash
cd /tmp
wget https://github.com/jzdziarski/mod_evasive/archive/master.zip
unzip master.zip
cd mod_evasive-master
```

3. **Fix compatibility issues with Apache 2.4+:**

The original mod_evasive code needs to be patched for Apache 2.4+. Edit the file:
```bash
vi mod_evasive20.c
```

Replace all instances of `->remote_ip` with `->client_ip` and `->remote_host` with `->client_addr`:

```bash
sed -i 's/->remote_ip/->client_ip/g' mod_evasive20.c
sed -i 's/r->connection->remote_host/r->connection->client_addr->hostname/g' mod_evasive20.c
```

Or use this automated patch:
```bash
cat > apache24.patch << 'EOF'
--- mod_evasive20.c.orig
+++ mod_evasive20.c
@@ -165,7 +165,7 @@
         }
 
         /* BEGIN DEBUG */
-        ntt_insert(hit_list, r->connection->remote_ip, time(NULL));
+        ntt_insert(hit_list, r->connection->client_ip, time(NULL));
         /* END DEBUG */
 
         return OK;
@@ -173,7 +173,7 @@
 
     /* BEGIN DEBUG */
     if (snprintf(filename, sizeof (filename), "%s/dos-%s", log_dir != NULL ? log_dir : DEFAULT_LOG_DIR,
-                 r->connection->remote_ip) < 0) {
+                 r->connection->client_ip) < 0) {
         return OK;
     }
     /* END DEBUG */
EOF

patch -p0 < apache24.patch
```

4. Compile and install:
```bash
sudo apxs -cia mod_evasive20.c
```

You should see output similar to:
```
Libraries have been installed in:
   /usr/lib64/httpd/modules

chmod 755 /usr/lib64/httpd/modules/mod_evasive20.so
[activating module `evasive20' in /etc/httpd/conf/httpd.conf]
```

5. Verify the module was installed:
```bash
ls -la /usr/lib64/httpd/modules/mod_evasive20.so
```

Expected output:
```
-rwxr-xr-x 1 root root [size] [date] /usr/lib64/httpd/modules/mod_evasive20.so
```

6. Check if LoadModule was automatically added:
```bash
grep -r "evasive20" /etc/httpd/conf*
```

If you see the LoadModule line in `/etc/httpd/conf/httpd.conf`, the module is already loaded.

7. Create configuration file:

**Important:** The `apxs -cia` command automatically adds the LoadModule directive to `/etc/httpd/conf/httpd.conf`. You can either:

**Option A: Use the auto-configured setup** (easier)
Just add the configuration directives to httpd.conf:
```bash
sudo vi /etc/httpd/conf/httpd.conf
```

Find the line `LoadModule evasive20_module modules/mod_evasive20.so` and add the configuration below it:
```apache
<IfModule mod_evasive20.c>
    DOSHashTableSize 3097
    DOSPageCount 2
    DOSPageInterval 1
    DOSSiteCount 50
    DOSSiteInterval 1
    DOSBlockingPeriod 10
    DOSLogDir "/tmp"
    DOSEmailNotify root@localhost
    DOSWhitelist 127.0.0.1
</IfModule>
```

**Option B: Use a separate config file** (cleaner)
Create `/etc/httpd/conf.d/mod_evasive.conf`:
```bash
sudo vi /etc/httpd/conf.d/mod_evasive.conf
```

Add the following content:
```apache
<IfModule mod_evasive20.c>
    DOSHashTableSize 3097
    DOSPageCount 2
    DOSPageInterval 1
    DOSSiteCount 50
    DOSSiteInterval 1
    DOSBlockingPeriod 10
    DOSLogDir "/tmp"
    DOSEmailNotify root@localhost
    DOSWhitelist 127.0.0.1
</IfModule>
```

**Note:** If you use Option B, you may want to remove the LoadModule line from httpd.conf and add it to the config file above the `<IfModule>` block.

8. Restart Apache:
```bash
sudo systemctl restart httpd
```

9. Check for errors:
```bash
sudo systemctl status httpd
```

#### Option 2: Use CentOS 7 RPM Package

```bash
sudo dnf install epel-release -y
wget http://download-ib01.fedoraproject.org/pub/epel/7/x86_64/Packages/m/mod_evasive-1.10.1-22.el7.x86_64.rpm
sudo rpm -ivh mod_evasive-1.10.1-22.el7.x86_64.rpm --nodeps
```

#### Option 3: Use Alternative - mod_qos or fail2ban

If mod_evasive proves difficult, you can use:
- **mod_qos** - Quality of Service module with DoS protection
- **fail2ban** - Ban IPs based on Apache log patterns

### Verify Installation

Check the module file exists:

**If compiled from source (mod_evasive20.so):**
```bash
ls -la /usr/lib64/httpd/modules/mod_evasive20.so
```

**If installed from RPM (mod_evasive24.so):**
```bash
ls -la /usr/lib64/httpd/modules/mod_evasive24.so
```

Or for 32-bit systems:
```bash
ls -la /usr/lib/httpd/modules/mod_evasive*.so
```

## Step 2 - Verifying the Installation

### Check Configuration File

Verify the configuration file was installed:

```bash
ls -al /etc/httpd/conf.d/mod_evasive.conf
```

Expected output:
```
-rw-r--r-- 1 root root 3473 Jul 21 01:41 /etc/httpd/conf.d/mod_evasive.conf
```

### Verify LoadModule Directive

Check that the module is configured to load:

```bash
cat /etc/httpd/conf.d/mod_evasive.conf | head -n 5
```

The first line should be (varies based on installation method):

**If compiled from source:**
```apache
LoadModule evasive20_module modules/mod_evasive20.so
```

**If installed from RPM:**
```apache
LoadModule evasive20_module modules/mod_evasive24.so
```

If not present, add it manually at the top of `/etc/httpd/conf.d/mod_evasive.conf`:

```bash
sudo vi /etc/httpd/conf.d/mod_evasive.conf
```

### Confirm Module is Loaded

```bash
sudo httpd -M | grep evasive
```

Expected output:
```
evasive20_module (shared)
```

## Step 3 - Testing mod_evasive

### Restart Apache

```bash
sudo systemctl restart httpd
```

### Install Perl

```bash
sudo dnf install -y perl
```

### Locate Test Script

**If you compiled from source:**
```bash
ls /tmp/mod_evasive-master/test.pl
```

**If you installed from RPM:**
```bash
ls /usr/share/doc/mod_evasive-1.10.1/test.pl
```

### Review Test Script

```bash
more /tmp/mod_evasive-master/test.pl
```

Or if installed from RPM:
```bash
more /usr/share/doc/mod_evasive-1.10.1/test.pl
```

### Execute Test Script

```bash
perl /tmp/mod_evasive-master/test.pl
```

Or if installed from RPM:
```bash
perl /usr/share/doc/mod_evasive-1.10.1/test.pl
```

**Alternative Test Method (if test.pl is not available):**

Create your own simple test script:
```bash
cat > /tmp/test_evasive.sh << 'EOF'
#!/bin/bash
for i in {1..100}; do
    curl -I http://10.0.17.153 2>&1 | grep "HTTP"
    sleep 0.01
done
EOF

chmod +x /tmp/test_evasive.sh
/tmp/test_evasive.sh
```

Expected output:
```
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
...
```

### Troubleshooting 400 Bad Requests

If you receive 400 Bad Requests, the Apache server may be expecting a host header. Modify the test script by changing `\n\n` to `\r\n\r\n` and adding a Host header:

```perl
# Change this line in test.pl
"...HTTP/1.1\r\nHost:10.0.17.153\r\n\r\n"
```

### Check Logs

For Rocky Linux, check the journal logs:

```bash
sudo journalctl -u httpd -f
```

Or check messages:

```bash
sudo tail /var/log/messages
```

Expected log entry:
```
Jul 29 00:11:18 servername mod_evasive[18290]: Blacklisting address 127.0.0.1: possible DoS attack.
```

**Submission Requirement:** Screenshot of the log file showing that the IP was denied.

## Step 4 - Customizing mod_evasive

### Important: Create Configuration File First

**If you compiled from source**, the configuration file doesn't exist yet. You need to create it first:

```bash
sudo cat > /etc/httpd/conf.d/mod_evasive.conf << 'EOF'
LoadModule evasive20_module modules/mod_evasive20.so

<IfModule mod_evasive20.c>
    DOSHashTableSize 3097
    DOSPageCount 2
    DOSPageInterval 1
    DOSSiteCount 50
    DOSSiteInterval 1
    DOSBlockingPeriod 10
    DOSLogDir "/tmp"
    DOSWhitelist 127.0.0.1
</IfModule>
EOF
```

Verify it was created:
```bash
cat /etc/httpd/conf.d/mod_evasive.conf
```

Test and restart:
```bash
sudo apachectl configtest
sudo systemctl restart httpd
sudo httpd -M | grep evasive
```

### Configuration File Location

Now you can edit the file for the lab tasks:

```bash
sudo vi /etc/httpd/conf.d/mod_evasive.conf
```

### Task 1: DOSPageCount Configuration

**Objective:** Configure page count threshold and interval

**Default Settings:**
- DOSPageCount: 2 (number of times a page can be loaded)
- DOSPageInterval: 1 (time period in seconds)

**Required Changes:**

1. Edit the configuration file:
```bash
sudo vi /etc/httpd/conf.d/mod_evasive.conf
```

2. Locate and modify:
```apache
DOSPageCount 2
DOSPageInterval 20
```

This means reloading the same page more than twice in 20 seconds will blacklist the IP.

3. Restart Apache:
```bash
sudo systemctl restart httpd
```

4. Test from your workstation:
   - Open Chrome and navigate to `http://10.0.17.153`
   - Press F12 to open Developer Tools
   - Refresh the page multiple times quickly
   - You should receive a 403 Forbidden after 2 reloads

5. The IP will be blocklisted for 10 seconds (DOSBlockingPeriod default)

**Submission Requirement:** Screenshot of the 403 message from Chrome Developer Mode (F12)

### Task 2: DOSSiteCount and DOSBlockingPeriod

**Objective:** Configure site-wide request threshold and extend blocking period

**Configuration Parameters:**

- **DOSSiteCount:** Total number of requests for any object by the same client on the same listener per DOSSiteInterval (default: 50)
- **DOSBlockingPeriod:** Period in seconds that a client will be blocked (default: 10)

**Example Configuration:**

```apache
<IfModule mod_evasive24.c>
    DOSHashTableSize 3097
    DOSPageCount 2
    DOSPageInterval 20
    DOSSiteCount 25
    DOSSiteInterval 1
    DOSBlockingPeriod 60
    DOSLogDir "/var/log/mod_evasive"
    DOSEmailNotify admin@example.com
    DOSWhitelist 127.0.0.1
</IfModule>
```

**Recommended Changes:**

1. Set `DOSSiteCount` to a lower value (e.g., 25) to trigger blocks more easily
2. Set `DOSBlockingPeriod` to 60 or higher to extend the block duration
3. Optionally create a log directory:
```bash
sudo mkdir -p /var/log/mod_evasive
sudo chown apache:apache /var/log/mod_evasive
```

4. Restart Apache:
```bash
sudo systemctl restart httpd
```

**Testing:**

Use a simple curl loop to trigger the site count limit:

```bash
for i in {1..30}; do curl -I http://10.0.17.153; done
```

Or use the test.pl script again.

**Submission Requirements:**

1. An explanation of the changes that you made
2. A screenshot of your mod_evasive.conf file
3. Evidence (messages log or Chrome Developer) showing that your IP was blocked

## Important Configuration Parameters Reference

| Parameter | Default | Description |
|-----------|---------|-------------|
| DOSHashTableSize | 3097 | Size of hash table for tracking IPs |
| DOSPageCount | 2 | Requests for same page per interval |
| DOSPageInterval | 1 | Interval for page count (seconds) |
| DOSSiteCount | 50 | Total requests per site interval |
| DOSSiteInterval | 1 | Interval for site count (seconds) |
| DOSBlockingPeriod | 10 | Duration of IP block (seconds) |
| DOSLogDir | /tmp | Directory for lock files |
| DOSEmailNotify | none | Email for attack notifications |
| DOSWhitelist | none | IPs exempt from blocking |

## Troubleshooting

### Compilation Error: 'conn_rec' has no member named 'remote_ip'

This error occurs because Apache 2.4+ changed the structure member names. Apply the patch described in Step 1, Option 1:

```bash
cd /tmp/mod_evasive-master
sed -i 's/->remote_ip/->client_ip/g' mod_evasive20.c
sed -i 's/r->connection->remote_host/r->connection->client_addr->hostname/g' mod_evasive20.c
```

Then recompile:
```bash
sudo apxs -cia mod_evasive20.c
```

### Compilation Warnings Are Normal

You may see warnings like:
```
mod_evasive20.c:118:1: warning: no return statement in function returning non-void
mod_evasive20.c:212:30: warning: format '%ld' expects argument of type 'long int'
```

These warnings are normal and do not prevent the module from working. As long as you see:
```
Libraries have been installed in:
   /usr/lib64/httpd/modules
```

The compilation was successful!

### Alternative: Use Pre-Patched Fork

If the manual patching doesn't work, try this pre-patched fork:
```bash
cd /tmp
git clone https://github.com/shivaas/mod_evasive.git
cd mod_evasive
sudo apxs -cia mod_evasive20.c
```

### Compilation Issues

If `apxs` is not found:
```bash
sudo dnf install httpd-devel -y
```

If compilation fails, ensure Apache development headers are installed:
```bash
sudo dnf groupinstall "Development Tools" -y
```

### Module Not Loading

```bash
sudo systemctl status httpd
sudo journalctl -xe
```

### Clear Blocked IPs

Remove lock files:

```bash
sudo rm -f /tmp/dos-*
```

### Check Current Blocks

```bash
ls -la /tmp/dos-*
```

### Whitelist Your Testing IP

Add to configuration:

```apache
DOSWhitelist 10.0.17.0/24
```

## Notes

- On Rocky Linux, use `journalctl` instead of `/var/log/messages` for system logs
- The default log directory `/tmp` can be changed using `DOSLogDir`
- Consider whitelisting trusted IPs to prevent false positives
- For production use, configure email notifications using `DOSEmailNotify`
