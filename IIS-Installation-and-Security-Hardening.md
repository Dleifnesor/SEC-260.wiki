## Installing IIS on Windows

### Prerequisites
- Windows 10/11 Pro or Windows Server
- Administrator access

### Installation Steps

1. **Open Windows Features**
   - Press `Win + R`, type `optionalfeatures`, press Enter
   - Or: Control Panel → Programs → Turn Windows features on or off

2. **Enable IIS**
   - Check "Internet Information Services"
   - Expand and select:
     - Web Management Tools → IIS Management Console
     - World Wide Web Services → Common HTTP Features (all)
     - World Wide Web Services → Security (all recommended)
   - Click OK and wait for installation

3. **Verify Installation**
   - Open browser and navigate to `http://localhost`
   - You should see the IIS welcome page
   - Open IIS Manager: Press `Win + R`, type `inetmgr`, press Enter

---

## IIS Security Hardening

### Reference URLs for Securing IIS

1. **Microsoft Official Documentation**  
   https://learn.microsoft.com/en-us/iis/get-started/whats-new-in-iis-10/iis-security-best-practices

2. **CISA IIS Security Guidelines**  
   https://www.cisa.gov/news-events/alerts/2010/09/27/securing-microsoft-internet-information-services

3. **OWASP IIS Security Configuration**  
   https://cheatsheetseries.owasp.org/cheatsheets/IIS_Configuration_Cheat_Sheet.html

4. **CIS Benchmark for IIS**  
   https://www.cisecurity.org/benchmark/microsoft_iis

---

## 4 Security Controls Implementation

### Security Control 1: Remove Unnecessary HTTP Response Headers

**Description:**  
By default, IIS sends response headers that reveal server information (e.g., "X-Powered-By", "Server" headers). Removing these headers prevents information disclosure and makes it harder for attackers to fingerprint your server.

**Implementation Steps:**
1. Open IIS Manager
2. Select your server or website
3. Double-click "HTTP Response Headers"
4. Remove the following headers:
   - X-Powered-By
   - X-AspNet-Version
   - Server (modify via URL Rewrite or custom module)

**Screenshot Location:** `[Insert screenshot showing HTTP Response Headers with removed headers]`

---

### Security Control 2: Enable Request Filtering

**Description:**  
Request filtering blocks malicious requests based on specific criteria such as file extensions, HTTP verbs, and URL length. This prevents common attacks like directory traversal and execution of dangerous file types.

**Implementation Steps:**
1. Open IIS Manager
2. Select your website
3. Double-click "Request Filtering"
4. Configure the following:
   - **File Extensions:** Deny dangerous extensions (.exe, .bat, .cmd, .com)
   - **HTTP Verbs:** Allow only GET, POST, HEAD (deny TRACE, TRACK, OPTIONS)
   - **URL Limits:** Set maximum URL length to 4096 bytes
   - **Query String Limits:** Set maximum query string to 2048 bytes

**Screenshot Location:** `[Insert screenshot showing Request Filtering configuration]`

---

### Security Control 3: Disable Directory Browsing

**Description:**  
Directory browsing allows users to see all files and folders in a directory if no default document exists. Disabling this prevents unauthorized users from viewing your directory structure and locating sensitive files.

**Implementation Steps:**
1. Open IIS Manager
2. Select your website
3. Double-click "Directory Browsing"
4. Click "Disable" in the Actions pane
5. Apply changes

**Screenshot Location:** `[Insert screenshot showing Directory Browsing disabled]`

---

### Security Control 4: Implement HTTPS with SSL/TLS

**Description:**  
Enforcing HTTPS encrypts data in transit between the client and server, protecting against eavesdropping and man-in-the-middle attacks. This control ensures all communication is secure.

**Implementation Steps:**
1. **Obtain SSL Certificate:**
   - Use Let's Encrypt, commercial CA, or self-signed certificate for testing
   
2. **Install Certificate:**
   - Open IIS Manager
   - Select your server → "Server Certificates"
   - Import or create certificate

3. **Add HTTPS Binding:**
   - Select your website → "Bindings" → "Add"
   - Type: https
   - Port: 443
   - SSL Certificate: Select your certificate

4. **Enforce HTTPS Redirect:**
   - Install URL Rewrite module
   - Create rule to redirect all HTTP to HTTPS

**Screenshot Location:** `[Insert screenshot showing HTTPS binding and SSL certificate installed]`

---

## Additional Security Recommendations

- Keep IIS and Windows updated with latest security patches
- Use a Web Application Firewall (WAF)
- Implement IP restrictions for sensitive areas
- Enable logging and monitor for suspicious activity
- Use least privilege principle for application pool identities
- Regularly review and remove unused IIS features and modules

---

## Verification Checklist

- [ ] IIS installed successfully
- [ ] Default website accessible
- [ ] Unnecessary HTTP headers removed
- [ ] Request filtering configured
- [ ] Directory browsing disabled
- [ ] HTTPS enabled with valid certificate
- [ ] All changes documented with screenshots

---

