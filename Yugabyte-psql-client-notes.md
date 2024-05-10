# ysqlsh (a psql) client install on linux:
```
[root@raj]# wget -q -O - https://downloads.yugabyte.com/get_clients.sh | sh
ysqlsh is at "yugabyte-client-2.16.0.1/bin/ysqlsh"..  
ycqlsh is at "yugabyte-client-2.16.0.1/bin/ycqlsh"
You may want to run
 sudo ln -s "/root/yb/yugabyte-client-2.16.0.1/postgres/bin/ysqlsh" /usr/local/bin/ysqlsh
 sudo ln -s "/root/yb/yugabyte-client-2.16.0.1/bin/ycqlsh" /usr/local/bin/ycqlsh
[root@raj]## 
[root@raj]## 
[root@raj]# ls
yugabyte-client-2.16.0.1
[root@raj]# cd yugabyte-client-2.16.0.1/
[root@raj]# ls
bin  lib  linuxbrew  linuxbrew-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx  postgres  pylib  share  version_metadata.json
[root@raj]#
```

# Creating a user and granting perms to create db

```
[root@raj]# ./bin/ysqlsh  -h <IPA>
ysqlsh (11.2-YB-2.16.0.1-b0)
Type "help" for help.

yugabyte=# \l
                                   List of databases
      Name       |  Owner   | Encoding | Collate |    Ctype    |   Access privileges   
-----------------+----------+----------+---------+-------------+-----------------------
 postgres        | postgres | UTF8     | C       | en_US.UTF-8 | 
 system_platform | postgres | UTF8     | C       | en_US.UTF-8 | 
 template0       | postgres | UTF8     | C       | en_US.UTF-8 | =c/postgres          +
                 |          |          |         |             | postgres=CTc/postgres
 template1       | postgres | UTF8     | C       | en_US.UTF-8 | =c/postgres          +
                 |          |          |         |             | postgres=CTc/postgres
 yugabyte        | postgres | UTF8     | C       | en_US.UTF-8 | 
(5 rows)

yugabyte=# 
yugabyte=# 
yugabyte=# 
yugabyte=# create role engineering;
CREATE ROLE
yugabyte=# CREATE ROLE <user> LOGIN PASSWORD '<passwd>';
CREATE ROLE
yugabyte=# GRANT engineering TO <user>;
GRANT ROLE
yugabyte=# 
yugabyte=# ALTER USER <user> CREATEDB;
ALTER ROLE
yugabyte=# ^D\q
[root@raj]#
[root@raj]#
```

# Connecting to yb

```
[root@raj]# ./bin/ysqlsh -U <user> -h <IPA> -p 5433
ysqlsh (11.2-YB-2.16.0.1-b0)
Type "help" for help.

yugabyte=> CREATE DATABASE globaldb;
CREATE DATABASE
yugabyte=> ^D\q
[root@raj]# ./bin/ysqlsh -U <user> -h <IPA> -p 5433 -d globaldb
ysqlsh (11.2-YB-2.16.0.1-b0)
Type "help" for help.

globaldb=> \du
                                       List of roles
  Role name   |                         Attributes                         |   Member of   
--------------+------------------------------------------------------------+---------------
 engineering  | Cannot login                                               | {}
 <user>        | Create DB                                                  | {engineering}
 postgres     | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
 yb_db_admin  | No inheritance, Cannot login                               | {}
 yb_extension | Cannot login                                               | {}
 yb_fdw       | Cannot login                                               | {}
 yugabyte     | Superuser, Create role, Create DB, Replication, Bypass RLS | {}

globaldb=> 

 ```

# Query timing
You can turn the display of how long each SQL statement takes (in milliseconds) on and off by using the \timing meta-command, as follows:
```
Enable Timing:
gdc=> \timing
Timing is on.
gdc=> 

Disable timing:
gdc=> \timing off 
Timing is off.
gdc=> 
```

# Users

By default, YugabyteDB has two admin users already created: yugabyte (the recommended user) and postgres (mainly for backward compatibility with PostgreSQL). You can check this as follows:
```
gdc=> \conninfo
You are connected to database "yugabyte" as user "yugabyte" on host "127.0.0.1" at port "5433".
gdc=> 

```
To check all the users provisioned, run the following meta-command:

```
yugabyte=# \du

                                  List of roles
  Role name   |                         Attributes                         | Member of 
--------------+------------------------------------------------------------+-----------
 postgres     | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
 yb_db_admin  | No inheritance, Cannot login                               | {}
 yb_extension | Cannot login                                               | {}
 yb_fdw       | Cannot login                                               | {}
 yugabyte     | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
```

# Databases

YSQL supports databases and schemas, much like PostgreSQL. To create a new database testdb, run the following statement:
```
CREATE DATABASE testdb;
```
To list all databases, use the \l meta-command.
```
yugabyte=# \l
                                 List of databases
      Name       |  Owner   | Encoding | Collate |    Ctype    |   Access privileges
-----------------+----------+----------+---------+-------------+-----------------------
 postgres        | postgres | UTF8     | C       | en_US.UTF-8 |
 system_platform | postgres | UTF8     | C       | en_US.UTF-8 |
 template0       | postgres | UTF8     | C       | en_US.UTF-8 | =c/postgres          +
                 |          |          |         |             | postgres=CTc/postgres
 template1       | postgres | UTF8     | C       | en_US.UTF-8 | =c/postgres          +
                 |          |          |         |             | postgres=CTc/postgres
 testdb          | yugabyte | UTF8     | C       | en_US.UTF-8 |
 yugabyte        | postgres | UTF8     | C       | en_US.UTF-8 |
(6 rows)
```

To connect to this database, use the \c meta-command.
```
yugabyte=# \c testdb
You are now connected to database "testdb" as user "yugabyte".
testdb=#

```

To drop the database we just created, connect to another database and then use the DROP command.

Connect to another database as follows:
```
testdb=# \c yugabyte
You are now connected to database "yugabyte" as user "yugabyte".

yugabyte=# DROP DATABASE testdb;
DROP DATABASE

Verify that the database is dropped:
yugabyte=# \l
                                   List of databases
      Name       |  Owner   | Encoding | Collate |    Ctype    |   Access privileges
-----------------+----------+----------+---------+-------------+-----------------------
 postgres        | postgres | UTF8     | C       | en_US.UTF-8 |
 system_platform | postgres | UTF8     | C       | en_US.UTF-8 |
 template0       | postgres | UTF8     | C       | en_US.UTF-8 | =c/postgres          +
                 |          |          |         |             | postgres=CTc/postgres
 template1       | postgres | UTF8     | C       | en_US.UTF-8 | =c/postgres          +
                 |          |          |         |             | postgres=CTc/postgres
 yugabyte        | postgres | UTF8     | C       | en_US.UTF-8 |
(5 rows)

```

# Tables

Create a table using the CREATE TABLE statement.
```
CREATE TABLE users (
  id serial,
  username CHAR(25) NOT NULL,
  enabled boolean DEFAULT TRUE,
  PRIMARY KEY (id)
  );

CREATE TABLE
```

To list all tables, use the \dt meta-command.

```
yugabyte=# \dt
                List of relations
 Schema |        Name         | Type  |  Owner
--------+---------------------+-------+----------
 public | users               | table | yugabyte

```
To displace schema of table \d tablename
```
yugabyte=# \d users
                                Table "public.users"
  Column  |     Type      | Collation | Nullable |              Default
----------+---------------+-----------+----------+-----------------------------------
 id       | integer       |           | not null | nextval('users_id_seq'::regclass)
 username | character(25) |           | not null |
 enabled  | boolean       |           |          | true
Indexes:
    "users_pkey" PRIMARY KEY, lsm (id HASH)
```

# ysql_dump
```
1. Install Yugabyte that has the ysql_dump tool:
gunzip < yugabyte-2.20.1.3-b3-linux-x86_64.tar.gz | tar xvf -
cd yugabyte-2.20.1.3
./bin/post_install.sh 

2. To dump schema and data:
To dump schema: ./postgres/bin/ysql_dump -h <IPA> -U <dbuser> -d <dbname> -p 5433 -v -s
To dump scheme and data: ./postgres/bin/ysql_dump -h <IPA> -U <dbuser> -d <dbname> -p 5433 -v
```

# Best Practices
https://docs.yugabyte.com/preview/develop/best-practices-ysql/

# Distributed SQL Tips and Tricks
https://www.yugabyte.com/blog/distributed-sql-tips-and-tricks-march-6-2020/

This talks about why not to use auto-icrementing ids.


# Some helpful postgresql commands

Display all foreign keys: `SELECT conname AS constraint_name, pg_get_constraintdef(oid) AS constraint_definition FROM pg_constraint WHERE contype = 'f';`

Display all unique constraints: `SELECT conname AS constraint_name, pg_get_constraintdef(oid) AS constraint_definition FROM pg_constraint WHERE contype = 'u';`

Last 10 rows: `SELECT * FROM <table>  ORDER BY <column> ASC LIMIT 10;`
First 10 rows: `SELECT * FROM <table>  LIMIT 10;`

