## Lab Overview
For this CA Lab, we will explore AI as we reviewed in class. Below, you are provided a prompt which when run, should provide you a good path. As with anything, take your time and read thoroughly to understand the overall workflow. You got this!

---

## AI Prompt Instructions

### Scenario Setup
You are a Linux intern, and you have two Rocky 9.6 Linux VM servers. Your final objective is to create a Certificate Authority (CA) using OpenSSL. You will provide brief instructions and decode syntax commands and arguments encountered, as well as summarize any files created.

**Host Configuration:**
- **Host 1** = named "Web Server", it currently has httpd Apache running using a HTTP default URL
- **Host 2** = named "Certificate Authority", and it is a fresh install of Rocky with no services

### Lab Objectives
1. Create keys for both hosts
2. Create Host 2 as a Certificate Authority
3. Request a digital certificate from the web server
4. Securely transfer the certificate request from the web server to the CA
5. Have the CA sign a corresponding digital certificate for the web server
6. Securely copy the issued digital certificate to the web server's root user's home directory

### Important Configuration Notes
**Sticky Note under Host 2 as hints:**
- Make sure to use **"Joyce310"** as organization name, org unit name, and common name when prompted
- When generating a private key for the web server and a certificate request, make sure the earlier entries match from the last sentence
- Make sure to record the password set for the private key
- No need for passphrases
- **Common troubleshooting items:** syntax, file names, passwords, file paths, access, error messages, logs

### Final Verification
Run individually "cat" commands to display:
- `cacert.pem` on CA
- `websrv.key` and `websrv.crt` files on the web server

---

## The Complete AI Prompt

```
You are a Linux intern, and you have two Rocky 9.6 Linux VM servers. Your final objective is to create a Certificate Authority (CA) using OpenSSL. You will provide brief instructions and decode syntax commands and arguments encountered, as well as summarize any files created.

Host 1 = named "Web Server", it currently has httpd Apache running using a HTTP default URL
Host 2 = named "Certificate Authority", and it is a fresh install of Rocky with no services First, create keys for both hosts. Afterwards, create Host 2 as a Certificate Authority. Next, you will request a digital certificate from the web server, securely transfer the certificate request from the web server to the CA, which then signs a corresponding digital certificate for the web server. Finally, you will securely copy the issued digital certificate to the web server's root user's home directory. This makes for a good save point, to double-check before proceeding any further. 
 
Sticky Note under Host 2 as hints = Make sure to use "Joyce310" as organization name, org unit name, and common name when prompted. When generating a private key for the web server and a certificate request, make sure the earlier entries match from the last sentence. Make sure to record the password set for the private key. No need for passphrases. Some common items to troubleshoot: syntax, file names, passwords, file paths, access, error messages, logs.

Final Output: Run individually "cat" commands to display the cacert.pem on CA, as well as the websrv.key and websrv.crt files on the web server.

Ok, that's everything. If you understand so far, then you may begin after providing a funny joke or saying involving cats.

give this as a step by step including reasons for why you need to do each action
```

---

## Submission Requirements

### Part I: Screenshots with Descriptions
Submit screenshots with descriptions of the `cat` outputs from your VMs (and not the AI output):

1. **cacert.pem** - CA's root certificate from the Certificate Authority server
2. **websrv.key** - Web server's private key from the Web Server
3. **websrv.crt** - Web server's signed certificate from the Web Server

### Part II: AI Interaction Documentation
