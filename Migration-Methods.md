## Method: createTable()

### Description
The `createTable()` method is a utility method used in database migration to create new database tables. This method enables developers to define the structure of a new table including its columns, data types, constraints, and indexes using a schema forge API.

### Parameters
- `tableName` (String): The name of the table to be created.
- `columnDefinitions` (Consumer<TableBuilder>): A consumer functional interface that accepts a `TableBuilder` object. Developers can use this object to define the columns of the table using the Schema Forge API provided by the `TableBuilder`.

### Method Definition
```java
public String createTable(String tableName, Consumer<TableBuilder> columnDefinitions) {
    // Implementation of createTable method
}
```
### Example Method Usage: Creating a Table

The following example demonstrates the creation of a database table named "PRODUCTS" with various columns using the `createTable()` method.

### Code Example

```java
createTable("PRODUCTS", table -> {
    table.addStringColumn("name").nullable(false).defaultValue("");
    table.addStringColumn("description");
    table.addStringColumn("category").nullable(false);
    table.addStringColumn("sku").nullable(false);
    table.addStringColumn("stock");
    table.addBooleanColumn("status").nullable(false);
    table.addStringColumn("color").nullable(false);
    table.addStringColumn("size").nullable(false);
    table.addDoubleColumn("weight");
    table.addStringColumn("manufacturer");
});
```


## Method: createTable()

### Description
The `createTable()` method is a utility method used in database migration to create new database tables. This method enables developers to define the structure of a new table including its columns, data types, constraints, and indexes using a schema forge API.

### Parameters
- `tableName` (String): The name of the table to be created.
- `columnDefinitions` (Consumer<TableBuilder>): A consumer functional interface that accepts a `TableBuilder` object. Developers can use this object to define the columns of the table using the Schema Forge API provided by the `TableBuilder`.

### Method Definition
```java
public String createTable(String tableName, Consumer<TableBuilder> columnDefinitions) {
    // Implementation of createTable method
}
```
### Example Method Usage: Creating a Table

The following example demonstrates the creation of a database table named "PRODUCTS" with various columns using the `createTable()` method.

### Code Example

```java
createTable("PRODUCTS", table -> {
    table.addStringColumn("name").nullable(false).defaultValue("");
    table.addStringColumn("description");
    table.addStringColumn("category").nullable(false);
    table.addStringColumn("sku").nullable(false);
    table.addStringColumn("stock");
    table.addBooleanColumn("status").nullable(false);
    table.addStringColumn("color").nullable(false);
    table.addStringColumn("size").nullable(false);
    table.addDoubleColumn("weight");
    table.addStringColumn("manufacturer");
});
```





