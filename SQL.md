## Slides

- [Relational Databases - Introduction](../blob/master/Relational%20Databases/slides/Relational%20Databases%20-%20Introduction.pdf)
- [Relational Databases - SQL](../blob/master/Relational%20Databases/slides/Relational%20Databases%20-%20Introduction.pdf)

## Examples

- [[SQL Demo]]
- [[SQL Contact Demo]]

## Videos

<table><tr><td><em>
:+1: Sophie's videos are from the 2017 course, but are a great source for review.
</em></td></tr></table>

- [Contact Demo (Video)](https://youtu.be/MZ-YVJETFAA)

## MySQL Accounts

Everyone has been assigned a specific `mysql` account to use for this course. You can lookup your account [on Canvas](https://usfca.instructure.com/courses/1575500/pages/mysql-accounts). The username and password are initially the same.

:link: [MySQL Accounts](https://usfca.instructure.com/courses/1575500/pages/mysql-accounts)

### How to Login

To login from a lab computer (not `stargate`), enter the following at the command prompt:

```bash
mysql -u user## -D user## -h sql.cs.usfca.edu -p
```

Replace `user##` with your assigned username. Enter your password when prompted (same as username at first).

### How to Change Password

After you have logged into your MySQL account, use the following command to change your password:

```
SET PASSWORD = PASSWORD('newpass');
```

where `newpass` is your new password.

**:warning: If you lose your password, you need to ask CS Support to reset your account. I cannot do that for you!**

## Quiz Tables

These are the tables used by the quizzes.

```sql
CREATE TABLE web_users (
userid    INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY,
username  VARCHAR(15) NOT NULL UNIQUE,
firstname VARCHAR(15) NOT NULL,
lastname  VARCHAR(15) NOT NULL,
age       INTEGER NOT NULL,
gender    ENUM('female', 'male') NOT NULL);

INSERT INTO web_users VALUES
(1, 'cworth', 'Cathy', 'Worth', 58, 'female'),
(2, 'azayne', 'Alice', 'Zayne', 14, 'female'),
(3, 'dverne', 'David', 'Verne', 27, 'male'),
(4, 'byoung', 'Billy', 'Young', 42, 'male'),
(5, 'euriel', 'Emily', 'Uriel', 39, 'female');
```

```sql
CREATE TABLE upper (
id INTEGER NOT NULL PRIMARY KEY,
up CHAR(1) NOT NULL );

CREATE TABLE lower (
id INTEGER NOT NULL PRIMARY KEY,
lo CHAR(1) NOT NULL );
```