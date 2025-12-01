# MySQL and PHP Integration - Lab 1

This lab demonstrates how to integrate MySQL/MariaDB with PHP to create dynamic web applications. You'll build forms that interact with a database and learn about SQL injection vulnerabilities.

---

## Lab Preparation

### Step 1: Bring Up Your Server

Ensure your Apache-PHP-MySQL Server from the previous lab is running:
```bash
# Check system status
sudo systemctl status httpd
sudo systemctl status mariadb
```

If services are not running, start them:
```bash
sudo systemctl start httpd
sudo systemctl start mariadb
```

### Step 2: Verify Connectivity

From your Windows workstation, test connectivity:
- Open a web browser
- Navigate to: `http://your-rocky-ip/info.php`
- Verify the PHP info page displays

### Step 3: Verify MariaDB is Running

Connect to MySQL:
```bash
mysql -u root -p
```

Enter your root password when prompted.

### Step 4: Check the Pets Database

Verify the `pets` database exists:
```sql
SHOW DATABASES;
```

You should see `pets` in the list. If not, create it:
```sql
CREATE DATABASE pets;
USE pets;
CREATE TABLE cats
(
  id              INT unsigned NOT NULL AUTO_INCREMENT,
  name            VARCHAR(150) NOT NULL,
  owner           VARCHAR(150) NOT NULL,
  birth           DATE NOT NULL,
  PRIMARY KEY     (id)
);

INSERT INTO cats (name, owner, birth) VALUES
  ('Siggy', 'Harold', '2018-01-05'),
  ('Freya', 'Gutenberg', '2017-11-10'),
  ('Patches', 'Charlie', '2015-05-15');
```

Verify the data:
```sql
SELECT * FROM cats;
```

Exit MySQL:
```sql
exit;
```

### Step 5: Create a MySQL User for Apache/PHP

**Why do we need this?**
It's a security best practice to create a dedicated MySQL user for web applications instead of using the root account. This user will have limited permissions only on the `pets` database.

Log back into MySQL as root:
```bash
mysql -u root -p
```

Create a new MySQL user with permissions for the pets database:
```sql
GRANT ALL PRIVILEGES ON pets.* TO 'webuser'@'localhost' IDENTIFIED BY 'WebPass123!';
```

**Customize this command:**
- Replace `'webuser'` with your desired username
- Replace `'WebPass123!'` with your desired password

**What this does:**
- `GRANT ALL PRIVILEGES` - Gives full access to the database
- `ON pets.*` - Only to the pets database and all its tables
- `TO 'webuser'@'localhost'` - Creates a user that can only connect from localhost
- `IDENTIFIED BY 'WebPass123!'` - Sets the password

Flush privileges to apply changes:
```sql
FLUSH PRIVILEGES;
```

Exit MySQL:
```sql
exit;
```

### Step 6: Verify the New User Account

Test the new user account:
```bash
mysql -u webuser -p
```

Enter the password you created (e.g., `WebPass123!`)

Verify access to the pets database:
```sql
USE pets;
SHOW TABLES;
SELECT * FROM cats;
```

If everything works, exit:
```sql
exit;
```

---

## I. Challenge 1 - Cat Birthday Lookup Form and Script

### Overview

You will create an HTML form that allows users to search for a cat's birthday by name. The form submits to a PHP script that queries the MySQL database and displays the results.

**Files to create:**
1. `birthday.html` - The HTML form
2. `birthday.php` - The PHP script that processes the form

### Step 1: Create the HTML Form

Create the birthday form:
```bash
sudo nano /var/www/html/birthday.html
```

Add the following content:
```html
<html>
<body>
<form action="birthday.php" method="post">
Look up your cat's birthday! </br>
Cats Name: <input type="text" name="name"></br>
<input type="Submit">
</form>
</body>
</html>
```

Save and exit (`Ctrl+X`, then `Y`, then `Enter`)

**Understanding the HTML:**
- `<form action="birthday.php" method="post">` - Submits data to birthday.php using POST
- `<input type="text" name="name">` - Text field called "name" for the cat's name
- `<input type="Submit">` - Submit button

### Step 2: Create the PHP Script

Create the PHP processing script:
```bash
sudo nano /var/www/html/birthday.php
```

Add the following content (replace username and password with your values):
```php
<?php
// Set the vars used for your DB connection, using new account creds
// Replace these with YOUR username and password from Lab Prep Step 5
$username = "webuser";
$password = "WebPass123!";
$database = "pets";

// Acquire the Cat's name from your HTML POST
$name = $_POST['name'];

// Establish MySQL connection called $mysqli
$mysqli = new mysqli('localhost', $username, $password, $database);

// Check connection
if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}

// Define your query - pay close attention to ' and "!
$query = "SELECT * FROM cats WHERE name='" . $name . "'";

// Run query - result is returned as a resource id
// If query has error, __LINE__ will print the error from mysql
$result = $mysqli->query($query) or die($mysqli->error . __LINE__);

// Resource id results must be interpreted
// This while loop will run through the results row by row & echo name & birth fields
if ($result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        echo $row['name'] . "'s birthday is " . $row['birth'] . "</br>";
    }
} else {
    echo 'NO RESULTS';
}

// Close the connection
$mysqli->close();
?>
```

Save and exit (`Ctrl+X`, then `Y`, then `Enter`)

**Understanding the PHP Code:**

1. **Database Connection Variables:**
   ```php
   $username = "webuser";
   $password = "WebPass123!";
   $database = "pets";
   ```
   These store your MySQL credentials

2. **Getting Form Data:**
   ```php
   $name = $_POST['name'];
   ```
   Retrieves the cat's name from the HTML form

3. **Establishing Connection:**
   ```php
   $mysqli = new mysqli('localhost', $username, $password, $database);
   ```
   Creates a connection to the MySQL database

4. **Building the Query:**
   ```php
   $query = "SELECT * FROM cats WHERE name='" . $name . "'";
   ```
   Creates a SQL query to find the cat by name

5. **Executing the Query:**
   ```php
   $result = $mysqli->query($query);
   ```
   Runs the query and stores results

6. **Processing Results:**
   ```php
   while($row = $result->fetch_assoc()) {
       echo $row['name'] . "'s birthday is " . $row['birth'] . "</br>";
   }
   ```
   Loops through results and displays each cat's name and birthday

### Step 3: Set Proper Permissions

Ensure Apache can read the files:
```bash
sudo chmod 644 /var/www/html/birthday.html
sudo chmod 644 /var/www/html/birthday.php
sudo chown apache:apache /var/www/html/birthday.*
```

### Step 4: Test the Form

1. Open a web browser
2. Navigate to: `http://your-rocky-ip/birthday.html`
3. Enter a cat's name (e.g., "Siggy", "Freya", or "Patches")
4. Click Submit
5. You should see: `Siggy's birthday is 2018-01-05`

### Step 5: Take Screenshot

**Submit a screenshot showing:**
- The URL bar with `http://your-rocky-ip/birthday.php`
- The form input with a cat's name
- The successful result displaying the cat's birthday

---

## II. Challenge 2 - Owner Lookup Form and Script

### Overview

Modify the birthday lookup to search for cats by owner's name instead. This will display all information about the cat, not just the birthday.

### Step 1: Copy Existing Files

Create copies of the birthday files:
```bash
sudo cp /var/www/html/birthday.html /var/www/html/owner.html
sudo cp /var/www/html/birthday.php /var/www/html/owner.php
```

### Step 2: Modify the HTML Form

Edit the owner HTML form:
```bash
sudo nano /var/www/html/owner.html
```

Change the content to:
```html
<html>
<body>
<form action="owner.php" method="post">
Look up your cat's record by owner! </br>
Owner's Name: <input type="text" name="owner"></br>
<input type="Submit">
</form>
</body>
</html>
```

**Key changes:**
- Changed "Cats Name" to "Owner's Name"
- Changed `name="name"` to `name="owner"` in the input field
- Changed `action="birthday.php"` to `action="owner.php"`

Save and exit (`Ctrl+X`, then `Y`, then `Enter`)

### Step 3: Modify the PHP Script

Edit the owner PHP script:
```bash
sudo nano /var/www/html/owner.php
```

Change the content to:
```php
<?php
// Set the vars used for your DB connection
$username = "webuser";
$password = "WebPass123!";
$database = "pets";

// Acquire the Owner's name from your HTML POST
$owner = $_POST['owner'];

// Establish MySQL connection called $mysqli
$mysqli = new mysqli('localhost', $username, $password, $database);

// Check connection
if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}

// Define your query - searching by owner instead of name
$query = "SELECT * FROM cats WHERE owner='" . $owner . "'";

// Run query
$result = $mysqli->query($query) or die($mysqli->error . __LINE__);

// Display all fields from the cat's record
if ($result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        echo "Cat ID: " . $row['id'] . "</br>";
        echo "Name: " . $row['name'] . "</br>";
        echo "Owner: " . $row['owner'] . "</br>";
        echo "Birthday: " . $row['birth'] . "</br>";
        echo "</br>"; // Extra line break between records
    }
} else {
    echo 'NO RESULTS';
}

// Close the connection
$mysqli->close();
?>
```

**Key changes:**
- Changed `$name = $_POST['name'];` to `$owner = $_POST['owner'];`
- Changed query to search by owner: `WHERE owner='"`
- Updated echo statements to display all fields (id, name, owner, birth)
- Added `</br>` for line breaks between fields

Save and exit (`Ctrl+X`, then `Y`, then `Enter`)

### Step 4: Set Proper Permissions

```bash
sudo chmod 644 /var/www/html/owner.html
sudo chmod 644 /var/www/html/owner.php
sudo chown apache:apache /var/www/html/owner.*
```

### Step 5: Test the Owner Lookup

1. Navigate to: `http://your-rocky-ip/owner.html`
2. Enter an owner's name (e.g., "Harold", "Charlie", or "Gutenberg")
3. Click Submit
4. You should see all the cat's information displayed

**Expected output for "Harold":**
```
Cat ID: 1
Name: Siggy
Owner: Harold
Birthday: 2018-01-05
```

### Step 6: Take Screenshot

**Submit a screenshot showing:**
- The URL bar with the owner lookup page
- The form with an owner's name entered
- The full cat record displayed with all fields

---

## III. Challenge 3 - SQL Injection

### Overview

The forms we created are **vulnerable to SQL injection** because they directly concatenate user input into SQL queries without sanitization. This challenge demonstrates how an attacker can exploit this vulnerability.

### Understanding the Vulnerability

Look at the query construction in our PHP scripts:
```php
$query = "SELECT * FROM cats WHERE name='" . $name . "'";
```

When a user enters "Siggy", the query becomes:
```sql
SELECT * FROM cats WHERE name='Siggy'
```

But what if a user enters something malicious?

### The SQL Injection Attack

**Goal:** Display ALL cats' records without knowing their names or owners.

### Step 1: Understanding the Attack Vector

The key is to make the WHERE clause always evaluate to TRUE.

**Normal input:** `Siggy`
**Resulting query:** `SELECT * FROM cats WHERE name='Siggy'`

**Malicious input:** `' OR '1'='1`
**Resulting query:** `SELECT * FROM cats WHERE name='' OR '1'='1'`

Let's break this down:
- The first `'` closes the opening quote for name
- `OR '1'='1'` adds a condition that's always true
- The query now returns ALL records because `'1'='1'` is always true

### Step 2: Perform SQL Injection on Birthday Form

1. Navigate to: `http://your-rocky-ip/birthday.html`
2. In the "Cats Name" field, enter:
   ```
   ' OR '1'='1
   ```
3. Click Submit

**What happens:**
- The query becomes: `SELECT * FROM cats WHERE name='' OR '1'='1'`
- Because `'1'='1'` is always true, it returns ALL cats
- You should see ALL cats' birthdays displayed

### Step 3: Perform SQL Injection on Owner Form

1. Navigate to: `http://your-rocky-ip/owner.html`
2. In the "Owner's Name" field, enter:
   ```
   ' OR '1'='1
   ```
3. Click Submit

**What happens:**
- The query becomes: `SELECT * FROM cats WHERE owner='' OR '1'='1'`
- Returns ALL cat records with full details

### Alternative SQL Injection Payloads

Try these variations to see different attacks:

**Payload 1:** `' OR 1=1 --`
- The `--` comments out the rest of the query
- Example: `SELECT * FROM cats WHERE name='' OR 1=1 --'`

**Payload 2:** `' OR 'a'='a`
- Similar to the first, always true condition

**Payload 3:** `admin' --`
- For login forms, this bypasses password checks

**Payload 4:** `' OR '1'='1' LIMIT 1 --`
- Returns just the first record

### Step 4: Take Screenshots

**Submit screenshots showing:**
1. The SQL injection payload entered in the form field
2. All cat records being displayed as a result
3. Both the birthday and owner forms being exploited

---

## IV. How to Prevent SQL Injection

### Understanding the Problem

The vulnerability exists because we're building SQL queries by directly concatenating user input:
```php
$query = "SELECT * FROM cats WHERE name='" . $name . "'";
```

### Solution 1: Prepared Statements (RECOMMENDED)

Prepared statements separate SQL code from data, preventing injection:

**Secure birthday.php:**
```php
<?php
$username = "webuser";
$password = "WebPass123!";
$database = "pets";

$name = $_POST['name'];

$mysqli = new mysqli('localhost', $username, $password, $database);

if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}

// Use prepared statement
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE name = ?");
$stmt->bind_param("s", $name);  // "s" means string type
$stmt->execute();
$result = $stmt->get_result();

if ($result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        echo $row['name'] . "'s birthday is " . $row['birth'] . "</br>";
    }
} else {
    echo 'NO RESULTS';
}

$stmt->close();
$mysqli->close();
?>
```

**How it works:**
1. `prepare()` - Creates a prepared statement with `?` placeholder
2. `bind_param()` - Binds the variable to the placeholder
3. `execute()` - Runs the query safely
4. The database treats user input as data, not SQL code

### Solution 2: Input Validation

Validate and sanitize user input:
```php
$name = $_POST['name'];

// Remove any characters that aren't letters, numbers, or spaces
$name = preg_replace("/[^a-zA-Z0-9\s]/", "", $name);

// Or use mysqli_real_escape_string
$name = $mysqli->real_escape_string($name);
```

### Solution 3: Use PDO (Alternative)

PHP Data Objects (PDO) provides another secure option:
```php
<?php
$username = "webuser";
$password = "WebPass123!";
$database = "pets";

try {
    $pdo = new PDO("mysql:host=localhost;dbname=$database", $username, $password);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    
    $name = $_POST['name'];
    
    $stmt = $pdo->prepare("SELECT * FROM cats WHERE name = :name");
    $stmt->bindParam(':name', $name);
    $stmt->execute();
    
    $results = $stmt->fetchAll(PDO::FETCH_ASSOC);
    
    if (count($results) > 0) {
        foreach($results as $row) {
            echo $row['name'] . "'s birthday is " . $row['birth'] . "</br>";
        }
    } else {
        echo 'NO RESULTS';
    }
} catch(PDOException $e) {
    echo "Error: " . $e->getMessage();
}
?>
```

---

## V. Troubleshooting

### "Connection failed" Error

Check that MariaDB is running:
```bash
sudo systemctl status mariadb
```

Verify your credentials:
```bash
mysql -u webuser -p
```

### "Call to undefined function mysqli_connect()" Error

Install the PHP MySQL extension:
```bash
sudo dnf install php-mysqlnd -y
sudo systemctl restart httpd
```

Verify it's loaded:
```bash
php -m | grep -i mysql
```

### Blank Page / No Output

Check PHP error logs:
```bash
sudo tail -f /var/log/httpd/error_log
```

Enable error display (for debugging only):
```bash
sudo nano /etc/php.ini
```

Change these lines:
```ini
display_errors = On
error_reporting = E_ALL
```

Restart Apache:
```bash
sudo systemctl restart httpd
```

### "Access denied for user" Error

Verify the user exists and has permissions:
```bash
mysql -u root -p
```

```sql
SELECT User, Host FROM mysql.user;
SHOW GRANTS FOR 'webuser'@'localhost';
```

Re-grant permissions if needed:
```sql
GRANT ALL PRIVILEGES ON pets.* TO 'webuser'@'localhost';
FLUSH PRIVILEGES;
```

### SELinux Issues

If you're getting permission denied errors, check SELinux:
```bash
sudo setsebool -P httpd_can_network_connect_db 1
sudo setsebool -P httpd_can_network_connect 1
```

---

## VI. Submission Requirements

### Challenge 1 Submission:
- Screenshot of successful birthday lookup
- Show the URL, input, and result

### Challenge 2 Submission:
- Screenshot of successful owner lookup
- Show all cat record fields being displayed

### Challenge 3 Submission:
- Screenshot showing SQL injection payload in the form
- Screenshot showing all records returned from the injection
- Demonstrate on both birthday and owner forms

---

## VII. Additional Learning Resources

### SQL Injection Resources:
- OWASP SQL Injection: https://owasp.org/www-community/attacks/SQL_Injection
- PortSwigger SQL Injection: https://portswigger.net/web-security/sql-injection
- W3Schools SQL Injection: https://www.w3schools.com/sql/sql_injection.asp

### PHP MySQL Resources:
- PHP MySQLi Tutorial: https://www.php.net/manual/en/book.mysqli.php
- Prepared Statements: https://www.php.net/manual/en/mysqli.quickstart.prepared-statements.php
- PDO Tutorial: https://www.php.net/manual/en/book.pdo.php

### Security Best Practices:
- Always use prepared statements
- Never trust user input
- Implement input validation
- Use principle of least privilege (dedicated DB users)
- Keep error messages generic (don't reveal DB structure)
- Implement rate limiting on forms
- Use HTTPS for production applications
