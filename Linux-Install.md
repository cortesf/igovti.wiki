# On Linux Debian 10

## DataBase

Create a database

At the Terminal do:

```console
# apt-get install mariadb-server php-mysqli
```
Now, into mariadb database, do to create the database and set permissions:

```console
# mysql
> CREATE DATABASE igovti;
> CREATE USER igovti@localhost IDENTIFIED BY '**change_to_your_password**';
> GRANT ALL PRIVILEGES ON igovti.* TO 'igovti'@'localhost';
> FLUSH PRIVILEGES;
```

Finally, import database script.

```console
# mysql -u igovti -h localhost igovti -p < database.sql
```