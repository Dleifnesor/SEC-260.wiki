# Apache Web Server Hardening Guide

## Overview

This guide covers basic Apache hardening steps to improve the security posture of your web server. These implementations help protect against information disclosure and common web attacks.

---

## Prerequisites

- Apache web server installed and running
- Root or sudo access to the server
- Google Chrome browser (for testing)
- Basic familiarity with vi/vim editor

---

## I. Remove Server Version Banner

### Why This Matters

Exposing the version of your Apache server helps attackers during the reconnaissance phase. The default configuration reveals both the Apache version and OS type, making it easier for attackers to identify known vulnerabilities.

### Verification of Current State

1. Open Google Chrome and press `F12` to open Developer Tools
2. Navigate to your web server's IP address
3. Click on the **Network** tab in Developer Tools
4. Click on your site in the network requests list
5. Look at the **Response Headers** section
6. Document the Apache version currently being displayed

### Implementation

1. Navigate to your Apache configuration directory:
   ```bash
   cd $Web_Server/conf
   ```

2. Open the Apache configuration file:
   ```bash
   vi httpd.conf
   ```

3. Add the following directives to the configuration:
   ```apache
   ServerTokens Prod
   ServerSignature Off
   ```

4. Save the file and restart Apache:
   ```bash
   systemctl restart httpd
   ```
   *or*
   ```bash
   service httpd restart
   ```

### Testing

1. Open Chrome Developer Tools (`F12`)
2. Go to the **Network** tab
3. Refresh your web server page
4. Check the Response Headers - the Apache version should no longer be visible
5. **Take a screenshot for submission**

**What Changed:**
- `ServerTokens Prod` changes the header to show only "Apache" instead of version details
- `ServerSignature Off` removes version information from error pages (403, 404, 502, etc.)

---

## II. Disable Directory Browser Listing

### Why This Matters

Directory listings expose your file and folder structure to visitors, potentially revealing sensitive files, backup files, or information about your web application architecture.

### Test Default Behavior

1. Create a test directory with sample files:
   ```bash
   cd /var/www/html
   mkdir test
   cd test
   echo "Hello from the hi file" > hi
   echo "Hello from the hello file" > hello
   ```

2. Navigate to `http://YOUR_SERVER_IP/test` in a browser
3. Observe that you can see a listing of all files in the directory
4. Click on the `hi` and `hello` files to view their contents
5. **Take a screenshot of the directory listing for submission**

### Implementation

1. Navigate to your Apache configuration directory:
   ```bash
   cd $Web_Server/conf
   ```

2. Open the configuration file:
   ```bash
   vi httpd.conf
   ```

3. Find the `<Directory /var/www/html>` section and modify the `Options` directive:
   ```apache
   <Directory /var/www/html>
       ...
       Options None
       ...
   </Directory>
   ```

4. Save the file and restart Apache:
   ```bash
   systemctl restart httpd
   ```

### Testing

1. Navigate to `http://YOUR_SERVER_IP/test` in a browser
2. You should now see a **403 Forbidden** error instead of the directory listing
3. **Take a screenshot of the Forbidden message for submission**
4. Navigate to `http://YOUR_SERVER_IP/test/hi` or `http://YOUR_SERVER_IP/test/hello`
5. Verify that individual files are still accessible

---

## III. Disable TRACE HTTP Request

### Why This Matters

The TRACE HTTP method echoes back the request it receives, which was originally intended for debugging purposes. However, this functionality enables **Cross-Site Tracing (XST)** attacks, where attackers can potentially steal cookie information and authentication tokens.

### Test Default Behavior

1. Install telnet if not already available:
   ```bash
   yum install telnet
   ```
   *or*
   ```bash
   apt-get install telnet
   ```

2. Open a telnet session to your local Apache server:
   ```bash
   telnet localhost 80
   ```

3. Make a TRACE request:
   ```
   TRACE / HTTP/1.1
   Host: test
   [Press Enter twice]
   ```

4. Observe that the server echoes back your request

5. Test with arbitrary content:
   ```
   TRACE /blahblahblah!!! HTTP/1.1
   Host: ToTheMoon
   Meaningless: NonSense
   [Press Enter twice]
   ```

6. **Test with script injection** (demonstrates the XST vulnerability):
   ```
   TRACE /<script>foo</script> HTTP/1.1
   Host: ToTheMoon
   Meaningless: NonSense <script>bar</script>
   [Press Enter twice]
   ```

7. **Take a screenshot showing the TRACE response with script tags for submission**

### Understanding the Risk

If the TRACE method successfully echoes back JavaScript, attackers could potentially:
- Inject scripts into responses
- Access authentication headers
- Steal session tokens
- Redirect sensitive data to malicious sites

### Implementation

1. Navigate to your Apache configuration directory:
   ```bash
   cd $Web_Server/conf
   ```

2. Open the configuration file:
   ```bash
   vi httpd.conf
   ```

3. Add the following directive:
   ```apache
   TraceEnable off
   ```

4. Save the file and restart Apache:
   ```bash
   systemctl restart httpd
   ```

### Testing

1. Open a telnet session again:
   ```bash
   telnet localhost 80
   ```

2. Attempt a TRACE request:
   ```
   TRACE / HTTP/1.1
   Host: test
   [Press Enter twice]
   ```

3. You should receive a **405 Method Not Allowed** response:
   ```
   HTTP/1.1 405 Method Not Allowed
   Date: [current date]
   Server: Apache
   Allow:
   Content-Length: 223
   Content-Type: text/html; charset=iso-8859-1
   
   <!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
   <html><head>
   <title>405 Method Not Allowed</title>
   </head><body>
   <h1>Method Not Allowed</h1>
   <p>The requested method TRACE is not allowed for the URL /.</p>
   </body></html>
   ```

4. **Take a screenshot of the 405 response for submission**

---

## Submission Requirements

Ensure you have the following screenshots:
1. Initial Apache version from Response Headers
2. Response Headers after hardening (version removed)
3. Directory listing before hardening
4. 403 Forbidden error after disabling directory listing
5. TRACE request with script tags (before hardening)
6. 405 Method Not Allowed response (after hardening)

---

## Summary

After completing these hardening steps, your Apache web server will:
- No longer disclose version information to potential attackers
- Prevent directory browsing that could reveal sensitive file structures
- Block TRACE requests that could be exploited for Cross-Site Tracing attacks

These are fundamental security practices that should be implemented on all production Apache web servers.

---

## Additional Resources

- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [CIS Apache HTTP Server Benchmarks](https://www.cisecurity.org/)

---

**Note:** Always test configuration changes in a non-production environment first, and ensure you have backups before modifying production server configurations.