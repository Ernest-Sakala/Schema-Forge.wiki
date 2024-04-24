# Command: migrate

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
# Command: controller

## Description
The `controller` command is used to create controller classes 

## Syntax
```bash
mvn forge:controller [options]
```
### Example : Create Controller Class
```bash
mvn forge:controller -Dname=Product  -Dpackage="com.example.name"
```
`the Controller word will be appended to make ProductController in the specified package`
`the package name can be submit once the the subsequent commands can run with a package and use the cached package name`
### Example : Create Rest Controller Class
```bash
mvn forge:controller -Dname=Product  -Drest=true 
```
`the Controller word will be appended to make ProductController`


# Command: service

## Description
The `service` command is used to create a service class

## Syntax
```bash
mvn forge:service [options]
```
### Example : Create Service Class
```bash
mvn forge:service -Dname=Product  -Dpackage="com.example.name"
```
`the Service word will be appended to make ProductService in the specified package`
`the package name can be submit once the the subsequent commands can run with a package and use the cached package name`

# Command: repository

## Description
The `repository` command is used to create a repository interface

## Syntax
```bash
mvn forge:repository [options]
```
### Example : Create Repository Class
```bash
mvn forge:repository -Dname=Product  -Dpackage="com.example.name"
```
`the Repository word will be appended to make ProductRepository in the specified package`
`the package name can be submit once the the subsequent commands can run with a package and use the cached package name`

