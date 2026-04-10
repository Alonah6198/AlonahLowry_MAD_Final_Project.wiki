# SQLite
Assuming that you know or are familiar with SQL language and databases, SQLite assists with getting started with them on Android.

## 1) Establish a Schema and Contract
Create a contract class, or companion class, to state the blueprint of the schema in an organized way. This is used as a container for defining names for URIs, tables, and columns. It lets you use the same constant for other classes.
> ### Organize Contract Classes
> > A. In the root level of the class, put global definitions for the whole database.
> > B. For each table, create an inner class.

## 2) Create a Database
Implement methods to create and maintain the databases and tables. Use the SQLiteOpenHelper class to acquire references. This will allow the system to perform long-term operations of creating and updating the database.
> > Call either the getWritableDatabase() or getReadableDatabase().
> > Then, make a subclass overriding the onCreate() and onUpgrade() callback methods.

## 3) Inserting and Reading the Information
Pass a ContentValues object to the insert() method to insert data into the database. Use the query() method to read, and the results will be in a Cursor object.

## Delete and Update Information
Use the delete() method to delete information from a database. Use the update() method to update information in a database.