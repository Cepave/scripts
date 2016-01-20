# Folders

* `db_schema.deprecated` - Old school scripts for building database of Open-Falcon
* `change-log-<module>.yaml`, `schema-<module>/*.sql` - New way to patch database

## Examples

```bash
db-patch -driverName="mysql" -dataSourceName="user:password@tcp(127.0.0.1:3306)/portal" -changeLog=change-log-portal.yaml -patchFileBase=schema-portal
```

# Database Refactoring

* [The Process of Database Refactoring](http://agiledata.org/essays/databaseRefactoring.html)
* [Refactoring Databases ](http://martinfowler.com/books/refactoringDatabases.html)

# Program

```bash
db-patch -driverName=<driver_name> -dataSourceName=<data_srouce_name> \
    [-changeLog=change-log.yaml] [-patchFileBase=patch-files] \
    ["-delimiter=;"]
```

* `-driverName` - The driver name of database, see [database/sql.Open](https://golang.org/pkg/database/sql/#Open)
* `-dataSourceName` - The name of database source, see [database/sql.Open](https://golang.org/pkg/database/sql/#Open)
* `-changeLog` - The file of change log, must be *.yaml file**.
* `-patchFileBase` - The folder of patch files
* `-delimiter` - The delimiter of SQL statement

# Change Log Example

`change-log.yaml`

```yaml
- {
    id: "mike-1",
    filename: "mike-1.sql",
    comment: "The comment of patch"
}
- {
    id: "joe-2",
    filename: "joe-1.sql",
    comment: "The comment of patch"
}
```

`patch-files/changemike-1.sql`

```sql
CREATE TABLE tab_1(
    t1_id INTEGER PRIMARY KEY,
    t1_name VARCHAR(256)
)
```

`patch-files/joe-2.sql`

```sql
CREATE TABLE tab_2(
    t2_id INTEGER PRIMARY KEY,
    t2_name VARCHAR(256)
)
```

# Database connection example
```
db-patch -driverName="mysql" -dataSourceName="user:password@tcp(127.0.0.1:3306)/your_db"
```
# Meta-data of change log

## sysdb\_change\_log

The change log of database patch

name              | type          | constraint | detail
---               | ---           | ---        | ---
dcl_id            | INT           | PK         | Internal Key
dcl_named_id      | VARCHAR(128)  | Unique     | The id set in patch info
dcl_file_name     | VARCHAR(512)  |            | The name of file
dcl_result        | TINYINT       |            | The result of execution. `1`(Executing Patch), `2`(successful), `0`(failed)
dcl_time_creation | DATETIME      |            | The creation time of record
dcl_time_update   | DATETIME      | Nullable   | The creation time of record
dcl_message       | VARCHAR(1024) | Nullable   | The message of patch
dcl_comment       | VARCHAR(1024) | Nullable   | The comment of patch

# Current support of database driver

* [MySql](https://github.com/go-sql-driver/mysql/)
    * `-driverName="mysql" -dataSourceName=<DSN>`
    * DSN: `username:password@protocol(address)/dbname?param=value`
