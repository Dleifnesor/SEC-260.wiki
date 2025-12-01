# PHP Shell Lab

Web shells are very common footholds for attackers and pen-testers alike. Getting write access to a web server that supports PHP is all it takes to try and get a PHP shell loaded.

---

## I. Lab Prep - Install PHP

On Rocky Web VM, to obtain a list of available PHP versions:
```bash
$ dnf module list php
```

Activate (enable) a newer module:
```bash
$ dnf module enable php:8.2
```

Install PHP with modules usually installed with it:
```bash
$ dnf install php php-cli php-gd php-curl php-zip php-mbstring
```

Validate installed version:
```bash
php -v
```

Create the file `/var/www/html/info.php` with the following syntax:
```php
<?php
    phpinfo();
?>
```

Restart httpd:
```bash
sudo systemctl restart httpd
```

On Kali, navigate to `http://your-web-server-ip/info.php` to display default PHP config info.

---

## Challenge 1 (80 Points): Build a simple PHP Shell that allows command execution through GET request

### Requirements

1. `/var/www/html` is the default web directory for Apache in CentOS

2. Create a PHP file that will use the "system" function for commands passed through GET parameters
   - This can be a simple 1-line script
   - `<?php` is the opening tag for php scripts. `?>` is the closing tag
   - `$_GET` is the built-in PHP variable for URL parameters passed through GET requests
     - Example: if url was `http://www.test.com/test.php?name=cyber`
     - Then `$_GET['name']` would be `cyber`
   - `system()` function - will run the system command within the parentheses

3. Use a browser to see if you can execute `cat /etc/passwd` through the php file
   - Remember - you can't send "spaces" through a URL, so need to use %encoding

4. Try other commands!

5. Submit screenshot(s) of browser showing command execution & successful php syntax

---

## Challenge 2 Build a PHP Web Shell with minimal "letters"

Scanning tools may look for PHP files with common functions like `system()` and `exec()`. However, it is possible to use GET and POST parameters to send the PHP functions as well as the system commands.

### Requirements

1. Create a web shell that only has the method GET in the script

### Hints
- Collect both the PHP function (e.g. `system`) and the system command (e.g. `/etc/passwd`) as two different GET parameters
- Use `&` to join multiple GET parameters
  - Example: `http://www.test.com/test.php?firstname=cyber&lastname=duck`
- Underscores (and double underscores, triple underscores...) can be used in (or as) variable names
  - Example: `$_=foo` would be a variable called "_"

2. Submit screenshot(s) of browser showing command execution & successful php syntax

---

## Submission Requirements

- Screenshot(s) demonstrating successful command execution through the web browser
- PHP source code showing the syntax used for both challenges
- Evidence of commands being executed on the target system
