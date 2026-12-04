---
title: "Database Schema & Upgrades"
wiki_page_id: "page-db-schema"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/core/db/DbConnection.php](application/core/db/DbConnection.php)
- [application/core/db/MysqlSchema.php](application/core/db/MysqlSchema.php)
- [application/helpers/update/updatedb_helper.php](application/helpers/update/updatedb_helper.php)
- [application/helpers/update/DatabaseUpdateBase.php](application/helpers/update/DatabaseUpdateBase.php)
- [application/helpers/update/DatabaseUpdateHelper.php](application/helpers/update/DatabaseUpdateHelper.php)
</details>

# Database Schema & Upgrades

The database system in LimeSurvey manages data persistence, schema definitions, and incremental version upgrades. It utilizes a central connection manager to handle multi-database support and a dedicated update helper to transition the schema between software versions.

## Database Connection Management

The `DbConnection` class establishes and maintains the link between the application and the database server. It extends the underlying framework's database connection capabilities to include LimeSurvey-specific requirements, such as table prefixing and custom character set handling.

### Key Responsibilities
* **Prefix Handling**: Automatically prepends a configured string to table names to prevent collisions in shared database environments.
* **Initialization**: Configures the connection environment, including setting the SQL mode and character sets (e.g., UTF-8).
* **Metadata Caching**: Caches schema information to improve performance during frequent queries.

Sources: [application/core/db/DbConnection.php](application/core/db/DbConnection.php)

## MySQL Schema Implementation

The `MysqlSchema` class provides concrete implementations for manipulating MySQL databases. it maps abstract data types to MySQL-specific column types and handles engine-specific constraints.

### Type Mapping
The system translates internal type definitions into valid MySQL syntax:

| Internal Type | MySQL Type |
| :--- | :--- |
| `pk` | `int(11) NOT NULL AUTO_INCREMENT PRIMARY KEY` |
| `string` | `varchar(255)` |
| `text` | `longtext` |
| `integer` | `int(11)` |
| `datetime` | `datetime` |

Sources: [application/core/db/MysqlSchema.php](application/core/db/MysqlSchema.php)

## Database Upgrade System

The upgrade system ensures that the database structure remains compatible with the application code. It uses an incremental approach where each version jump is defined by a specific set of operations.

### Orchestration Flow
The upgrade process follows a sequential path to verify the current state and apply pending changes.

```mermaid
graph TD
    A[Start Update] --> B{Check Version}
    B -->|Up to Date| C[End Update]
    B -->|Older Version| D[Identify Version Jump]
    D --> E[Execute SQL/PHP Changes]
    E --> F[Update Version Number]
    F --> B
```

The diagram shows how the system loops through version jumps until the database matches the application version.

Sources: [application/helpers/update/updatedb_helper.php](application/helpers/update/updatedb_helper.php), [application/helpers/update/DatabaseUpdateHelper.php](application/helpers/update/DatabaseUpdateHelper.php)

## Database Update Base Logic

The `DatabaseUpdateBase` class provides the core API used by specific update scripts to modify the database. It abstracts complex SQL commands into simpler PHP methods.

### Core Methods
* `addColumn($sTableName, $sColumnName, $sColumnType)`: Appends a new field to an existing table.
* `dropColumn($sTableName, $sColumnName)`: Removes a field from a table.
* `createTable($sTableName, $aColumns)`: Generates a new table with a set of defined fields.
* `insertData($sTableName, $aData)`: Populates tables during updates (e.g., adding default settings).

```php
/**
 * Example of adding a column during an upgrade
 * Sources: [application/helpers/update/DatabaseUpdateBase.php](application/helpers/update/DatabaseUpdateBase.php)
 */
public function addColumn($sTableName, $sColumnName, $sColumnType)
{
    return $this->db->createCommand()->addColumn($sTableName, $sColumnName, $sColumnType);
}
```

Sources: [application/helpers/update/DatabaseUpdateBase.php](application/helpers/update/DatabaseUpdateBase.php)

## Version Tracking and Helpers

The `updatedb_helper` contains procedural logic to facilitate the update process. it interacts with the `settings_global` table to retrieve the `DBVersion`.

### Update Procedure
1. **Fetch Version**: The helper queries the database to find the current version integer.
2. **Comparison**: It compares this integer against the `STAGING_DBVERSION` constant in the code.
3. **Execution**: If a mismatch exists, it invokes the `DatabaseUpdateHelper` to run the necessary migration scripts.

Sources: [application/helpers/update/updatedb_helper.php](application/helpers/update/updatedb_helper.php)

## Conclusion

The database schema and upgrade system provide a structured framework for managing LimeSurvey data. By separating connection logic, schema definitions, and version migrations, the project maintains data integrity across various deployment environments and version iterations.
