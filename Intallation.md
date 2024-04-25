## Steps

- Add Schema forge library and plugin to `pom.xml`.

Copy the following dependency and paste it into your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.ernest-sakala</groupId>
    <artifactId>schemaforge</artifactId>
    <version>0.0.3-BETA</version>
</dependency>
````


Copy the following plugin dependency  and paste it into your `pom.xml` plugin section:

```xml
<plugin>
    <groupId>io.github.ernest-sakala</groupId>
    <artifactId>schema-forge-maven-plugin</artifactId>
    <version>0.0.3-BETA</version>
</plugin>
````


- All database migrations should be located in the resources folder with package `forge.database.migrations`.
- All database seeds should be located in the resources folder with package `forge.database.seeds`.

## Properties file configuration

- Add the following properties in your application properties file:

```properties
forge.url=jdbc:postgresql://localhost:5432/schemaforgebetatest        # JDBC URL for the database
forge.database=POSTGRESQL       # Database type (POSTGRESQL, MYSQL) only supports these at the moment
forge.username=postgres         # Username for the database
forge.password=ernest13579!     # Password for the database
forge.command=migrate           # Command to execute (e.g., migrate, revert,etc.)
forge.value=all                 # Value for the command (e.g., all, specific migration name, etc.)

````


## Schema Forge Command Instructions in the property file

To manage database migrations using Schema Forge, follow these instructions:

1. **Define Command in Properties File:**
   - In your application properties file, specify the desired command using the `forge.command` property.

   Example:
   ```properties
   forge.command=migrate
   ```

The property `forge.command=migrate`  In this case, the command is "migrate". When this command is executed, Schema Forge will run database migrations.

1. **Understanding the `migrate` Command:**
    - When `forge.command=migrate` is set:
        - Schema Forge will automatically execute database migrations.
        - Migrations located in the migrations folder will be executed if they haven't been run before.
        - This ensures that the database schema is updated to reflect changes in the application's data model.

      Database migrations are java class snippets that modify the database schema to reflect changes in the application's data model. These migrations are stored in a designated folder,  named "migrations", within the application's resources directory.

2. **Alternative: Using `none` Command:**
    - If you set `forge.command=none`:
        - Schema Forge will not automatically execute any migrations at application startup.
        - Even if new migrations are added to the migrations folder, they won't be applied to the database until the "migrate" command is explicitly executed.

   The behavior specified in your explanation suggests that when the application starts up, if `forge.command=migrate`, Schema Forge will automatically execute any migrations that have not been run before. This ensures that the database schema is kept up-to-date with the application's current data model.

When you run the maven plugin command it sets this value.
```