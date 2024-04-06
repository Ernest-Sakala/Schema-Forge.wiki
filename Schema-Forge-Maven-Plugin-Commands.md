# Command: Migrate

## Description
The `migrate` command is used to perform database migrations within a Maven project using the  schema forge maven plugin.


## Syntax
```bash
mvn forge:migrate [options]

```
## Example
```bash
mvn forge:migrate -Dmigration=CreateUserMigration

```
