A lot of things changed from the past. I have got a new hard-disk and hence a new Operating System. Ubuntu 16.04 - Completely happy doing some code in completely open source stuff.

The one thing I learned is that ubuntu's mysql is case sensitive while windows is case insensitive.

User login details needed. To start with
Table name - USER_ACCOUNT

USER_ID - this needs to be the primary key as she says because indexing username, which is a varchar, is inefficient. And also [she](http://www.vertabelo.com/blog/technical-articles/how-to-store-authentication-data-in-a-database-part-1) says like (If you used the user name as primary key, and later decided to make the user name modifiable, you’d have to update all references to the table.) which seems valid to me. Thank you Agnieszka.

USERNAME - (just unique - not primary key) since we only get first name and last name from user we should maybe generate username for the user - I will develop a feature for this maybe. This is out of scope now.

PASSWORD - good(for self motivation) - for storing password this girl suggests this [method](http://www.vertabelo.com/blog/technical-articles/how-to-store-authentication-data-in-a-database-part-1) - she also suggests a schema which seems good. I too was wondering whether I should just use a table for user login details and another for user details. Really turns out to be good!

PASSWORD_SALT

PASSWORD_HASH_ALGORITHM

FIRST_NAME

LAST_NAME

GENDER

DOB

USER_ADDED_BY - the admin/manager who added this user to the system

ROLE - default - manager

BRANCH - default - home

BRAND - default - home

Finally the database is created with the following structure,
1. `mysql> DESCRIBE USER_ACCOUNT;`
1. `+-------------------------+--------------+------+-----+---------+-------+`
1. `| Field                   | Type         | Null | Key | Default | Extra |`
1. `+-------------------------+--------------+------+-----+---------+-------+`
1. `| USER_ID                 | int(11)      | NO   | PRI | NULL    |   auto_increment    |`
1. `| USERNAME                | varchar(100) | NO   | UNI | NULL    |       |`
1. `| PASSWORD                | varchar(200) | YES  |     | NULL    |       |`
1. `| PASSWORD_SALT           | varchar(100) | YES  |     | NULL    |       |`
1. `| PASSWORD_HASH_ALGORITHM | varchar(50)  | YES  |     | NULL    |       |`
1. `| FIRST_NAME              | varchar(100) | YES  |     | NULL    |       |`
1. `| LAST_NAME               | varchar(100) | YES  |     | NULL    |       |`
1. `| GENDER                  | varchar(10)  | YES  |     | NULL    |       |`
1. `| DOB                     | date         | YES  |     | NULL    |       |`
1. `| USER_ADDED_BY           | int(11)      | YES  |     | NULL    |       |`
1. `| ROLE                    | varchar(20)  | YES  |     | NULL    |       |`
1. `| BRANCH                  | varchar(100) | YES  |     | NULL    |       |`
1. `| BRAND                   | varchar(100) | YES  |     | NULL    |       |`
1. `+-------------------------+--------------+------+-----+---------+-------+`
1. `13 rows in set (0.00 sec)`

And another table created for product details

1. `mysql> DESCRIBE PRODUCT_DETAIL;`
1. `+--------------+--------------+------+-----+---------+-------+`
1. `| Field        | Type         | Null | Key | Default | Extra |`
1. `+--------------+--------------+------+-----+---------+-------+`
1. `| PRODUCT_ID   | int(11)      | NO   | PRI | NULL    |       |`
1. `| PRODUCT_NAME | varchar(100) | NO   | UNI | NULL    |       |`
1. `| QUANTITY     | int(11)      | YES  |     | NULL    |       |`
1. `| RATE         | float        | NO   |     | NULL    |       |`
1. `+--------------+--------------+------+-----+---------+-------+`
1. `4 rows in set (0.00 sec)`
