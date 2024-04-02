**createTable()**

The create table method is used to create a database table with table name and specifying the column names.

## Method: createTable()

### Description
The `createTable()` method is a utility method used in database migration scripts to create new database tables. This method enables developers to define the structure of a new table including its columns, data types, constraints, and indexes using a fluent API.

### Parameters
- `tableName` (String): The name of the table to be created.
- `columnDefinitions` (Consumer<TableBuilder>): A consumer functional interface that accepts a `TableBuilder` object. Developers can use this object to define the columns of the table using the fluent API provided by the `TableBuilder`.

### Usage
```java
public String createTable(String tableName, Consumer<TableBuilder> columnDefinitions) {
    // Implementation of createTable method
}
