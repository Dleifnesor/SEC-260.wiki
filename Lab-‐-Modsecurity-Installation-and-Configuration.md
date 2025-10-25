
## Protection Features

The ModSecurity Core Rules provide comprehensive protection through:

- **HTTP Protection** – Detects violations of HTTP protocol and locally defined usage policies
- **Real-time Blacklist Lookups** – Utilizes 3rd party IP reputation services
- **Web-based Malware Detection** – Identifies malicious web content via Google Safe Browsing API
- **HTTP Denial of Service Protections** – Defends against HTTP flooding and slow HTTP DoS attacks
- **Common Web Attacks Protection** – Detects common web application security vulnerabilities
- **Automation Detection** – Identifies bots, crawlers, scanners, and other malicious automated activity
- **AV Scanning Integration** – Detects malicious files uploaded through web applications
- **Sensitive Data Tracking** – Monitors credit card usage and prevents data leakage
- **Trojan Protection** – Detects access to trojan horses
- **Application Defect Identification** – Alerts on application misconfigurations
- **Error Detection and Hiding** – Disguises error messages sent by the server

---

## Pre-Lab Setup

### Prerequisites

1. **Launch Apache Web VM**
   - You can revert snapshot prior to vhosts, keep vhost configuration, or recall index.html locations to undo vhosts

2. **Create Test Page**
   ```bash
   echo "Hello World" > /var/www/html/index.html
   ```

3. **Determine Your Server IP Address**
   
   First, find your web server's IP address:
   
   ```bash
   ip a
   ```
   
   Look for your primary network interface (usually `ens18`, `eth0`, or similar) and note the IPv4 address.
   
   **Example Output:**
   ```
   ens18: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
       link/ether bc:24:11:af:01:5d brd ff:ff:ff:ff:ff:ff
       altname enp0s18
       inet 10.0.17.153/24 brd 10.0.17.255 scope global dynamic noprefixroute ens18
   ```
   
   In this example, the server IP is **10.0.17.153**

4. **Baseline Testing**
   
   Before installing ModSecurity, test these simulated attack URLs from a browser and record the results:
   
   - `http://YOUR-SERVER-IP/?../../boot`
   - `http://YOUR-SERVER-IP/?<script>XSS Attack</script>`
   
   **Example with IP 10.0.17.153:**
   - `http://10.0.17.153/?../../boot`
   - `http://10.0.17.153/?<script>XSS Attack</script>`
   
   These baseline tests will help you compare behavior after ModSecurity is enabled.

4. **Disable Apache Test Page**
   
   It's good security practice to disable sample web pages. The Apache sample page is loaded by `welcome.conf`:
   
   ```bash
   mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/welcome.conf.disabled
   ```

---

## Installation Steps

### 1. Install ModSecurity Package

```bash
dnf install mod_security -y
```

This installs ModSecurity and integrates it with Apache.

---

### 2. Verify Module Integration

**Check Configuration File Location:**

```bash
cd /etc/httpd/conf.d
pwd
# Output: /etc/httpd/conf.d

ll mod_security.conf
# Output: -rw-r--r-- 1 root root 2139 Jun 10 2094 mod_security.conf
```

**Verify Module is Loaded:**

```bash
httpd -M | grep security
# Output: security2_module (shared)
```

**Restart Apache and Check Logs:**

```bash
systemctl restart httpd
tail /etc/httpd/logs/error_log
```

**Expected Log Output:**

```
[Mon Apr 18 06:24:35.170359 2016] [suexec:notice] [pid 2819] AH01232: suEXEC mechanism enabled (wrapper: /usr/sbin/suexec)
[Mon Apr 18 06:24:35.170461 2016] [:notice] [pid 2819] ModSecurity for Apache/2.7.3 (http://www.modsecurity.org/) configured.
[Mon Apr 18 06:24:35.170469 2016] [:notice] [pid 2819] ModSecurity: APR compiled version="1.4.8"; loaded version="1.4.8"
[Mon Apr 18 06:24:35.170476 2016] [:notice] [pid 2819] ModSecurity: PCRE compiled version="8.32 "; loaded version="8.32 2012-11-30"
[Mon Apr 18 06:24:35.170483 2016] [:notice] [pid 2819] ModSecurity: LUA compiled version="Lua 5.1"
[Mon Apr 18 06:24:35.170488 2016] [:notice] [pid 2819] ModSecurity: LIBXML compiled version="2.9.1"
[Mon Apr 18 06:24:35.451568 2016] [auth_digest:notice] [pid 2819] AH01757: generating secret for digest authentication ...
[Mon Apr 18 06:24:35.452305 2016] [lbmethod_heartbeat:notice] [pid 2819] AH02282: No slotmem from mod_heartmonitor
[Mon Apr 18 06:24:35.501101 2016] [mpm_prefork:notice] [pid 2819] AH00163: Apache/2.4.6 (CentOS) PHP/5.4.16 configured -- resuming normal operations
```

The logs display the ModSecurity version and configuration details.

---

### 3. Review Configuration and Log Files

**Inspect Main Configuration File:**

```bash
cat /etc/httpd/conf.d/mod_security.conf
```

Look for the rule include paths:

```apache
# ModSecurity Core Rules Set configuration
IncludeOptional modsecurity.d/*.conf
IncludeOptional modsecurity.d/activated_rules/*.conf
```

**Verify Rules Directory:**

```bash
cd /etc/httpd/modsecurity.d
pwd
# Output: /etc/httpd/modsecurity.d

ll
# Output:
# total 4
# drwxr-xr-x 2 root root 4096 Jun 10 2014 activated_rules
```

Rules are loaded from the `activated_rules` folder.

**Verify Audit Log Creation:**

The audit log file should be created at:

```
/var/log/httpd/modsec_audit.log
```

---

### 4a. Install Core Rule Set (CRS)

Download and install the official Core Rule Set:

```bash
dnf install mod_security_crs -y
```

The rule sets are automatically symlinked to `activated_rules` and become effective immediately.

**Verify Rules Installation:**

```bash
ls -l /etc/httpd/modsecurity.d/activated_rules
```

---

### 4b. Modify Core Rule Set (Lab Environment Fix)

A default rule may cause issues in the lab environment and needs to be disabled.

**Steps:**

1. Navigate to the activated rules directory:
   ```bash
   cd /etc/httpd/modsecurity.d/activated_rules
   ```

2. Edit the protocol anomalies configuration:
   ```bash
   vi modsecurity_crs_21_protocol_anomalies.conf
   ```

3. Find the rule comment: **"Check that the host header is not an IP address"**

4. Comment out the rule by adding `#` before the line starting with:
   ```
   SecRule REQUEST_HEADERS:Host "^[\d.:+$" "phase:2,rev:'2',:ver...
   ```

5. Save the file (`:wq` in vi)

6. Restart Apache:
   ```bash
   systemctl restart httpd
   ```

---

## Lab Submission Requirements

Submit screenshots showing:

1. **Screenshot 1:** Output of `ls /etc/httpd/modsecurity.d/activated_rules` showing installed rules
2. **Screenshot 2:** Verification that `/var/log/httpd/modsec_audit.log` was created

---

## Testing ModSecurity

After installation, retest the simulated attack URLs from the Pre-Lab Setup:

**Using your server IP (example: 10.0.17.153):**
- `http://10.0.17.153/?../../boot`
- `http://10.0.17.153/?<script>XSS Attack</script>`

Compare the results with your baseline tests. ModSecurity should now detect and log (or block) these attack patterns.

**What to look for:**
- Check `/var/log/httpd/modsec_audit.log` for detected attacks
- Compare HTTP response codes (before vs after ModSecurity)
- Note any blocked requests or modified responses

---

## Troubleshooting

### Common Issues

**ModSecurity module not loading:**
- Verify installation: `rpm -qa | grep mod_security`
- Check syntax: `httpd -t`
- Review error logs: `tail -f /etc/httpd/logs/error_log`

**Rules not activating:**
- Verify symlinks in `activated_rules` directory
- Check file permissions
- Ensure Apache was restarted after configuration changes

**Audit log not created:**
- Check directory permissions: `ls -ld /var/log/httpd/`
- Verify ModSecurity directive in configuration
- Check SELinux contexts if applicable

---

## Additional Resources

- [ModSecurity Official Website](http://www.modsecurity.org/)
- [OWASP ModSecurity Core Rule Set](https://coreruleset.org/)
- [ModSecurity Reference Manual](https://github.com/SpiderLabs/ModSecurity/wiki/Reference-Manual)

