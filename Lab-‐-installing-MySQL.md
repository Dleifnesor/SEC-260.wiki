# MySQL Installation and Basic Operations - Rocky Linux

This guide covers installing MySQL/MariaDB on Rocky Linux (LAMP Stack) and performing basic database operations including creating databases, tables, and managing records.

---

## I. Installing MySQL on an Apache PHP Server (LAMP Stack)

### Prerequisites

1. Use your VM from the PHP Shell Lab (or any Rocky Linux VM with Apache installed)
2. Ensure your server has an IP address and Internet connectivity
3. If you previously installed PHP, you may also need the php-mysql package:
   ```bash
   dnf install php-mysql
   ```

### Step 1: Install MariaDB

MariaDB is a community-developed fork of MySQL and is the default MySQL-compatible database for Rocky Linux.

Install MariaDB server and client:
```bash
sudo dnf install mariadb-server mariadb
```

**What's being installed:**
- `mariadb-server` - The database server
- `mariadb` - The command-line client tools

### Step 2: Start the MariaDB Service

Start the service:
```bash
sudo systemctl start mariadb
```

Set MariaDB to start automatically on server boot:
```bash
sudo systemctl enable mariadb.service
```

Verify the service is running:
```bash
sudo systemctl status mariadb
```

### Step 3: Secure the MariaDB Installation

Run the security configuration script:
```bash
sudo mysql_secure_installation
```

You'll be prompted with several questions:

1. **Enter current password for root:** Press `Enter` (no password is set yet)
2. **Switch to unix_socket authentication:** Type `n` and press Enter
3. **Change the root password?** Type `Y` and press Enter
4. **New password:** Enter a strong password and remember it!
5. **Re-enter new password:** Confirm your password
6. **Remove anonymous users?** Type `Y` and press Enter
7. **Disallow root login remotely?** Type `Y` and press Enter
8. **Remove test database?** Type `Y` and press Enter
9. **Reload privilege tables now?** Type `Y` and press Enter

**Security Best Practice:** Always respond "Y" to these prompts to secure your MySQL installation.

### Step 4: Configure MySQL Support for PHP

Install PHP with MySQL support:
```bash
sudo dnf install php php-mysql
```

**If you get "No match for argument: php-mysql" error:**

You need to enable the PHP module first and then install the MySQL extension:

```bash
# Check available PHP versions
dnf module list php

# Enable PHP 8.1 or higher (adjust version as needed)
sudo dnf module enable php:8.1 -y

# Install PHP and MySQL support
sudo dnf install php php-mysqlnd -y
```

**Note:** Use `php-mysqlnd` (MySQL Native Driver) instead of `php-mysql` on newer systems.

**Alternative if still having issues:**
```bash
# Reset PHP module
sudo dnf module reset php -y

# Enable PHP 8.2
sudo dnf module enable php:8.2 -y

# Install PHP packages
sudo dnf install php php-mysqlnd php-cli php-common -y
```

When prompted, type `Y` to install.

**What this does:**
- Installs PHP if not already present
- Installs the `php-mysqlnd` extension that allows PHP to communicate with MySQL/MariaDB

### Step 5: Restart Apache

Restart Apache to load the new PHP MySQL extension:
```bash
sudo systemctl restart httpd.service
```

### Step 6: Test PHP Processing on Apache

Create a new PHP info file to verify PHP and MySQL are working:
```bash
sudo vim /var/www/html/info.php
```

When the file opens, type in the following code:
```php
<?php
phpinfo();
?>
```

Save and close the file:
- Press `Esc`
- Type `:wq!`
- Press `Enter`

**Alternative using nano:**
```bash
sudo nano /var/www/html/info.php
```
Save with `Ctrl+X`, then `Y`, then `Enter`

### Step 7: Verify the Installation

Open a web browser and navigate to:
```
http://your-server-ip-address/info.php
```

You should see a PHP information page displaying all PHP configuration details, including MySQL/MariaDB support.

**Look for these sections to confirm MySQL is working:**
- Search for "mysql" or "mysqli" in the page
- You should see the MySQL/MySQLi sections showing the extension is loaded

### Step 8: Submit Screenshot

**Take a screenshot showing:**
- The URL bar with `http://your-server-ip/info.php`
- The PHP info page displaying
- MySQL/MySQLi sections visible (scroll down if needed)

### Step 9: Secure Your Server (Important!)

After verifying everything works, **remove or secure the info.php file** as it exposes sensitive system information:

Option 1 - Delete it:
```bash
sudo rm /var/www/html/info.php
```

Option 2 - Restrict access:
```bash
sudo chmod 600 /var/www/html/info.php
```

---

## II. Alternative: Installing MySQL Community Server (Optional)

If you prefer MySQL Community Server instead of MariaDB, follow these steps:

### Step 1: Update System Packages

Before installing MySQL, ensure your system is up to date:
```bash
sudo dnf update -y
```

### Step 2: Install MySQL Server

Rocky Linux uses MariaDB by default, but we'll install MySQL from the official repository.

First, add the MySQL repository:
```bash
sudo dnf install -y https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm
```

Install MySQL Server:
```bash
sudo dnf install -y mysql-community-server
```

### Step 3: Start and Enable MySQL Service

Start the MySQL service:
```bash
sudo systemctl start mysqld
```

Enable MySQL to start on boot:
```bash
sudo systemctl enable mysqld
```

Check the status to ensure it's running:
```bash
sudo systemctl status mysqld
```

### Step 4: Secure MySQL Installation

During installation, MySQL generates a temporary root password. Find it with:
```bash
sudo grep 'temporary password' /var/log/mysqld.log
```

The output will look like:
```
[Note] A temporary password is generated for root@localhost: Gt7xK#pq9vW!
```

Run the security script:
```bash
sudo mysql_secure_installation
```

You'll be prompted to:
1. Enter the temporary password
2. Set a new root password (must meet complexity requirements: uppercase, lowercase, numbers, special characters, min 8 chars)
3. Remove anonymous users (Yes)
4. Disallow root login remotely (Yes)
5. Remove test database (Yes)
6. Reload privilege tables (Yes)

### Step 5: Configure Firewall (if needed)

If you need to access MySQL from other machines:
```bash
sudo firewall-cmd --permanent --add-service=mysql
sudo firewall-cmd --reload
```

### Step 6: Verify Installation

Log into MySQL:
```bash
mysql -u root -p
```

Enter your root password when prompted.

---

## III. Basic MySQL Operations

### Logging into MySQL Server

From the command line:
```bash
mysql -u root -p
```

You'll see the MySQL prompt:
```
mysql>
```

### Showing Existing Databases

Use a `SHOW DATABASES` statement:
```sql
mysql> SHOW DATABASES;
```

Expected output:
```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.00 sec)
```

### Creating a New Database

Use a `CREATE DATABASE` statement:
```sql
mysql> CREATE DATABASE pets;
```

Expected output:
```
Query OK, 1 row affected (0.01 sec)
```

Verify the database was created:
```sql
mysql> SHOW DATABASES;
```

Expected output:
```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| pets               |
| sys                |
+--------------------+
5 rows in set (0.00 sec)
```

### Creating a Table Inside a Database

First, select the database you want to work with using a `USE` statement:
```sql
mysql> USE pets;
```

Expected output:
```
Database changed
```

Create a table with a `CREATE TABLE` statement:
```sql
CREATE TABLE cats
(
  id              INT unsigned NOT NULL AUTO_INCREMENT, # Unique ID for the record
  name            VARCHAR(150) NOT NULL,                # Name of the cat
  owner           VARCHAR(150) NOT NULL,                # Owner of the cat
  birth           DATE NOT NULL,                        # Birthday of the cat
  PRIMARY KEY     (id)                                  # Make the id the primary key
);
```

**Understanding the Table Structure:**
- `id` - Auto-incrementing unique identifier (primary key)
- `name` - Cat's name (up to 150 characters)
- `owner` - Owner's name (up to 150 characters)
- `birth` - Cat's birthday (DATE format: YYYY-MM-DD)
- Lines starting with `#` are comments

### Verifying Table Creation

Show all tables in the current database:
```sql
mysql> SHOW TABLES;
```

Expected output:
```
+----------------+
| Tables_in_pets |
+----------------+
| cats           |
+----------------+
1 row in set (0.00 sec)
```

View the table structure with `DESCRIBE`:
```sql
mysql> DESCRIBE cats;
```

Expected output:
```
+-------+------------------+------+-----+---------+----------------+
| Field | Type             | Null | Key | Default | Extra          |
+-------+------------------+------+-----+---------+----------------+
| id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| name  | varchar(150)     | NO   |     | NULL    |                |
| owner | varchar(150)     | NO   |     | NULL    |                |
| birth | date             | NO   |     | NULL    |                |
+-------+------------------+------+-----+---------+----------------+
4 rows in set (0.00 sec)
```

### Adding Records to a Table

Use an `INSERT INTO...VALUES` statement:
```sql
INSERT INTO cats ( name, owner, birth) VALUES
  ( 'Siggy', 'Harold', '2018-01-05' ),
  ( 'Freya', 'Gutenberg', '2017-11-10' ),
  ( 'Patches', 'Charlie', '2015-05-15' );
```

Expected output:
```
Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0
```

**Date Format:** Always use 'YYYY-MM-DD' format for dates

### Retrieving Records from a Table

Use a `SELECT` statement to query data. The `*` selects all columns:
```sql
mysql> SELECT * FROM cats;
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
3 rows in set (0.00 sec)
```

### Selecting Specific Columns and Rows

Use the `WHERE` clause to filter results:
```sql
mysql> SELECT name FROM cats WHERE owner = 'Charlie';
```

Expected output:
```
+---------+
| name    |
+---------+
| Patches |
+---------+
1 row in set (0.00 sec)
```

**Other WHERE Examples:**
```sql
-- Select cats born after 2016
SELECT * FROM cats WHERE birth > '2016-01-01';

-- Select cats with names starting with 'S'
SELECT * FROM cats WHERE name LIKE 'S%';

-- Select multiple columns with conditions
SELECT name, birth FROM cats WHERE owner = 'Harold';
```

### Deleting a Record from a Table

Use a `DELETE` statement with a `WHERE` clause:
```sql
mysql> DELETE FROM cats WHERE name='Freya';
```

Expected output:
```
Query OK, 1 row affected (0.05 sec)
```

Verify the deletion:
```sql
mysql> SELECT * FROM cats;
```

Expected output:
```
+----+---------+---------+------------+
| id | name    | owner   | birth      |
+----+---------+---------+------------+
|  1 | Siggy   | Harold  | 2018-01-05 |
|  3 | Patches | Charlie | 2015-05-15 |
+----+---------+---------+------------+
2 rows in set (0.00 sec)
```

**⚠️ WARNING:** Always use a WHERE clause with DELETE, or you'll delete ALL records!

### Adding a Column to a Table

Use `ALTER TABLE...ADD` to add a new column:
```sql
mysql> ALTER TABLE cats ADD gender CHAR(1) AFTER name;
```

Expected output:
```
Query OK, 0 rows affected (0.24 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

The `AFTER name` clause specifies where to insert the new column.

Verify with `DESCRIBE`:
```sql
mysql> DESCRIBE cats;
```

Expected output:
```
+--------+------------------+------+-----+---------+----------------+
| Field  | Type             | Null | Key | Default | Extra          |
+--------+------------------+------+-----+---------+----------------+
| id     | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| name   | varchar(150)     | NO   |     | NULL    |                |
| gender | char(1)          | YES  |     | NULL    |                |
| owner  | varchar(150)     | NO   |     | NULL    |                |
| birth  | date             | NO   |     | NULL    |                |
+--------+------------------+------+-----+---------+----------------+
5 rows in set (0.00 sec)
```

### Viewing Table Creation Statement

Use `SHOW CREATE TABLE` for detailed table information:
```sql
mysql> SHOW CREATE TABLE cats\G
```

Expected output:
```
*************************** 1. row ***************************
       Table: cats
Create Table: CREATE TABLE `cats` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(150) NOT NULL,
  `gender` char(1) DEFAULT NULL,
  `owner` varchar(150) NOT NULL,
  `birth` date NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=latin1
1 row in set (0.00 sec)
```

**Note:** The `\G` formats output vertically instead of horizontally

### Deleting a Column from a Table

Use `ALTER TABLE...DROP` to remove a column:
```sql
mysql> ALTER TABLE cats DROP gender;
```

Expected output:
```
Query OK, 0 rows affected (0.19 sec)
Records: 0  Duplicates: 0  Warnings: 0
```

Verify the column is removed:
```sql
mysql> DESCRIBE cats;
```

Expected output:
```
+-------+------------------+------+-----+---------+----------------+
| Field | Type             | Null | Key | Default | Extra          |
+-------+------------------+------+-----+---------+----------------+
| id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| name  | varchar(150)     | NO   |     | NULL    |                |
| owner | varchar(150)     | NO   |     | NULL    |                |
| birth | date             | NO   |     | NULL    |                |
+-------+------------------+------+-----+---------+----------------+
4 rows in set (0.00 sec)
```

---

## III. Additional Useful Commands

### Updating Records

Use `UPDATE` to modify existing records:
```sql
-- Change a cat's owner
UPDATE cats SET owner = 'Sarah' WHERE name = 'Siggy';

-- Update multiple columns
UPDATE cats SET owner = 'Mike', birth = '2018-02-01' WHERE id = 1;
```

### Exiting MySQL

To exit the MySQL prompt:
```sql
mysql> exit;
```
or
```sql
mysql> quit;
```
or press `Ctrl+D`

### Dropping (Deleting) a Database

**⚠️ WARNING:** This permanently deletes all data!
```sql
DROP DATABASE pets;
```

### Dropping (Deleting) a Table

```sql
DROP TABLE cats;
```

### Show Current Database

```sql
SELECT DATABASE();
```

### Show MySQL Version

```sql
SELECT VERSION();
```

---

## IV. Troubleshooting

### GPG Key Errors During Installation

If you see GPG key errors like "Public key for mysql-community-server is not installed", you need to import the MySQL GPG keys.

**Solution 1: Import the GPG Key Manually**
```bash
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2023
```

Then try the installation again:
```bash
sudo dnf install -y mysql-community-server
```

**Solution 2: Install with --nogpgcheck (Less Secure)**

If importing keys doesn't work, you can bypass GPG checking (not recommended for production):
```bash
sudo dnf install -y mysql-community-server --nogpgcheck
```

**Solution 3: Clean DNF Cache and Retry**
```bash
sudo dnf clean all
sudo dnf makecache
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022
sudo dnf install -y mysql-community-server
```

**Solution 4: Use the Correct Repository for Rocky 9**

If you're on Rocky Linux 9, ensure you're using the EL9 repository:
```bash
# Remove old repository
sudo dnf remove mysql80-community-release -y

# Install correct repository for Rocky 9
sudo dnf install -y https://dev.mysql.com/get/mysql80-community-release-el9-5.noarch.rpm

# Import GPG keys
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2023

# Install MySQL
sudo dnf install -y mysql-community-server
```

**Recommended: Just Use MariaDB Instead**

Since you're seeing these issues with MySQL Community Server, the easiest solution is to use MariaDB (which is MySQL-compatible and works identically):

```bash
# Install MariaDB instead
sudo dnf install mariadb-server mariadb -y

# Start and enable
sudo systemctl start mariadb
sudo systemctl enable mariadb

# Secure installation
sudo mysql_secure_installation
```

MariaDB is fully compatible with MySQL commands and works seamlessly with PHP applications. All the MySQL commands in this guide work identically with MariaDB.

### "No match for argument: php-mysql" Error

If you get this error when trying to install `php-mysql`:

**Solution 1: Use php-mysqlnd instead**
```bash
sudo dnf install php-mysqlnd -y
```

**Solution 2: Enable PHP module first**
```bash
# Check available PHP modules
dnf module list php

# Enable PHP (choose your version, e.g., 8.1 or 8.2)
sudo dnf module enable php:8.1 -y

# Install PHP with MySQL support
sudo dnf install php php-mysqlnd -y
```

**Solution 3: Reset and reinstall**
```bash
sudo dnf module reset php -y
sudo dnf module enable php:8.2 -y
sudo dnf install php php-mysqlnd php-cli php-common -y
sudo systemctl restart httpd
```

**Verify PHP MySQL extension is loaded:**
```bash
php -m | grep -i mysql
```

You should see output like:
```
mysqli
mysqlnd
pdo_mysql
```

### MySQL Won't Start

Check the error log:
```bash
sudo tail -50 /var/log/mysqld.log
```

Check service status:
```bash
sudo systemctl status mysqld
```

### Can't Connect to MySQL

Verify MySQL is running:
```bash
sudo systemctl status mysqld
```

Check if MySQL is listening:
```bash
sudo ss -tlnp | grep 3306
```

### Forgot Root Password

1. Stop MySQL:
```bash
sudo systemctl stop mysqld
```

2. Start MySQL in safe mode:
```bash
sudo mysqld_safe --skip-grant-tables &
```

3. Connect without password:
```bash
mysql -u root
```

4. Reset password:
```sql
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewPassword123!';
FLUSH PRIVILEGES;
exit;
```

5. Stop safe mode and restart normally:
```bash
sudo systemctl stop mysqld
sudo systemctl start mysqld
```

### Permission Denied Errors

Check SELinux status:
```bash
sudo getenforce
```

If needed, check SELinux denials:
```bash
sudo ausearch -m avc -ts recent
```

---

## V. Assignment Submission Requirements

**SUBMIT Screenshots of:**

1. `SELECT * FROM cats;` - showing all records in the cats table
2. `DESCRIBE cats;` - showing the table structure

**Screenshot Tips:**
- Ensure the MySQL prompt (`mysql>`) is visible
- Show the complete command and its output
- Include the timestamp if possible
- Make sure the text is readable

**Example Screenshot Content:**
```
mysql> SELECT * FROM cats;
+----+---------+---------+------------+
| id | name    | owner   | birth      |
+----+---------+---------+------------+
|  1 | Siggy   | Harold  | 2018-01-05 |
|  3 | Patches | Charlie | 2015-05-15 |
+----+---------+---------+------------+
2 rows in set (0.00 sec)

mysql> DESCRIBE cats;
+-------+------------------+------+-----+---------+----------------+
| Field | Type             | Null | Key | Default | Extra          |
+-------+------------------+------+-----+---------+----------------+
| id    | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| name  | varchar(150)     | NO   |     | NULL    |                |
| owner | varchar(150)     | NO   |     | NULL    |                |
| birth | date             | NO   |     | NULL    |                |
+-------+------------------+------+-----+---------+----------------+
4 rows in set (0.00 sec)
```

---

## VI. Quick Reference

### Common MySQL Commands

| Command | Description |
|---------|-------------|
| `SHOW DATABASES;` | List all databases |
| `CREATE DATABASE name;` | Create a new database |
| `USE database;` | Select a database |
| `SHOW TABLES;` | List tables in current database |
| `DESCRIBE table;` | Show table structure |
| `SELECT * FROM table;` | Show all records |
| `INSERT INTO table VALUES();` | Add new record |
| `UPDATE table SET col=val WHERE condition;` | Update records |
| `DELETE FROM table WHERE condition;` | Delete records |
| `DROP TABLE table;` | Delete a table |
| `DROP DATABASE database;` | Delete a database |
| `exit;` or `quit;` | Exit MySQL prompt |

### Common Data Types

| Type | Description | Example |
|------|-------------|---------|
| `INT` | Integer number | `42` |
| `VARCHAR(n)` | Variable-length string | `'Hello'` |
| `CHAR(n)` | Fixed-length string | `'M'` |
| `DATE` | Date value | `'2024-12-01'` |
| `DATETIME` | Date and time | `'2024-12-01 14:30:00'` |
| `DECIMAL(p,s)` | Decimal number | `19.99` |
| `TEXT` | Long text | Long descriptions |
| `BOOLEAN` | True/False | `TRUE` or `FALSE` |

---

## VII. Additional Resources

- **MySQL Documentation:** https://dev.mysql.com/doc/
- **SQL Tutorial:** https://www.w3schools.com/sql/
- **MySQL Data Types:** https://dev.mysql.com/doc/refman/8.0/en/data-types.html
- **MySQL Functions:** https://dev.mysql.com/doc/refman/8.0/en/built-in-function-reference.html
