1. Create the database

`create database demodb;`

2. Connect to the database

`postgres=> \c demodb`

3. Load the SQL file 

`demodb=> \i ddl_logging.sql`

Output should be like below 

> CREATE TABLE
> Time: 78.032 ms
> CREATE FUNCTION
> Time: 43.309 ms
> CREATE FUNCTION
> Time: 29.674 ms
> CREATE FUNCTION
> Time: 28.828 ms
> CREATE EVENT TRIGGER
> Time: 30.500 ms
> CREATE EVENT TRIGGER
> Time: 29.188 ms
> CREATE EVENT TRIGGER
> Time: 28.913 ms
