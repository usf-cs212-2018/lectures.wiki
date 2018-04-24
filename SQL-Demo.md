## Introduction

This is the script used to help you familiariize yourself with SQL and demonstrate some of its functionalities. The tables we will be building and using in this example are similar to:

| userid | name |
|:------:|:-----|
| 1 | Cathy |
| 2 | Alice |
| 3 | Emily |
| 4 | Billy |
| 5 | David |

| id | area | number | description | userid |
|:--:|:----:|:------:|:------------|:-------|
| 1 | 555 | 111-1111 | Work | 1 |
| 2 | 555 | 222-2222 | Cell | 1 |
| 3 | 555 | 333-3333 | Home | 2 |
| 4 | 555 | 444-4444 | Home | 4 |
| 5 | 555 | 555-5555 | Cell | 5 |

The exact tables will depend on which point you are at in the demo script. Refer to the lecture on SQL and JDBC for more information on what each command means.

## Getting Started

First, everyone has been assigned a specific `mysql` account to use for this course. You can lookup your account [on Canvas](https://usfca.instructure.com/courses/1575500/pages/mysql-accounts). The username and password are initially the same.

:link: [MySQL Accounts](<https://usfca.instructure.com/courses/1575500/pages/mysql-accounts>)

Next, `ssh` in to one of the CS lab computers and run `mysql`. Remember to use the command `rusers -a` to determine which lab computers are free after you log on to `stargate`:

```
ssh [username]@stargate.cs.usfca.edu
ssh [username]@[computer].cs.usfca.edu
mysql -h sql.cs.usfca.edu -u [user##] -D [user##] -p
```

Replace `[username]` (including the `[` and `]` square brackets) with your MyUSF username, `[computer]` with one of the lab computer names, like `g1201` or `hrn23501`, and `[user##]` with your assigned MySQL username.

The `-h` flag indicates the next value is the MySQL server hostname, the `-u` flag indicates the next value is the MySQL username, the `-D` flag indicates the database to use (will always be the same as your MySQL username), and `-p` indicates MySQL should prompt you for a password. Note that for `-h`, you can also use `sql` instead of the full `sql.cs.usfca.edu` since you're already logged onto the CS network.

When prompted, enter your MySQl password. It will be default to the same as the username, but you should change this after logging in for the first time. You can do this using the following command:

```sql
SET PASSWORD = PASSWORD('newpass');
```

Replace `newpass` with your new password. If you forget this password, you must ask CS Support to reset your account. You only need to change the password after logging in for the first time.

## Creating Tables

Now, we can start creating our tables. Start by creating the `demo_users` table. Each user should have a unique id, which will be the primary key of the table. Copy/paste the following at the prompt:

```sql
CREATE TABLE demo_users (
id INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(15) NOT NULL );
```

You will see output similar to the snippet below. Notice that the `mysql>` text is the actual prompt, and the `->` symbol indicates a multi-line command and appears automatically after you press <kbd>Enter</kbd>. You will also get a status message after each command. In this case, we see that the query was okay. If there was an issue, you’ll see an error instead.

```sql
mysql> CREATE TABLE demo_users (
    -> id INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY,
    -> name VARCHAR(15) NOT NULL );
Query OK, 0 rows affected (0.17 sec)
```

Verify that the `demo_users` table was created correctly with the following command:

```sql
SHOW TABLES;
```

You should see output similar to:

```
+------------------+
| Tables_in_user01 |
+------------------+
| demo_users       |
+------------------+
```

For future commands, the prompt, command, and output will often be given all at once. When trying these commands yourself, make sure to only copy the command, not the `mysql>` prompt and the output after the `;` and newline!

We can see the columns in our table with this command:

```sql
mysql> DESCRIBE demo_users;
+-------+-------------+------+-----+---------+----------------+
| Field | Type        | Null | Key | Default | Extra          |
+-------+-------------+------+-----+---------+----------------+
| id    | int(11)     | NO   | PRI | NULL    | auto_increment |
| name  | varchar(15) | NO   |     | NULL    |                |
+-------+-------------+------+-----+---------+----------------+
```

We can insert multiple values into our table at once:

```sql
INSERT INTO demo_users (name) VALUES
('Cathy'), ('Alice'), ('Emily'), ('Billy'), ('David');
```

To see all of the rows you entered into your table, use the statement:

```sql
mysql> SELECT * FROM demo_users;
+----+-------+
| id | name  |
+----+-------+
|  1 | Cathy |
|  2 | Alice |
|  3 | Emily |
|  4 | Billy |
|  5 | David |
+----+-------+
```

To sort the rows, use the command:

```sql
mysql> SELECT * FROM demo_users ORDER BY name ASC;
+----+-------+
| id | name  |
+----+-------+
|  2 | Alice |
|  4 | Billy |
|  1 | Cathy |
|  5 | David |
|  3 | Emily |
+----+-------+
```

Use the `DESC` keyword if you want to sort in descending order instead.

Now, create the `demo_phones` table:

```sql
CREATE TABLE demo_phones (
id INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY, 
area CHAR(3) NOT NULL DEFAULT '555',
number CHAR(8) NOT NULL,
description VARCHAR(15),
userid INTEGER NOT NULL);
```

Make sure everything looks right:

```sql
mysql> DESCRIBE demo_phones;
+-------------+-------------+------+-----+---------+----------------+
| Field       | Type        | Null | Key | Default | Extra          |
+-------------+-------------+------+-----+---------+----------------+
| id          | int(11)     | NO   | PRI | NULL    | auto_increment |
| area        | char(3)     | NO   |     | 555     |                |
| number      | char(8)     | NO   |     | NULL    |                |
| description | varchar(15) | YES  |     | NULL    |                |
| userid      | int(11)     | NO   |     | NULL    |                |
+-------------+-------------+------+-----+---------+----------------+
```

Now, time to insert a row into this table:

```
INSERT INTO demo_phones
(area, number, description, userid) 
VALUES ('555', '111-1111', 'Work', 1);
```

When inserting, you can mix up the order of the columns:

```
INSERT INTO demo_phones
(userid, area, number, description) 
VALUES (1, '555', '222-2222', 'Cell');
```

When inserting, you can take advantage of the default value for area:

```
INSERT INTO demo_phones 
(number, description, userid) 
VALUES ('333-3333', 'Home', 2);
```

You can verify the default value did get set correctly by looking at only the last row:

```
mysql> SELECT * FROM demo_phones WHERE id=3;
+----+------+----------+-------------+--------+
| id | area | number   | description | userid |
+----+------+----------+-------------+--------+
|  3 | 555  | 333-3333 | Home        |      2 |
+----+------+----------+-------------+--------+
```

You can also insert a `NULL` into the `description` column:

```sql
INSERT INTO demo_phones
(area, number, description, userid) 
VALUES ('555', '444-4444', null, 4);
```

You can skip specifying the columns, but then you have to provide all columns (including ones that are `AUTO_INCREMENT`, may be `NULL`, or have default values):

```sql
INSERT INTO demo_phones
VALUES (5, '555', '555-5555', 'Cell', 5);
```

Lets make sure everything looks right so far:

```sql
mysql> SELECT * FROM demo_phones;
+----+------+----------+-------------+--------+
| id | area | number   | description | userid |
+----+------+----------+-------------+--------+
|  1 | 555  | 111-1111 | Work        |      1 |
|  2 | 555  | 222-2222 | Cell        |      1 |
|  3 | 555  | 333-3333 | Home        |      2 |
|  4 | 555  | 444-4444 | NULL        |      4 |
|  5 | 555  | 555-5555 | Cell        |      5 |
+----+------+----------+-------------+--------+
```

Actually, lets get rid of that `NULL` value. We can update a row as follows:

```sql
UPDATE demo_phones
SET description='Home' 
WHERE ISNULL(description);
```

You should see the following messages, indicating 1 row was changed:

```sql
Query OK, 1 row affected (0.08 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

Now to double-check:

```sql
mysql> SELECT * FROM demo_phones WHERE id=4;
+----+------+----------+-------------+--------+
| id | area | number   | description | userid |
+----+------+----------+-------------+--------+
|  4 | 555  | 444-4444 | Home        |      4 |
+----+------+----------+-------------+--------+
```

## Joining Data

It would be nice if we could see a unified view of our data in a nice, easy-to-read format. Something like:

| ID | Name  | Phone          | Type |
|:--:|:------|:---------------|:-----|
|  2 | Alice | (555) 333-3333 | Home |
|  4 | Billy | (555) 444-4444 | Home |
|  1 | Cathy | (555) 111-1111 | Work |
|  1 | Cathy | (555) 222-2222 | Cell |
|  5 | David | (555) 555-5555 | Cell |
|  3 | Emily | N/A            | N/A  |

This requires us to **join** together data from two different tables using SQL. We could try to just simply select data from both tables:

```sql
mysql> SELECT * FROM demo_users, demo_phones;
+----+-------+----+------+----------+-------------+--------+
| id | name  | id | area | number   | description | userid |
+----+-------+----+------+----------+-------------+--------+
|  1 | Cathy |  1 | 555  | 111-1111 | Work        |      1 |
|  2 | Alice |  1 | 555  | 111-1111 | Work        |      1 |
|  3 | Emily |  1 | 555  | 111-1111 | Work        |      1 |
|  4 | Billy |  1 | 555  | 111-1111 | Work        |      1 |
|  5 | David |  1 | 555  | 111-1111 | Work        |      1 |
|  1 | Cathy |  2 | 555  | 222-2222 | Cell        |      1 |
|  2 | Alice |  2 | 555  | 222-2222 | Cell        |      1 |
...
```

However, this is clearly not what we want! It ends up just repeating the first table over and over again, resulting in way too many rows. And, it is combining unrelated data. For example, The number `111-1111` only belongs to `Cathy`, but is listed for each user. 

Using this type of `SELECT` statement is actually performing a *Cartesian product*. One way forward with this approach is to filter out rows that do not make sense. For example:

```sql
SELECT * FROM demo_users, demo_phones
WHERE demo_users.id = demo_phones.userid;
```

This gives us a more reasonable looking output:

```
+----+-------+----+------+----------+-------------+--------+
| id | name  | id | area | number   | description | userid |
+----+-------+----+------+----------+-------------+--------+
|  1 | Cathy |  1 | 555  | 111-1111 | Work        |      1 |
|  1 | Cathy |  2 | 555  | 222-2222 | Cell        |      1 |
|  2 | Alice |  3 | 555  | 333-3333 | Home        |      2 |
|  4 | Billy |  4 | 555  | 444-4444 | Home        |      4 |
|  5 | David |  5 | 555  | 555-5555 | Cell        |      5 |
+----+-------+----+------+----------+-------------+--------+
```

We can even filter our results even further. For example, we can focus only on `Cell` numbers:

```SQL
SELECT * FROM demo_users, demo_phones 
WHERE demo_users.id = demo_phones.userid 
AND description = 'Cell';
```

This statement will give us the following results:

```
+----+-------+----+------+----------+-------------+--------+
| id | name  | id | area | number   | description | userid |
+----+-------+----+------+----------+-------------+--------+
|  1 | Cathy |  2 | 555  | 222-2222 | Cell        |      1 |
|  5 | David |  5 | 555  | 555-5555 | Cell        |      5 |
+----+-------+----+------+----------+-------------+--------+
```

Note that this is not creating a new table in our database. You can consider this a *derived table* or simply the results of our SQL query.

Most of the time, however, it is recommended to use **join** operations instead of the approach outlined above. This makes it more explicit exactly how you want to join together the results of both tables. For example, do you want to include all rows of `demo_users` with a match in `demo_phones`, all rows of `demo_phones` with a match in `demo_users`, or only rows that match both tables?

Suppose we only want to see rows for user IDs that exist in both the `demo_users` and `demo_phones` table (i.e. exclude `Emily` since she has no phone number). We can do this using an **inner join** operation where the `id` column in `demo_users` matches the `userid` column in `demo_phones`:

```sql
SELECT * FROM demo_users
INNER JOIN demo_phones
ON demo_phones.userid = demo_users.id;
```

```
+----+-------+----+------+----------+-------------+--------+
| id | name  | id | area | number   | description | userid |
+----+-------+----+------+----------+-------------+--------+
|  1 | Cathy |  1 | 555  | 111-1111 | Work        |      1 |
|  1 | Cathy |  2 | 555  | 222-2222 | Cell        |      1 |
|  2 | Alice |  3 | 555  | 333-3333 | Home        |      2 |
|  4 | Billy |  4 | 555  | 444-4444 | Home        |      4 |
|  5 | David |  5 | 555  | 555-5555 | Cell        |      5 |
+----+-------+----+------+----------+-------------+--------+
```

We can swap the order we specify the tables. This will not change the rows returned, but does change the order of the columns:

```sql
SELECT * FROM demo_phones
INNER JOIN demo_users
ON demo_users.id = demo_phones.userid;
```

```
+----+------+----------+-------------+--------+----+-------+
| id | area | number   | description | userid | id | name  |
+----+------+----------+-------------+--------+----+-------+
|  1 | 555  | 111-1111 | Work        |      1 |  1 | Cathy |
|  2 | 555  | 222-2222 | Cell        |      1 |  1 | Cathy |
|  3 | 555  | 333-3333 | Home        |      2 |  2 | Alice |
|  4 | 555  | 444-4444 | Home        |      4 |  4 | Billy |
|  5 | 555  | 555-5555 | Cell        |      5 |  5 | David |
+----+------+----------+-------------+--------+----+-------+
```

We can specify which columns we want displayed to improve the output:

```sql
SELECT name, area, number, description 
FROM demo_users
INNER JOIN demo_phones
ON demo_users.id = demo_phones.userid;
```

```sql
+-------+------+----------+-------------+
| name  | area | number   | description |
+-------+------+----------+-------------+
| Cathy | 555  | 111-1111 | Work        |
| Cathy | 555  | 222-2222 | Cell        |
| Alice | 555  | 333-3333 | Home        |
| Billy | 555  | 444-4444 | Home        |
| David | 555  | 555-5555 | Cell        |
+-------+------+----------+-------------+
```

We can skip the `ON` clause with a `NATURAL JOIN` instead:

```sql
SELECT * FROM demo_phones
NATURAL JOIN demo_users;
```

```
+----+------+----------+-------------+--------+-------+
| id | area | number   | description | userid | name  |
+----+------+----------+-------------+--------+-------+
|  1 | 555  | 111-1111 | Work        |      1 | Cathy |
|  2 | 555  | 222-2222 | Cell        |      1 | Alice |
|  3 | 555  | 333-3333 | Home        |      2 | Emily |
|  4 | 555  | 444-4444 | Home        |      4 | Billy |
|  5 | 555  | 555-5555 | Cell        |      5 | David |
+----+------+----------+-------------+--------+-------+
```

However, it joined on `id` in both tables instead of `userid`. We can fix our table as follows:

```sql
ALTER TABLE demo_users CHANGE id userid INTEGER;
```

Now we can see the new column name:

```sql
mysql> DESCRIBE demo_users;
+--------+-------------+------+-----+---------+-------+
| Field  | Type        | Null | Key | Default | Extra |
+--------+-------------+------+-----+---------+-------+
| userid | int(11)     | NO   | PRI | 0       |       |
| name   | varchar(15) | NO   |     | NULL    |       |
+--------+-------------+------+-----+---------+-------+
```

Now that our columns are named the same in both tables, our natural join works as expected:

```sql
SELECT * FROM demo_phones
NATURAL JOIN demo_users;
```

```
+--------+----+------+----------+-------------+-------+
| userid | id | area | number   | description | name  |
+--------+----+------+----------+-------------+-------+
|      1 |  1 | 555  | 111-1111 | Work        | Cathy |
|      1 |  2 | 555  | 222-2222 | Cell        | Cathy |
|      2 |  3 | 555  | 333-3333 | Home        | Alice |
|      4 |  4 | 555  | 444-4444 | Home        | Billy |
|      5 |  5 | 555  | 555-5555 | Cell        | David |
+--------+----+------+----------+-------------+-------+
```

There are also **outer joins**. Inner joins only include rows where both tables match. An **outer join** will include all rows from the outer table, and show the matches from the other table. If there is not a match, you will see a `NULL` value:

```
SELECT * FROM demo_users
LEFT OUTER JOIN demo_phones
ON demo_users.userid = demo_phones.userid;
```

```
+--------+-------+------+------+----------+-------------+--------+
| userid | name  | id   | area | number   | description | userid |
+--------+-------+------+------+----------+-------------+--------+
|      1 | Cathy |    1 | 555  | 111-1111 | Work        |      1 |
|      1 | Cathy |    2 | 555  | 222-2222 | Cell        |      1 |
|      2 | Alice |    3 | 555  | 333-3333 | Home        |      2 |
|      4 | Billy |    4 | 555  | 444-4444 | Home        |      4 |
|      5 | David |    5 | 555  | 555-5555 | Cell        |      5 |
|      3 | Emily | NULL | NULL | NULL     | NULL        |   NULL |
+--------+-------+------+------+----------+-------------+--------+
```

We can clearly see above that `Emily` is missing a phone number. 

And, of course, we can make those joins `NATURAL` to avoid the extra typing:

```sql
SELECT * FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones;
```

```
+--------+-------+------+------+----------+-------------+
| userid | name  | id   | area | number   | description |
+--------+-------+------+------+----------+-------------+
|      1 | Cathy |    1 | 555  | 111-1111 | Work        |
|      1 | Cathy |    2 | 555  | 222-2222 | Cell        |
|      2 | Alice |    3 | 555  | 333-3333 | Home        |
|      4 | Billy |    4 | 555  | 444-4444 | Home        |
|      5 | David |    5 | 555  | 555-5555 | Cell        |
|      3 | Emily | NULL | NULL | NULL     | NULL        |
+--------+-------+------+------+----------+-------------+
```

The direction of the outer join (left versus right) only indicates which table should be considered the "outer" table. You can also just swap the order of the tables, so some SQL databases do not include both `LEFT OUTER` and `RIGHT OUTER` joins. The database server we are using does support both.

To demonstrate this, we first need to add an extra row in our `demo_phones` table that does not have a matching `userid` in the `demo_users` table:

```sql
INSERT INTO demo_phones (number, userid)
VALUES ('777-7777', 6);
```

Now for the `RIGHT OUTER JOIN` statement:

```sql
SELECT * FROM demo_users
NATURAL RIGHT OUTER JOIN demo_phones;
```

```
+--------+----+------+----------+-------------+-------+
| userid | id | area | number   | description | name  |
+--------+----+------+----------+-------------+-------+
|      1 |  1 | 555  | 111-1111 | Work        | Cathy |
|      1 |  2 | 555  | 222-2222 | Cell        | Cathy |
|      2 |  3 | 555  | 333-3333 | Home        | Alice |
|      4 |  4 | 555  | 444-4444 | Home        | Billy |
|      5 |  5 | 555  | 555-5555 | Cell        | David |
|      6 |  6 | 555  | 777-7777 | NULL        | NULL  |
+--------+----+------+----------+-------------+-------+
```

Notice the rows returned are the same if we use a `LEFT OUTER JOIN` but swap the order of the tables:

```sql
SELECT * FROM demo_phones
NATURAL LEFT OUTER JOIN demo_users;
```

```
+--------+----+------+----------+-------------+-------+
| userid | id | area | number   | description | name  |
+--------+----+------+----------+-------------+-------+
|      1 |  1 | 555  | 111-1111 | Work        | Cathy |
|      1 |  2 | 555  | 222-2222 | Cell        | Cathy |
|      2 |  3 | 555  | 333-3333 | Home        | Alice |
|      4 |  4 | 555  | 444-4444 | Home        | Billy |
|      5 |  5 | 555  | 555-5555 | Cell        | David |
|      6 |  6 | 555  | 777-7777 | NULL        | NULL  |
+--------+----+------+----------+-------------+-------+
```

We can get a full outer join using the `UNION` clause:

```sql
SELECT * FROM demo_users
LEFT OUTER JOIN demo_phones
ON demo_users.userid = demo_phones.userid
UNION
SELECT * FROM demo_users
RIGHT OUTER JOIN demo_phones
ON demo_users.userid = demo_phones.userid;
```

```
+--------+-------+------+------+----------+-------------+--------+
| userid | name  | id   | area | number   | description | userid |
+--------+-------+------+------+----------+-------------+--------+
|      1 | Cathy |    1 | 555  | 111-1111 | Work        |      1 |
|      1 | Cathy |    2 | 555  | 222-2222 | Cell        |      1 |
|      2 | Alice |    3 | 555  | 333-3333 | Home        |      2 |
|      4 | Billy |    4 | 555  | 444-4444 | Home        |      4 |
|      5 | David |    5 | 555  | 555-5555 | Cell        |      5 |
|      3 | Emily | NULL | NULL | NULL     | NULL        |   NULL |
|   NULL | NULL  |    6 | 555  | 777-7777 | NULL        |      6 |
+--------+-------+------+------+----------+-------------+--------+
```

Here we can see both the user missing a phone number and the phone number missing a user.

There are other operations, like `CONCAT`, which can further improve the display:

```sql
SELECT userid, name,
CONCAT('(', area, ') ', number) FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones ORDER BY name;
```

```
+--------+-------+---------------------------------+
| userid | name  | CONCAT('(', area, ') ', number) |
+--------+-------+---------------------------------+
|      2 | Alice | (555) 333-3333                  |
|      4 | Billy | (555) 444-4444                  |
|      1 | Cathy | (555) 111-1111                  |
|      1 | Cathy | (555) 222-2222                  |
|      5 | David | (555) 555-5555                  |
|      3 | Emily | NULL                            |
+--------+-------+---------------------------------+
```

Note the awful column name. This actually can make it difficult to access these results later on using Java. We can use the `AS` clause to produce better column names:

```sql
SELECT userid, name,
CONCAT('(', area, ') ', number) AS phone 
FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones 
ORDER BY name;
```

```
+--------+-------+----------------+
| userid | name  | phone          |
+--------+-------+----------------+
|      2 | Alice | (555) 333-3333 |
|      4 | Billy | (555) 444-4444 |
|      1 | Cathy | (555) 111-1111 |
|      1 | Cathy | (555) 222-2222 |
|      5 | David | (555) 555-5555 |
|      3 | Emily | NULL           |
+--------+-------+----------------+
```

And, we can replace the `NULL` value with something else if we want:

```sql
SELECT userid, name,
IFNULL(CONCAT('(', area, ') ', number), 'N/A') AS phone 
FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones 
ORDER BY name;
```

```
+--------+-------+----------------+
| userid | name  | phone          |
+--------+-------+----------------+
|      2 | Alice | (555) 333-3333 |
|      4 | Billy | (555) 444-4444 |
|      1 | Cathy | (555) 111-1111 |
|      1 | Cathy | (555) 222-2222 |
|      5 | David | (555) 555-5555 |
|      3 | Emily | N/A            |
+--------+-------+----------------+
```

We can also use aggregate functions in combination with `GROUP BY` to do some interesting things:

```sql
SELECT name, 
count(number) AS 'phone numbers' 
FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones 
GROUP BY name;
```

```
+-------+---------------+
| name  | phone numbers |
+-------+---------------+
| Alice |             1 |
| Billy |             1 |
| Cathy |             2 |
| David |             1 |
| Emily |             0 |
+-------+---------------+
```

This is especially useful for calculating averages, maximums, etc. Putting everything together, we can generate our original desired table using this statement:

```sql
SELECT 
userid AS 'ID',
name AS 'Name',
IFNULL(CONCAT('(', area, ') ', number), 'N\A') AS 'Phone',
IFNULL(description, 'N/A') AS 'Type'
FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones 
ORDER BY name;
```

## Enforcing Relationships

But wait, there is something weird here now:

```sql
mysql> SELECT * FROM demo_phones;
+----+------+----------+-------------+--------+
| id | area | number   | description | userid |
+----+------+----------+-------------+--------+
|  1 | 555  | 111-1111 | Work        |      1 |
|  2 | 555  | 222-2222 | Cell        |      1 |
|  3 | 555  | 333-3333 | Home        |      2 |
|  4 | 555  | 444-4444 | Home        |      4 |
|  5 | 555  | 555-5555 | Cell        |      5 |
|  6 | 555  | 777-7777 | NULL        |      6 |
+----+------+----------+-------------+--------+
```

Do we have a user 6 in our table?

```sql
mysql> SELECT * FROM demo_users WHERE userid=6;
Empty set (0.00 sec)
```

How did this happen? Wasn't one of the main benefits of using relational databases to be able to enforce relationships between our tables? We should not be able to add a phone number for a non-existent user!

Lets get rid of it:

```sql
mysql> DELETE FROM demo_phones WHERE id=6;
Query OK, 1 row affected (0.05 sec)
```

So, if we want MySQL to enforce relationships between our table we need to make sure we are using the InnoDB engine and use foreign key constraints. Let’s fix our tables so this works, starting with `demo_users`. To see the details about this table, use the following command:

```sql
mysql> SHOW CREATE TABLE demo_users; 
+-------+--------------------------------+ 
| Table | Create Table 
+-------+--------------------------------+ 
| users | CREATE TABLE `users` (
`userid` int(11) NOT NULL DEFAULT '0', `name` varchar(15) NOT NULL,
PRIMARY KEY (`userid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 |
+-------+--------------------------------+
```

If it isn’t using `InnoDB` as the ENGINE, then run the following commands:

```sql
ALTER TABLE demo_users ENGINE=InnoDB;
ALTER TABLE demo_phones ENGINE=InnoDB;
```

Next, we have to add in the `FOREIGN KEY` constraint to enforce relationships between the two tables:

```sql
ALTER TABLE demo_phones 
ADD FOREIGN KEY (userid)
REFERENCES demo_users(userid);
```

Now, when we try to add a row with a non existent user, we get an error. Try it out:

```sql
INSERT INTO demo_phones 
(number, userid) 
VALUES ('777-7777', 6);
```

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`user01`.`demo_phones`, CONSTRAINT `demo_phones_ibfk_1` FOREIGN KEY (`userid`) REFERENCES `demo_users` (`userid`))
```

Now that we are done with this example, go ahead and drop the tables:

```sql
DROP TABLE demo_phones, demo_users;
```

And verify you no longer have those tables:

```sql
mysql> SHOW TABLES;
Empty set (0.00 sec)
```

