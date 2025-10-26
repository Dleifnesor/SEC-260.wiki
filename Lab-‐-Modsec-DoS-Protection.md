# Apache mod_evasive Lab: DoS Protection

## Overview

The **mod_evasive** Apache module (formerly known as mod_dosevasive) provides protection against DoS (Denial of Service), DDoS (Distributed Denial of Service), and brute force attacks on Apache web servers. It works by monitoring requests and taking evasive action when attack patterns are detected.

## How mod_evasive Works

mod_evasive creates an internal dynamic table of IP addresses and URIs, then denies any single IP address from:

- **Requesting the same page more than a few times per second**
- **Making more than 50 concurrent requests on the same child per second**
- **Making any requests while temporarily blocklisted**

When these conditions are met:
- A **403 Forbidden** response is sent
- The IP address is logged to syslog
- Optional email notifications can be sent
- System commands can be executed to block the IP

---

## Prerequisites

- Apache web server from the ModSecurity Lab (or a fresh Apache installation)
- Rocky Linux or CentOS system
- Root or sudo access

### Pre-Lab Setup

1. **Remove the Apache "Testing 123" Page** (if not done already)
   
   Edit the welcome configuration:
   ```bash
   vi /etc/httpd/conf.d/welcome.conf
   ```
   
   Comment out all lines between `<LocationMatch...` and `</Directory>` by adding `#` at the start of each line.

2. **Verify index.html exists:**
   ```bash
   ls -l /var/www/html/index.html
   ```
   
   If it doesn't exist, create one:
   ```bash
   echo "Hello World" > /var/www/html/index.html
   ```

3. **Restart Apache and verify access:**
   ```bash
   systemctl restart httpd
   systemctl status httpd
   ```
   
   Test in a browser: `http://10.0.17.153`

---

## Important Note: Rocky Linux vs CentOS

> **Document Drift Alert:** Since you're using Rocky Linux instead of CentOS, mod_evasive is no longer available in the standard EPEL repository. You'll need to install it from an alternative source or use a similar DoS protection tool.
>
> **Alternative Options:**
> - Install mod_evasive from an alternative repository (instructions below)
> - Use **fail2ban** with Apache module
> - Use **mod_qos** for request rate limiting
> - Script your own solution
>
> **Focus on:** Understanding the techniques and concepts, not just the specific tool.

---

## Installation Steps

### Step 1: Install mod_evasive

**Important: Rocky Linux Installation Issues**

mod_evasive is not available in the standard EPEL repository for Rocky Linux 8/9. Follow the method that works for your system.

---

**Method 1: Try EPEL First (Quickest if available)**

```bash
sudo dnf install epel-release -y
sudo dnf install mod_evasive -y
```

If this fails with "No match for argument: mod_evasive", proceed to Method 2.

---

**Method 2: Direct RPM Installation (Recommended for Rocky Linux)**

Step 1 - Install wget:
```bash
sudo dnf install wget -y
```

Step 2 - Download and install mod_evasive RPM:
```bash
cd /tmp
wget http://download-ib01.fedoraproject.org/pub/epel/7/x86_64/Packages/m/mod_evasive-1.10.1-22.el7.x86_64.rpm
sudo rpm -ivh mod_evasive-1.10.1-22.el7.x86_64.rpm
```

If you get dependency errors, try:
```bash
sudo rpm -ivh --nodeps mod_evasive-1.10.1-22.el7.x86_64.rpm
```

**Note:** Using `--nodeps` skips dependency checks. Only use if necessary.

---

**Method 3: Using curl (Alternative to wget)**

```bash
cd /tmp
curl -O http://download-ib01.fedoraproject.org/pub/epel/7/x86_64/Packages/m/mod_evasive-1.10.1-22.el7.x86_64.rpm
sudo rpm -ivh mod_evasive-1.10.1-22.el7.x86_64.rpm
```

---

**Method 4: Compile from Source (Advanced)**

```bash
# Install development tools
sudo dnf groupinstall "Development Tools" -y
sudo dnf install httpd-devel wget unzip -y

# Download mod_evasive source
cd /tmp
wget https://github.com/jzdziarski/mod_evasive/archive/master.zip
unzip master.zip
cd mod_evasive-master

# Compile and install
# Note: The source file is mod_evasive20.c, not mod_evasive24.c
sudo apxs -cia mod_evasive20.c

# The module will be installed as mod_evasive24.so
# Verify installation
ls -l /usr/lib64/httpd/modules/mod_evasive24.so

# Create configuration file
cat > /etc/httpd/conf.d/mod_evasive.conf << 'EOF'
<IfModule mod_evasive24.c>
    LoadModule evasive20_module modules/mod_evasive24.so
    
    DOSHashTableSize    3097
    DOSPageCount        2
    DOSPageInterval     1
    DOSSiteCount        50
    DOSSiteInterval     1
    DOSBlockingPeriod   10
    DOSLogDir           "/tmp"
</IfModule>
EOF

# Restart Apache
systemctl restart httpd

# Verify module is loaded
httpd -M | grep evasive
```

---

**Verify Installation:**

After using any method above, verify mod_evasive is installed:

```bash
rpm -qa | grep mod_evasive
```

Expected output:
```
mod_evasive-1.10.1-22.el7.x86_64
```

Or check for the module file:
```bash
ls -l /etc/httpd/modules/mod_evasive24.so
# or
ls -l /usr/lib64/httpd/modules/mod_evasive24.so
```

---

### Troubleshooting: Configuration File Missing

If you see an error like:
```
ls: cannot access '/etc/httpd/conf.d/mod_evasive.conf': No such file or directory
```

This means mod_evasive wasn't properly installed. Try these steps:

1. **Check if the module file exists:**
   ```bash
   find /usr/lib64/httpd/modules -name "*evasive*"
   ```

2. **If the module doesn't exist, you need to install it using one of the methods above**

3. **If the module exists but config is missing, create the config file manually:**
   ```bash
   vi /etc/httpd/conf.d/mod_evasive.conf
   ```
   
   Add this basic configuration:
   ```apache
   <IfModule mod_evasive24.c>
       LoadModule evasive20_module modules/mod_evasive24.so
       
       DOSHashTableSize    3097
       DOSPageCount        2
       DOSPageInterval     1
       DOSSiteCount        50
       DOSSiteInterval     1
       DOSBlockingPeriod   10
       DOSLogDir           "/tmp"
   </IfModule>
   ```

4. **Restart Apache and verify:**
   ```bash
   httpd -t
   systemctl restart httpd
   httpd -M | grep evasive
   ```

---

### Alternative: Using fail2ban Instead

If mod_evasive installation continues to be problematic, **fail2ban** is an excellent alternative:

**Install fail2ban:**
```bash
dnf install epel-release -y
dnf install fail2ban fail2ban-firewalld -y
systemctl enable fail2ban
systemctl start fail2ban
```

**Configure Apache protection:**
```bash
vi /etc/fail2ban/jail.local
```

Add:
```ini
[apache-auth]
enabled = true
port    = http,https
logpath = /var/log/httpd/error_log

[apache-badbots]
enabled = true
port    = http,https
logpath = /var/log/httpd/access_log
bantime = 600
maxretry = 2

[apache-noscript]
enabled = true
port    = http,https
logpath = /var/log/httpd/error_log

[apache-overflows]
enabled = true
port    = http,https
logpath = /var/log/httpd/error_log
maxretry = 2

[apache-modsecurity]
enabled = true
port    = http,https
logpath = /var/log/httpd/error_log
maxretry = 2
```

**Restart fail2ban:**
```bash
systemctl restart fail2ban
```

**Test fail2ban:**
```bash
# Check status
fail2ban-client status

# Check banned IPs
fail2ban-client status apache-badbots
```

---

### Step 2: Verify the Installation

**Check Configuration File:**

```bash
ls -al /etc/httpd/conf.d/mod_evasive.conf
```

**Expected output:**
```
-rw-r--r-- 1 root root 3473 Jul 21 01:41 /etc/httpd/conf.d/mod_evasive.conf
```

**Verify LoadModule Directive:**

Open the configuration file:
```bash
cat /etc/httpd/conf.d/mod_evasive.conf
```

Look for the following line at the top:
```apache
LoadModule evasive20_module modules/mod_evasive24.so
```

If this line is missing, add it to the top of the file.

**Verify Module is Loaded:**

```bash
sudo httpd -M | grep evasive
```

**Expected output:**
```
evasive20_module (shared)
```

---

### Step 3: Test mod_evasive

**Restart Apache:**

```bash
systemctl restart httpd
```

**Install Perl (required for test script):**

```bash
sudo dnf install -y perl
```

**Locate the Test Script:**

The test script location varies by installation method:

```bash
# Try these locations:
ls -l /usr/share/doc/mod_evasive-1.10.1/test.pl
ls -l /usr/share/doc/mod_evasive*/test.pl
```

If not found, search for it:
```bash
find /usr/share/doc -name "test.pl" 2>/dev/null
```

Or find the mod_evasive documentation directory:
```bash
ls /usr/share/doc/ | grep evasive
```

**Review the Test Script:**

Once you locate the test.pl file, view it:
```bash
more /usr/share/doc/mod_evasive*/test.pl
```

Or if you found it in a different location, use that path.

The script makes 100 rapid requests to trigger mod_evasive's protection.

**Run the Test:**

```bash
# Use the path where you found test.pl
perl /usr/share/doc/mod_evasive*/test.pl
```

**Note:** If the script is not found, you can create a simple test script manually (see alternative testing methods at the end of this section).

**Expected output:**
```
HTTP/1.1 200 OK
HTTP/1.1 200 OK
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
HTTP/1.1 403 Forbidden
...
```

The `403 Forbidden` responses indicate mod_evasive is blocking the requests.

---

### Troubleshooting: 400 Bad Request Errors

If you receive `400 Bad Request` instead of `403 Forbidden`, the Apache server may be expecting a proper Host header.

**Fix Option 1: Update Line Endings**

Edit the test script (adjust path as needed):
```bash
vi /usr/share/doc/mod_evasive*/test.pl
```

Change `\n\n` to `\r\n\r\n` in the HTTP request section.

**Fix Option 2: Add Host Header**

Update the HTTP request in the script to include a Host header:
```perl
print SOCK "GET / HTTP/1.1\r\nHost:10.0.17.153\r\n\r\n";
```

Replace `10.0.17.153` with your actual server IP address.

---

### Alternative: Create Your Own Test Script

If the test.pl script is not available, create your own:

```bash
vi /tmp/test_mod_evasive.pl
```

Add this content:
```perl
#!/usr/bin/perl

use IO::Socket;
use strict;

my $target = "127.0.0.1";  # Change this to your server IP if testing remotely
my $port = 80;

print "Testing mod_evasive on $target:$port\n";

for (my $i = 0; $i < 100; $i++) {
    my $sock = new IO::Socket::INET(
        PeerAddr => $target,
        PeerPort => $port,
        Proto => 'tcp'
    );
    
    if (!$sock) {
        print "Could not connect to $target:$port\n";
        exit;
    }
    
    print $sock "GET / HTTP/1.1\r\nHost: $target\r\n\r\n";
    my $response = <$sock>;
    print "$response";
    close($sock);
}
```

Make it executable and run:
```bash
chmod +x /tmp/test_mod_evasive.pl
perl /tmp/test_mod_evasive.pl
```

---

### Check System Logs

**For CentOS/older systems:**
```bash
tail /var/log/messages
```

**For Rocky Linux (systemd-based):**
```bash
journalctl -u httpd -n 50
```

Or check the Apache error log:
```bash
tail -f /var/log/httpd/error_log
```

**Expected log entry:**
```
Jul 29 00:11:18 servername mod_evasive[18290]: Blacklisting address 127.0.0.1: possible DoS attack.
```

---

## Submission Requirement #1

**Screenshot of the log file showing that the IP was denied/blacklisted**

---

## Step 4: Customize mod_evasive Configuration

Now let's explore and customize mod_evasive's behavior through its configuration file.

### Understanding Configuration Parameters

**Key Settings in `/etc/httpd/conf.d/mod_evasive.conf`:**

| Parameter | Description | Default |
|-----------|-------------|---------|
| `DOSHashTableSize` | Size of hash table tracking IP addresses | 3097 |
| `DOSPageCount` | Max requests for same page during interval | 2 |
| `DOSPageInterval` | Time interval for page count (seconds) | 1 |
| `DOSSiteCount` | Max requests for any object during interval | 50 |
| `DOSSiteInterval` | Time interval for site count (seconds) | 1 |
| `DOSBlockingPeriod` | How long to block an IP (seconds) | 10 |
| `DOSEmailNotify` | Email address for notifications | - |
| `DOSSystemCommand` | Command to run when IP is blocked | - |
| `DOSLogDir` | Directory for temporary lock files | `/tmp` |

---

### Task 1: Modify DOSPageCount and DOSPageInterval

**Objective:** Change settings so reloading a page more than twice in 20 seconds will blacklist the IP.

**Steps:**

1. **Edit the configuration file:**
   ```bash
   vi /etc/httpd/conf.d/mod_evasive.conf
   ```

2. **Find and modify these lines:**
   ```apache
   DOSPageCount        2
   DOSPageInterval     20
   ```
   
   This means: Block IP if same page is requested more than 2 times within 20 seconds.

3. **Save the file** (`:wq` in vi)

4. **Restart Apache:**
   ```bash
   systemctl restart httpd
   ```

5. **Test from your workstation:**
   - Open your web server in a browser: `http://10.0.17.153`
   - Refresh the page quickly 3 times
   - You should receive a **403 Forbidden** after the 2nd reload

6. **Wait 10 seconds** (the default `DOSBlockingPeriod`)
   - Try accessing the page again
   - It should work - you're no longer blacklisted!

---

## Submission Requirement #2

**Screenshot of the 403 message from Google Chrome Developer Mode (F12)**

**How to capture this:**
1. Press **F12** in Chrome to open Developer Tools
2. Click on the **Network** tab
3. Refresh your page multiple times rapidly
4. Look for the request that shows **Status: 403**
5. Click on it to see details
6. Take a screenshot showing the 403 status and headers

---

### Task 2: Modify DOSSiteCount and DOSBlockingPeriod

**Objective:** Configure mod_evasive to block based on total site requests (not just individual pages) and increase the blocking duration.

**Example Configuration Changes:**

1. **Edit the configuration file:**
   ```bash
   vi /etc/httpd/conf.d/mod_evasive.conf
   ```

2. **Modify these parameters:**
   ```apache
   DOSSiteCount        10
   DOSSiteInterval     2
   DOSBlockingPeriod   60
   ```
   
   **What this does:**
   - `DOSSiteCount 10`: Block if more than 10 requests to ANY page on the site
   - `DOSSiteInterval 2`: Within a 2-second window
   - `DOSBlockingPeriod 60`: Block the IP for 60 seconds (instead of 10)

3. **Additional useful settings to enable:**
   ```apache
   DOSEmailNotify      admin@yourdomain.com
   DOSSystemCommand    "su - user -c '/sbin/iptables -I INPUT -s %s -j DROP'"
   DOSLogDir           "/var/log/mod_evasive"
   ```
   
   - Email notifications when IPs are blocked
   - Run iptables command to firewall-block the IP
   - Custom log directory for mod_evasive

4. **Create log directory if using custom location:**
   ```bash
   mkdir -p /var/log/mod_evasive
   chown apache:apache /var/log/mod_evasive
   ```

5. **Restart Apache:**
   ```bash
   systemctl restart httpd
   ```

6. **Test the new configuration:**
   - Open multiple browser tabs
   - Rapidly request different pages on your server
   - You should be blocked after hitting the `DOSSiteCount` threshold
   - Notice the blocking period is now 60 seconds

---

## Submission Requirement #3

Provide the following:

1. **Explanation of the changes you made**
   - What parameters did you modify?
   - What values did you set them to?
   - What behavior does this create?
   
   Example explanation:
   ```
   I modified the following parameters:
   - DOSSiteCount: Changed from 50 to 10
   - DOSSiteInterval: Changed from 1 to 2 seconds
   - DOSBlockingPeriod: Changed from 10 to 60 seconds
   
   This configuration blocks any IP that makes more than 10 requests 
   to any page on the site within 2 seconds, and blocks them for 
   60 seconds instead of the default 10 seconds. This creates a 
   more aggressive DoS protection suitable for a high-security environment.
   ```

2. **Screenshot of your mod_evasive.conf file**
   - Show the modified configuration parameters
   - Use: `cat /etc/httpd/conf.d/mod_evasive.conf`

3. **Evidence that your IP was blocked**
   - **Option A:** Screenshot from Chrome Developer Mode (F12) showing 403
   - **Option B:** Log entries showing the blacklist event
     ```bash
     tail -30 /var/log/httpd/error_log
     # or
     journalctl -u httpd -n 30
     ```

---

## Complete Configuration File Example

Here's a complete example of a customized `mod_evasive.conf`:

```apache
<IfModule mod_evasive24.c>
    # Load the module
    LoadModule evasive20_module modules/mod_evasive24.so
    
    # Hash table size - number of top-level nodes for IP tracking
    DOSHashTableSize    3097
    
    # Page-level protection
    DOSPageCount        2
    DOSPageInterval     20
    
    # Site-level protection
    DOSSiteCount        10
    DOSSiteInterval     2
    
    # Blocking duration
    DOSBlockingPeriod   60
    
    # Email notification (optional)
    DOSEmailNotify      admin@example.com
    
    # System command to run (optional - blocks at firewall level)
    #DOSSystemCommand    "su - user -c '/sbin/iptables -I INPUT -s %s -j DROP'"
    
    # Log directory
    DOSLogDir           "/tmp"
    
    # Whitelist trusted IPs (optional)
    #DOSWhitelist        127.0.0.1
    #DOSWhitelist        192.168.1.*
</IfModule>
```

---

## Testing Tips

### Manual Testing Methods

**Method 1: Browser Rapid Refresh**
- Open your site in a browser
- Rapidly press F5 or Ctrl+R to refresh
- Monitor Developer Tools (F12) Network tab

**Method 2: Command Line with curl**
```bash
for i in {1..20}; do curl -I http://10.0.17.153; done
```

**Method 3: Apache Bench (ab)**
```bash
ab -n 100 -c 10 http://10.0.17.153/
```

---

## Troubleshooting

### Module Not Loading

**Check Apache syntax:**
```bash
httpd -t
```

**Check Apache error log:**
```bash
tail -f /var/log/httpd/error_log
```

**Verify module file exists:**
```bash
ls -l /etc/httpd/modules/mod_evasive24.so
```

### Not Getting Blocked

**Possible causes:**
1. Configuration thresholds too high
2. Cache preventing rapid requests
3. Accessing from whitelisted IP
4. Module not actually loading

**Debug steps:**
```bash
# Verify module is loaded
httpd -M | grep evasive

# Check configuration syntax
httpd -t

# Review current settings
grep -v "^#" /etc/httpd/conf.d/mod_evasive.conf | grep -v "^$"
```

### 400 Bad Request Instead of 403

- Update test.pl script to use HTTP/1.1 with Host header
- Or test manually through browser instead

---

## Advanced Configuration Options

### Email Notifications

Enable email alerts when IPs are blocked:

```apache
DOSEmailNotify      security@yourdomain.com
```

**Requirements:**
- Mail system must be configured on server
- Consider using external SMTP relay for production

### Firewall Integration

Automatically add blocked IPs to iptables:

```apache
DOSSystemCommand    "su - user -c '/sbin/iptables -I INPUT -s %s -j DROP'"
```

**Note:** The `%s` is replaced with the blocked IP address.

### Whitelist Trusted IPs

Prevent blocking of trusted sources:

```apache
DOSWhitelist        127.0.0.1
DOSWhitelist        192.168.1.*
DOSWhitelist        10.0.17.0/24
```

Useful for:
- Monitoring systems
- Load balancers
- Internal networks
- Administrative IPs

---

## Security Considerations

### Legitimate Traffic Concerns

**Be careful with thresholds:**
- Too aggressive: Block legitimate users (false positives)
- Too lenient: Allow DoS attacks through
- Test thoroughly before production deployment

### Common Legitimate High-Request Scenarios

- RSS feed readers
- Search engine crawlers (consider whitelisting)
- Monitoring systems
- API consumers
- Single-page applications with many assets

### Best Practices

1. **Start conservative** and tune based on traffic patterns
2. **Monitor logs** for false positives
3. **Whitelist** known good sources
4. **Combine with other protections:**
   - ModSecurity (application firewall)
   - fail2ban (system-level protection)
   - Rate limiting at load balancer/CDN
   - CloudFlare or similar DDoS protection

---

## Comparison: mod_evasive vs Alternatives

| Feature | mod_evasive | fail2ban | mod_qos | CloudFlare |
|---------|-------------|----------|---------|------------|
| **Type** | Apache module | System-level | Apache module | CDN/Cloud |
| **Scope** | HTTP only | Multi-service | HTTP only | Full site |
| **Granularity** | Per-page/site | Log-based | Request quality | Global |
| **Speed** | Very fast | Moderate | Very fast | Fastest |
| **Cost** | Free | Free | Free | Free tier available |
| **Complexity** | Low | Medium | Medium | Low |

---

## Lab Deliverables Checklist

Make sure you have all required submissions:

- [ ] **Screenshot #1:** Log file showing IP blacklisted (Step 3)
- [ ] **Screenshot #2:** Chrome Developer Mode showing 403 (Task 1)
- [ ] **Screenshot #3:** Your modified mod_evasive.conf file (Task 2)
- [ ] **Screenshot #4:** Evidence of IP blocking with new settings (Task 2)
- [ ] **Written explanation** of your configuration changes

---

## Additional Resources

- [mod_evasive Official Documentation](https://github.com/jzdziarski/mod_evasive)
- [Apache Module Documentation](https://httpd.apache.org/docs/2.4/mod/)
- [fail2ban Alternative](https://www.fail2ban.org/)
- [OWASP DoS Prevention](https://owasp.org/www-community/attacks/Denial_of_Service)

---

## Next Steps

After completing this lab, consider exploring:

1. **fail2ban integration** for system-wide protection
2. **ModSecurity rules** for application-layer security
3. **Rate limiting** with nginx or HAProxy
4. **DDoS mitigation services** (CloudFlare, AWS Shield)
5. **Web Application Firewalls** (WAF) for comprehensive protection

---

## Summary

You've now learned to:
- Install and configure mod_evasive
- Test DoS protection mechanisms
- Customize blocking thresholds and durations
- Monitor and troubleshoot blocked requests
- Understand the balance between security and usability

mod_evasive provides an effective first line of defense against simple DoS attacks and brute force attempts on Apache web servers.
