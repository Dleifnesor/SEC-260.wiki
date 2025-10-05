# MITM Proxy Lab

## Table of Contents

- [Prerequisites](#prerequisites)
- [Part 1: Basic Proxy Configuration](#part-1-basic-proxy-configuration)
- [Part 2: Intercepting HTTPS Traffic](#part-2-intercepting-https-traffic)
- [Part 3: Modifying Traffic in Real-Time](#part-3-modifying-traffic-in-real-time)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Setup
- **Kali Linux VM** (Attacking machine)
- **Windows 10 VM** (Target machine)

### Before Starting
1. Log into both VMs
2. Confirm both machines have working IP addresses
3. **Write down the Kali server IP address** - you'll need this later

### Initial Kali Configuration

If needed, update MITMProxy on Kali:

```bash
easy_install --upgrade pip
pip install mitmproxy
```

**Note:** New versions of mitmproxy use TLS 1.2, so Windows IE may need updates:
- IE → Tools → Internet Options → Advanced → Check TLS 1.2

---

## Understanding MITMProxy

MITMProxy intercepts all HTTP and HTTPS requests by:
1. Making requests on behalf of the client
2. Decrypting the HTTPS communication channel
3. Using its own SSL/TLS method to retrieve websites
4. Allowing inspection and modification of decrypted data
5. Re-encrypting and forwarding to the intended destination

This creates a window where data is vulnerable to sniffing or modification.

**Commercial proxies work identically**, allowing antivirus and intrusion detection systems to filter malicious traffic before it reaches clients.

---

## Part 1: Basic Proxy Configuration

### Step 1: Start MITMProxy on Kali

Run the proxy with default settings:

```bash
mitmproxy
```

You should see:
- Empty screen with `[0]` in the bottom left
- `?:help [*:8080]` in the bottom right on a blue bar

**Tip:** To change the port, check available switches with `mitmproxy -h`

### Step 2: Configure Windows 10 Proxy Settings

1. Open **Internet Explorer**
2. Click **Tools**
3. Go to **Internet Options**
4. Select **Connections** tab
5. Click **LAN Settings**
6. Check **"Use a proxy server for your LAN"**
7. Enter:
   - **Address:** Your Kali VM IP address
   - **Port:** 8080
8. Click **OK** to save

**Security Note:** This manual process demonstrates the concept. However, malicious software can automatically modify browser configuration files to inject rogue proxy addresses. Most applications support proxy settings, not just browsers.

### Step 3: Capture HTTP Traffic

1. In Internet Explorer, browse to: `http://burlingtoncityarts.org`
2. Watch the MITMProxy screen on Kali
3. Observe all traffic flowing through the proxy

**📸 Screenshot Required:** MitmProxy capturing the Burlington City Arts GET Request

---

## Part 2: Intercepting HTTPS Traffic

### Step 1: Observe Certificate Warnings

1. In IE, browse to: `https://login.comcast.net/login`
2. You should receive certificate errors

**❓ Question 1:** Why is a certificate error displayed? (Write a sentence or two)

<details>
<summary>Hint</summary>
Think about the certificate chain and who signed the MITMProxy certificate versus what the browser expects.
</details>

### Step 2: Install MITM Proxy CA Certificate

Malware can add Certificate Authorities to the certificate store. To simulate this:

1. Browse to: `http://mitm.it`
2. Click on the **Windows icon**
3. If the site doesn't link properly, view the page source to find the relative reference
4. Click on the **.p12 file** to download
5. Install the certificate with these **critical settings:**
   - During import, change the **Certificate Store**
   - Select **Trusted Root Certification Authorities**

### Step 3: Verify HTTPS Interception

1. Browse to: `https://wikipedia.org`
2. You should **NOT** receive any certificate warnings

**❓ Question 2:** Why was Wikipedia able to load with no certificate warnings?

<details>
<summary>Hint</summary>
What changed in the certificate trust chain after installing the MITM CA certificate?
</details>

### Step 4: View Encrypted Traffic in Clear Text

1. In the Kali MITMProxy window, observe GET requests and other traffic that would normally be encrypted
2. On Wikipedia, search for: **"Champlain College"**
3. Review the MitmProxy output to find the request showing your search

**📸 Screenshot Required:** MITM Proxy logs showing the Champlain College search in clear text (normally encrypted)

### Step 5: Go Deeper - Capture Credentials

**Advanced Challenge:**

1. On the Windows VM, go to any encrypted login page (HTTPS)
2. Enter a username and password (use test credentials only!)
3. In the MITM Proxy window on Kali, find the POST packet
4. View the details to see the username and password in clear text

**📸 Screenshot Required:** Clear text password from intercepted POST request

---

## Part 3: Modifying Traffic in Real-Time

MITMProxy supports three types of attacks:

| Attack Type | Description |
|-------------|-------------|
| **Confidentiality** | Default behavior - attacker views information not intended for them |
| **Availability** | Shutting down the proxy prevents victim from accessing the Internet |
| **Integrity** | Modifying data in transit - the most dangerous type |

### Understanding Integrity Attacks

SSL/TLS is designed to protect against data modification, but MITMProxy can:
- Stop a connection mid-stream
- Allow inspection of decrypted content
- Arbitrarily modify data before forwarding
- Re-encrypt with the victim seeing no indication of tampering

### Step 1: Restart MITMProxy with Mapping

1. On Kali, press **`q`** to quit mitmproxy
2. Confirm by answering **yes**
3. Restart with the mapping command:

```bash
mitmproxy --map-remote "|https://champlain.edu|https://uvm.edu"
```

**Note:** That's TWO dashes before "map-remote"

This filter replaces any occurrence of the Champlain URL with the UVM URL in any site you visit over HTTP or HTTPS.

### Step 2: Test the Replacement

1. Return to Wikipedia
2. Enter **"Champlain"** into the search bar
3. The **University of Vermont** webpage should be returned instead!

**📸 Screenshot Required:** MitmProxy flow showing the Champlain query being redirected to UVM results

### Step 3: Create Your Own Replacement

Design and implement your own replacement with terms and sites of your choosing.

**Syntax:**
```bash
mitmproxy --map-remote "|https://source-url|https://destination-url"
```

**📸 Screenshot Required:** Your custom replacement in action

**❓ Question 3:** Identify one reason a malicious actor might use MITM replacement attacks in the real world.

<details>
<summary>Example Scenarios to Consider</summary>

- Financial fraud
- Misinformation campaigns
- Phishing attacks
- Corporate espionage
- Cryptocurrency wallet address replacement
</details>

---

### Deliverables

1. MitmProxy capturing Burlington City Arts GET Request
2. MITM Proxy logs showing Champlain College search in clear text
3. Clear text password from intercepted POST request
4. MitmProxy flow showing Champlain→UVM replacement
5. Your custom replacement demonstration

### Questions to Answer

1. **Why is a certificate error displayed when browsing to the Comcast login page?**

2. **Why was Wikipedia able to load with no certificate warnings after installing the CA certificate?**

3. **Identify one reason a malicious actor might use MITM replacement attacks.**

---

## Security Implications

This lab demonstrates several critical security concepts:

### For Users
- Be cautious about certificate warnings
- Never install untrusted CA certificates
- Verify SSL/TLS connections show the expected certificate chain
- Be aware that malware can modify proxy settings

### For Organizations
- Legitimate SSL/TLS proxies serve important security functions
- Proper certificate management is critical
- User education about certificate warnings is essential
- Monitor for unauthorized proxy configuration changes

### Defensive Measures
- Certificate pinning in applications
- Regular security awareness training
- Network monitoring for unusual proxy activity
- Endpoint protection to prevent malicious certificate installation

---

## Troubleshooting

### MITMProxy won't start
```bash
# Update pip first
easy_install --upgrade pip

# Reinstall mitmproxy
pip install --upgrade mitmproxy
```

### Certificate errors persist
- Ensure TLS 1.2 is enabled in IE
- Verify certificate installed in Trusted Root CA store
- Clear browser cache and restart IE

### Windows can't reach websites
- Verify Kali IP address is correct in proxy settings
- Ensure MITMProxy is running on Kali
- Check firewall settings on both VMs

### mitm.it page won't load
- Ensure proxy is configured correctly in Windows
- Try accessing via IP: `http://[KALI-IP]:8080`
- View page source to manually download certificate

---

## Additional Resources

- [MITMProxy Documentation](https://docs.mitmproxy.org/)
- [SSL/TLS Best Practices](https://www.ssl.com/guide/ssl-best-practices/)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
