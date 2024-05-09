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

@Component
public class ProductMigration implements Migration {


      @Override
    public String forgeSchema() {
         return new SchemaBuilder().createTable("PRODUCTS", table -> {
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
     }

    // more code

}
```


## Method: dropTable()

### Description
The `dropTable()` method is a utility method used in database migration to drop a database table. 

### Parameters
- `tableName` (String): The name of the table to be drop.

### Method Definition
```java
public String dropTable(String tableName) {
    // Implementation of dropTable method
}
```
### Example Method Usage: Dropping a Table

The following example demonstrates the dropping of the table PRODUCTS using the  `dropTable()` method.

### Code Example

```java


@Component
public class ProductMigration implements Migration {


    @Override
    public String forgeSchema() {
        return new SchemaBuilder().dropTable("PRODUCTS");
    }

    // more code

}
    
    

```


## Method: renameTable()

### Description
The `renameTable()` method is a utility function used in database migration to rename a database table.

### Parameters
- `oldTableName` (String): The current name of the table to be renamed.
- `newTableName` (String): The desired new name for the table.

### Method Definition
```java
public String renameTable(String oldTableName, String newTableName) {
    // Implementation of renameTable method
}

```


### Example Method Usage: Renaming a Table

The following example demonstrates the renaming of the table PRODUCTS using the  `renameTable()` method.

### Code Example

```java

@Component
public class ProductMigration implements Migration {

    

    @Override
    public String forgeSchema() {
        return new SchemaBuilder().renameTable("PRODUCTS", "PRODUCTS_NEW");
    }



    // more code
}


```


## Method: addTableColumns()

### Description
The `addTableColumns()` method is a utility function used in database migration to add new columns to an existing database table.

### Parameters
- `tableName` (String): The name of the table to which the new columns will be added.
- `columnDefinitions` (Consumer<TableBuilder>): A consumer functional interface that accepts a `TableBuilder` object. You can use this object to define the columns of the table using the Schema Forge API provided by the `TableBuilder`.

### Method Definition
```java
public void addTableColumns(String tableName, Consumer<TableBuilder> columnDefinitions) {
    // Implementation of addTableColumns method
}
```

### Example Method Usage: Adding columns to a Table

The following example demonstrates the adding of columns  of a database table named "PRODUCTS" with various columns using the `addTableColumns()` method.

### Code Example

```java

@Component
public class AddColumnsProductMigration implements Migration {


    @Override
    public String forgeSchema() {
        
      return new SchemaBuilder().addTableColumns("PRODUCTS", table -> {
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

    }
    
    
    // more code 

}
```


## Method: dropTableColumns()

### Description
The `dropTableColumns()` method is a utility function used in database migration to drop columns from an existing database table.

### Parameters
- `tableName` (String): The name of the table from which the columns will be dropped.
- `columnDefinitions` (Consumer<TableBuilder>): A consumer functional interface that accepts a `TableBuilder` object. You can use this object to specify the columns to be dropped using the fluent API provided by the `TableBuilder`.

### Method Definition
```java
public void dropTableColumns(String tableName, Consumer<TableBuilder> columnDefinitions) {
    // Implementation of dropColumns method
}

```

### Example Method Usage: Adding columns to a Table

The following example demonstrates the adding of columns  of a database table named "PRODUCTS" with various columns using the `dropTableColumns()` method.


### Code Example

```java
dropTableColumns("PRODUCTS", table -> {
    table.addTableColumnNames(new String{"name","quantity"}); 
});
```




