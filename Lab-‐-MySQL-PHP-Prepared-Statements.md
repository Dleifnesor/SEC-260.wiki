# MySQL PHP Prepared Statements - Security Lab

This lab demonstrates how to protect against SQL injection attacks by implementing prepared statements in PHP. You'll create a secure version of the birthday lookup form and test it against SQL injection attempts.

---

## Lab Preparation

### Prerequisites

1. **Set up MySQL and PHP Server from last week**
   - Ensure Apache (httpd) is running
   - Ensure MariaDB is running
   - Verify PHP is installed with MySQL support

2. **Verify Services are Running**
   ```bash
   sudo systemctl status httpd
   sudo systemctl status mariadb
   ```

3. **Make sure pets database is loaded**
   ```bash
   mysql -u webuser -p
   ```
   
   ```sql
   USE pets;
   SELECT * FROM cats;
   ```
   
   You should see your cat records. If not, reload the data:
   ```sql
   INSERT INTO cats (name, owner, birth) VALUES
     ('Siggy', 'Harold', '2018-01-05'),
     ('Freya', 'Gutenberg', '2017-11-10'),
     ('Patches', 'Charlie', '2015-05-15');
   ```
   
   Exit MySQL:
   ```sql
   exit;
   ```

---

## I. Connect to MySQL and the pets Database

### Step 1: Verify Database Connection

Test your web user credentials:
```bash
mysql -u webuser -p
```

Verify access to pets database:
```sql
SHOW DATABASES;
USE pets;
SHOW TABLES;
SELECT * FROM cats;
```

Expected output:
```
+----+---------+------------+------------+
| id | name    | owner      | birth      |
+----+---------+------------+------------+
|  1 | Siggy   | Harold     | 2018-01-05 |
|  2 | Freya   | Gutenberg  | 2017-11-10 |
|  3 | Patches | Charlie    | 2015-05-15 |
+----+---------+------------+------------+
```

Exit MySQL:
```sql
exit;
```

---

## II. Create a PHP Script with Prepared Statements

### Understanding Prepared Statements

**What are prepared statements?**
Prepared statements separate SQL code from data, preventing SQL injection attacks. Instead of concatenating user input directly into queries, you use placeholders that are safely bound to parameters.

**Vulnerable code (DO NOT USE):**
```php
$query = "SELECT * FROM cats WHERE name='" . $name . "'";
```

**Secure code with prepared statements:**
```php
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE name = ?");
$stmt->bind_param("s", $name);
```

### Step 1: Copy the HTML Form

Create a secure version of the birthday HTML form:
```bash
sudo cp /var/www/html/birthday.html /var/www/html/birthday-sec.html
```

### Step 2: Update the HTML Form

Edit the new HTML file to point to the secure PHP script:
```bash
sudo nano /var/www/html/birthday-sec.html
```

Update the form action:
```html
<html>
<body>
<form action="birthday-sec.php" method="post">
Look up your cat's birthday (Secure Version)! </br>
Cats Name: <input type="text" name="name"></br>
<input type="Submit">
</form>
</body>
</html>
```

**Key change:**
- Changed `action="birthday.php"` to `action="birthday-sec.php"`
- Added "(Secure Version)" to the form text

Save and exit (`Ctrl+X`, then `Y`, then `Enter`)

### Step 3: Create the Secure PHP Script

Create the new secure PHP script:
```bash
sudo nano /var/www/html/birthday-sec.php
```

Add the following secure code:
```php
<?php
// Database connection variables (same as before)
$username = "webuser";
$password = "WebPass123!";
$database = "pets";

// Get the cat's name from POST (same as before)
$name = $_POST['name'];

// Establish MySQL connection (same as before)
$mysqli = new mysqli('localhost', $username, $password, $database);

// Check connection
if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}

// === PREPARED STATEMENT SECTION (NEW) ===

// Step 1: Create the prepared statement with ? placeholder
$stmt = $mysqli->prepare("SELECT name, birth FROM cats WHERE name = ?");

// Step 2: Bind the parameter to the ? placeholder
// 's' means the parameter is a string type
// $name is the variable containing the user's input
$stmt->bind_param('s', $name);

// Step 3: Execute the prepared statement
$stmt->execute();

// Step 4: Bind the result columns to variables
// These variables will hold the query results
$stmt->bind_result($result_name, $birth);

// Step 5: Store the result so we can check row count
$stmt->store_result();

// Step 6: Check if any rows were returned
if ($stmt->num_rows > 0) {
    // Step 7: Fetch the results in a while loop
    while ($stmt->fetch()) {
        // Step 8: Echo the results
        echo $result_name . "'s birthday is " . $birth . "</br>";
    }
} else {
    // Step 9: Handle no results (including SQL injection attempts!)
    echo 'No Results';
}

// Close the statement and connection
$stmt->close();
$mysqli->close();
?>
```

Save and exit (`Ctrl+X`, then `Y`, then `Enter`)

### Understanding Each Step of Prepared Statements

Let's break down what each step does:

**Step 1: Create the prepared statement**
```php
$stmt = $mysqli->prepare("SELECT name, birth FROM cats WHERE name = ?");
```
- The `?` is a placeholder for user input
- MySQL compiles this query template separately from the data

**Step 2: Bind the parameter**
```php
$stmt->bind_param('s', $name);
```
- `'s'` indicates the parameter type (string)
- `$name` is the variable to bind
- **Parameter types:**
  - `'s'` = string
  - `'i'` = integer
  - `'d'` = double (float)
  - `'b'` = blob (binary)

**Step 3: Execute the statement**
```php
$stmt->execute();
```
- Runs the query with the bound parameters
- User input is treated as data, not SQL code

**Step 4: Bind result variables**
```php
$stmt->bind_result($result_name, $birth);
```
- Creates variables to hold the query results
- Must match the columns in your SELECT statement
- `$result_name` will contain the name column
- `$birth` will contain the birth column

**Step 5: Store the result**
```php
$stmt->store_result();
```
- Stores the complete result set
- Allows us to check `num_rows` to see if we got results

**Step 6: Check row count**
```php
if ($stmt->num_rows > 0) {
```
- Checks if any rows were returned
- Returns 0 if no matches found (including SQL injection attempts)

**Step 7: Fetch results**
```php
while ($stmt->fetch()) {
```
- Fetches each row one at a time
- Populates the variables from `bind_result()`

**Step 8: Display results**
```php
echo $result_name . "'s birthday is " . $birth . "</br>";
```
- Uses the bound result variables
- Notice we use `$result_name` (from bind_result), not `$name` (user input)

**Step 9: Handle no results**
```php
else {
    echo 'No Results';
}
```
- Displays when no matches found
- This will also trigger for SQL injection attempts!

### Step 4: Set Proper Permissions

```bash
sudo chmod 644 /var/www/html/birthday-sec.html
sudo chmod 644 /var/www/html/birthday-sec.php
sudo chown apache:apache /var/www/html/birthday-sec.*
```

### Step 5: Test the Secure Script

1. Open a web browser
2. Navigate to: `http://your-rocky-ip/birthday-sec.html`
3. Enter "Siggy" in the form
4. Click Submit
5. You should see: `Siggy's birthday is 2018-01-05`

**Test with other names:**
- "Freya" should return: `Freya's birthday is 2017-11-10`
- "Patches" should return: `Patches's birthday is 2015-05-15`
- "NonExistent" should return: `No Results`

---

## III. Submit Screenshot of PHP File and Successful Web Result

### What to Capture

**Screenshot 1: The PHP Source Code**

Show the complete `birthday-sec.php` file:
```bash
sudo cat /var/www/html/birthday-sec.php
```

Or view in nano/vim and take a screenshot showing:
- The prepared statement creation
- The bind_param line
- The execute line
- The bind_result line
- The complete logic

**Screenshot 2: Successful Web Result**

Show a successful lookup:
1. Navigate to `http://your-rocky-ip/birthday-sec.html`
2. Enter a valid cat name (e.g., "Siggy")
3. Submit the form
4. Take a screenshot showing:
   - The URL bar with `birthday-sec.php`
   - The successful result displaying the birthday

---

## IV. Submit Screenshot of SQL Injection Attempt & Web Results

### Testing SQL Injection Protection

Now we'll test that the prepared statement successfully blocks SQL injection attacks.

### SQL Injection Test 1: Basic OR Attack

1. Navigate to: `http://your-rocky-ip/birthday-sec.html`
2. In the cat's name field, enter:
   ```
   ' OR '1'='1
   ```
3. Click Submit

**Expected Result: No Results**
- The vulnerable version would return ALL cats
- The secure version returns "No Results"
- The SQL injection is treated as literal text, not code

**Why it's blocked:**
The prepared statement sends the query like this:
```sql
SELECT name, birth FROM cats WHERE name = "' OR '1'='1"
```
It searches for a cat literally named `' OR '1'='1` (which doesn't exist), instead of executing the malicious SQL.

### SQL Injection Test 2: UNION Attack

1. Navigate to: `http://your-rocky-ip/birthday-sec.html`
2. In the cat's name field, enter:
   ```
   ' UNION SELECT name, owner FROM cats --
   ```
3. Click Submit

**Expected Result: No Results**

### SQL Injection Test 3: Comment Attack

1. Navigate to: `http://your-rocky-ip/birthday-sec.html`
2. In the cat's name field, enter:
   ```
   ' OR 1=1 --
   ```
3. Click Submit

**Expected Result: No Results**

### SQL Injection Test 4: Always True Condition

1. Navigate to: `http://your-rocky-ip/birthday-sec.html`
2. In the cat's name field, enter:
   ```
   anything' OR 'x'='x
   ```
3. Click Submit

**Expected Result: No Results**

### Screenshots to Submit

**Screenshot 3: SQL Injection Attempt**

Take a screenshot showing:
1. The URL bar with `birthday-sec.html` or `birthday-sec.php`
2. The input field containing the SQL injection payload: `' OR '1'='1`
3. The result showing "No Results"

**Screenshot 4: Comparison with Vulnerable Version (Optional)**

For extra credit, show the difference:
1. Test the same SQL injection on the old `birthday.php` (vulnerable version)
2. Show it returns ALL cats
3. Then test on `birthday-sec.php` (secure version)
4. Show it returns "No Results"

This demonstrates the security improvement!

---

## V. Additional Prepared Statement Examples

### Example 1: Multiple Parameters

If you need to bind multiple parameters:

```php
<?php
$username = "webuser";
$password = "WebPass123!";
$database = "pets";

$name = $_POST['name'];
$owner = $_POST['owner'];

$mysqli = new mysqli('localhost', $username, $password, $database);

// Prepare statement with multiple ? placeholders
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE name = ? AND owner = ?");

// Bind multiple parameters - 'ss' means two strings
$stmt->bind_param('ss', $name, $owner);

$stmt->execute();
$stmt->bind_result($id, $result_name, $result_owner, $birth);
$stmt->store_result();

if ($stmt->num_rows > 0) {
    while ($stmt->fetch()) {
        echo "Cat: " . $result_name . ", Owner: " . $result_owner . ", Birthday: " . $birth . "</br>";
    }
} else {
    echo 'No Results';
}

$stmt->close();
$mysqli->close();
?>
```

### Example 2: Different Data Types

Binding different parameter types:

```php
// Prepare statement with integer and string parameters
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE id = ? AND name = ?");

// 'is' means integer then string
$stmt->bind_param('is', $cat_id, $cat_name);
```

**Parameter type reference:**
- `'s'` - String
- `'i'` - Integer
- `'d'` - Double (decimal/float)
- `'b'` - Blob (binary data)

**Multiple parameters:**
- `'ss'` - Two strings
- `'si'` - String then integer
- `'ssi'` - Two strings then integer
- `'iii'` - Three integers

### Example 3: Secure Owner Lookup

Create a secure version of the owner lookup:

```bash
sudo nano /var/www/html/owner-sec.php
```

```php
<?php
$username = "webuser";
$password = "WebPass123!";
$database = "pets";

$owner = $_POST['owner'];

$mysqli = new mysqli('localhost', $username, $password, $database);

if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}

// Prepared statement for owner lookup
$stmt = $mysqli->prepare("SELECT id, name, owner, birth FROM cats WHERE owner = ?");
$stmt->bind_param('s', $owner);
$stmt->execute();

// Bind all result columns
$stmt->bind_result($id, $name, $result_owner, $birth);
$stmt->store_result();

if ($stmt->num_rows > 0) {
    while ($stmt->fetch()) {
        echo "Cat ID: " . $id . "</br>";
        echo "Name: " . $name . "</br>";
        echo "Owner: " . $result_owner . "</br>";
        echo "Birthday: " . $birth . "</br>";
        echo "</br>";
    }
} else {
    echo 'No Results';
}

$stmt->close();
$mysqli->close();
?>
```

---

## VI. Why Prepared Statements Work

### The Security Mechanism

**Traditional vulnerable query:**
```php
$query = "SELECT * FROM cats WHERE name='" . $name . "'";
```

When user enters: `' OR '1'='1`

The query becomes:
```sql
SELECT * FROM cats WHERE name='' OR '1'='1'
```
This executes as SQL code and returns all records.

**Prepared statement:**
```php
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE name = ?");
$stmt->bind_param('s', $name);
```

When user enters: `' OR '1'='1`

The database receives:
1. The SQL template: `SELECT * FROM cats WHERE name = ?`
2. The parameter value: `' OR '1'='1` (as a string literal)

The database searches for a cat literally named `' OR '1'='1`, which doesn't exist, so it returns no results.

### Key Security Features

1. **Separation of Code and Data**
   - SQL structure is defined separately from user input
   - User input cannot alter the query structure

2. **Type Safety**
   - Parameters are bound with specific types
   - Database enforces type checking

3. **Automatic Escaping**
   - Special characters are automatically escaped
   - No manual sanitization needed

4. **Performance Benefits**
   - Query is compiled once and reused
   - Faster for repeated queries

---

## VII. Common Mistakes and How to Avoid Them

### Mistake 1: Wrong Number of bind_param Parameters

**Wrong:**
```php
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE name = ? AND owner = ?");
$stmt->bind_param('s', $name);  // Only binding one parameter!
```

**Correct:**
```php
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE name = ? AND owner = ?");
$stmt->bind_param('ss', $name, $owner);  // Bind both parameters
```

### Mistake 2: Wrong Number of bind_result Variables

**Wrong:**
```php
$stmt = $mysqli->prepare("SELECT id, name, owner, birth FROM cats WHERE name = ?");
$stmt->bind_result($name, $birth);  // Only 2 variables for 4 columns!
```

**Correct:**
```php
$stmt = $mysqli->prepare("SELECT id, name, owner, birth FROM cats WHERE name = ?");
$stmt->bind_result($id, $name, $owner, $birth);  // Match all columns
```

### Mistake 3: Using User Input Variable in Results

**Wrong:**
```php
$name = $_POST['name'];
$stmt->bind_result($name, $birth);  // Overwrites $name from POST!
echo $name;  // This is now from database, not user input
```

**Correct:**
```php
$name = $_POST['name'];
$stmt->bind_result($result_name, $birth);  // Use different variable name
echo $result_name;  // This is the result from database
```

### Mistake 4: Forgetting store_result()

**Wrong:**
```php
$stmt->execute();
$stmt->bind_result($name, $birth);
if ($stmt->num_rows > 0) {  // This won't work without store_result()!
```

**Correct:**
```php
$stmt->execute();
$stmt->bind_result($name, $birth);
$stmt->store_result();  // MUST call this before checking num_rows
if ($stmt->num_rows > 0) {
```

### Mistake 5: Wrong Parameter Type

**Wrong:**
```php
$id = $_POST['id'];  // This is a string from POST
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE id = ?");
$stmt->bind_param('s', $id);  // Using 's' for an integer column!
```

**Correct:**
```php
$id = (int)$_POST['id'];  // Cast to integer
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE id = ?");
$stmt->bind_param('i', $id);  // Use 'i' for integer
```

---

## VIII. Troubleshooting

### Error: "Call to a member function bind_param() on boolean"

**Cause:** The prepare() statement failed

**Solution:** Check for SQL syntax errors
```php
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE name = ?");
if ($stmt === false) {
    die("Prepare failed: " . $mysqli->error);
}
```

### Error: "Number of variables doesn't match number of parameters"

**Cause:** Mismatch between ? placeholders and bind_param arguments

**Solution:** Count your placeholders and parameters
```php
// Two ? placeholders
$stmt = $mysqli->prepare("SELECT * FROM cats WHERE name = ? AND owner = ?");
// Must have 'ss' and two variables
$stmt->bind_param('ss', $name, $owner);
```

### Error: "Commands out of sync"

**Cause:** Forgot to call store_result()

**Solution:** Add store_result() after bind_result()
```php
$stmt->bind_result($name, $birth);
$stmt->store_result();  // Add this line
```

### Still Showing All Results on SQL Injection

**Cause:** You're testing the wrong file (old vulnerable version)

**Solution:** Make sure you're testing birthday-sec.php, not birthday.php
- Check the URL bar
- Verify the form action in birthday-sec.html

---

## IX. Submission Checklist

### Required Screenshots

- [ ] Screenshot 1: Complete source code of `birthday-sec.php` showing prepared statements
- [ ] Screenshot 2: Successful cat birthday lookup using secure form
- [ ] Screenshot 3: SQL injection attempt (`' OR '1'='1`) showing "No Results"
- [ ] Screenshot 4: URL bar visible showing `birthday-sec.php` in all tests

### Verification Steps

Before submitting, verify:
- [ ] The secure script works for valid cat names
- [ ] The secure script returns "No Results" for invalid names
- [ ] The secure script returns "No Results" for SQL injection attempts
- [ ] The old vulnerable script still shows ALL cats for SQL injection (demonstrates the difference)

---

## X. Key Takeaways

### Security Benefits

1. **Complete SQL Injection Protection**
   - User input cannot modify query structure
   - All malicious payloads treated as literal strings

2. **Best Practice**
   - Industry standard for secure database queries
   - Required by security standards (OWASP, PCI DSS)

3. **No Performance Cost**
   - Actually faster for repeated queries
   - No overhead for security

### When to Use Prepared Statements

**Always use prepared statements when:**
- Accepting any user input in queries
- Building dynamic WHERE clauses
- Performing INSERT, UPDATE, or DELETE operations
- Working with sensitive data

**The golden rule:** If user input touches your SQL query in any way, use prepared statements!

---

## XI. Additional Resources

### PHP MySQLi Prepared Statements Documentation
- https://www.php.net/manual/en/mysqli.quickstart.prepared-statements.php
- https://www.php.net/manual/en/mysqli-stmt.bind-param.php
- https://www.php.net/manual/en/mysqli-stmt.bind-result.php

### OWASP SQL Injection Prevention
- https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

### Security Testing Resources
- https://owasp.org/www-community/attacks/SQL_Injection
- https://portswigger.net/web-security/sql-injection
