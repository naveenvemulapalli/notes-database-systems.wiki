# Notes: Database Systems

## MongoDB

Current database in use

     db

List all databases

     show dbs

to switch database:

     use <db>

to display collections inside a database:

     show collections

GUI:

mongodb-compass-community

## MySQL

Install mysql:

     sudo apt install mysql-server

     start mysql command prompt:

     sudo mysql

create database, user and grant permissions:
```
mysql> create database db_example; -- Create the new database
mysql> create user 'springuser'@'localhost' identified by 'ThePassword'; -- Creates the user
mysql> grant all on db_example.* to 'springuser'@'localhost'; -- Gives all the privileges to the new user on the newly created database
```

Revoke:
```
mysql> revoke all on db_example.* from 'springuser'@'localhost';
```
grant selected:
```
mysql> grant select, insert, delete, update on db_example.* to 'springuser'@'localhost';

     show databases;

     use db_example;

     show tables;
