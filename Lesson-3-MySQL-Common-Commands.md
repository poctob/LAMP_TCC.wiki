* Logging in into the server `mysql -u <user name> -p`

From within the mysql shell, commands are case insensitive:
* Listing all database schemas: `SHOW DATABASES;`
* Selecting a database schema: `USE <schema name>;`
* Listing all tables in schema: `SHOW TABLES;`
* Viewing table information: `DESCRIBE <table name>;`
* Retrieving data a table: `SELECT <column1, column2> from <table name>;` Example: `SELECT Id, firstname FROM People;` or `SELECT * FROM People;` to view all columns.
* Inserting data into a table: `INSERT INTO <table name> (<column1, column2>) VALUES (<value1, value2>);` Example: `INSERT INTO People (firstname, lastname, notes) VALUES ('John','Doe','Test Note');`
* Updating data in a table: `UPDATE <table name> SET <column1> = <value1>, <column2> = <value2> WHERE <id column> = <id value>;` Example: `UPDATE People SET firstname = 'Jane', notes = 'New Not' WHERE id = 1;`
* Deleting data from a table: `DELETE FROM <table name> WHERE <id column> = <id value>;` Example: `DELETE FROM People WHERE id = 1;`