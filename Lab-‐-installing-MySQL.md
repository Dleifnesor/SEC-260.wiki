# MySQL Installation and Basic Operations - Rocky Linux

This guide covers installing MySQL on Rocky Linux and performing basic database operations including creating databases, tables, and managing records.

---

## I. MySQL Installation on Rocky Linux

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

## II. Basic MySQL Operations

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
