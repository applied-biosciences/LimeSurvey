---
title: "Database Schema & Upgrades"
wiki_page_id: "page-db-schema"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/core/db/DbConnection.php](application/core/db/DbConnection.php)
- [application/helpers/update/DatabaseUpdateBase.php](application/helpers/update/DatabaseUpdateBase.php)
- [application/helpers/update/updatedb_helper.php](application/helpers/update/updatedb_helper.php)
- [application/core/db/MysqlSchema.php](application/core/db/MysqlSchema.php)
- [application/core/db/MssqlSchema.php](application/core/db/MssqlSchema.php)
</details>

# Database Schema & Upgrades

The Database Schema & Upgrades module manages the structural definition of the LimeSurvey database and handles the transition between different version states. It ensures that the database remains synchronized with the application code by executing incremental update scripts and providing abstraction layers for multiple database engines.

The system relies on a central connection manager and specific helper classes that identify the current database version from the `settings` table. It then applies necessary migrations to reach the target version required by the application.

## Database Connection Management

`DbConnection` extends the base Yii framework connection class to provide LimeSurvey-specific functionality. It initializes the connection, handles table prefixing, and sets up session-specific database variables.

### Connection Initialization
When the connection opens, the system sets the SQL mode for MySQL to ensure strict standards compliance. It also configures connection-specific settings like the group concat length and character sets.
Sources: [application/core/db/DbConnection.php:25-70](application/core/db/DbConnection.php#L25-L70)

```mermaid
flowchart TD
    Start[Open Connection] --> Init[initConnection]
    Init --> CheckMySQL{Is MySQL?}
    CheckMySQL -- Yes --> SetSQLMode[Set SQL_MODE]
    SetSQLMode --> SetConcat[Set group_concat_max_len]
    CheckMySQL -- No --> Done[Connection Ready]
    SetConcat --> Done
```

*The diagram above shows the initialization sequence when a database connection is established.*

## Database Schema Abstraction

LimeSurvey supports multiple database backends, including MySQL, MSSQL, and PostgreSQL. The system uses schema classes to translate abstract column types into engine-specific SQL definitions.

### Type Mapping
The schema classes define how logical types (e.g., 'string', 'text', 'autoincrement') map to physical database types.

| Abstract Type | MySQL Implementation | MSSQL Implementation |
| :--- | :--- | :--- |
| autoincrement | int(11) NOT NULL AUTO_INCREMENT | int IDENTITY (1,1) NOT NULL |
| longtext | longtext | nvarchar(max) |
| datetime | datetime | datetime |
| hash | varchar(64) | nvarchar(64) |

Sources: [application/core/db/MysqlSchema.php:30-60](application/core/db/MysqlSchema.php#L30-L60), [application/core/db/MssqlSchema.php:25-55](application/core/db/MssqlSchema.php#L25-L55)

## Upgrade Logic and Versioning

The upgrade system determines if the database is out of date by comparing the `DBVersion` stored in the database against the version defined in the application's configuration.

### Version Comparison
The `updatedb_helper` provides functions to retrieve the current version. If the database version is lower than the application version, the system triggers the upgrade process.
Sources: [application/helpers/update/updatedb_helper.php:20-45](application/helpers/update/updatedb_helper.php#L20-L45)

### The Upgrade Workflow
1. Identify current DB version.
2. Load relevant update classes located in the update helper directory.
3. Execute `update()` methods sequentially.
4. Update the `DBVersion` value in the `settings` table after successful completion.

```mermaid
sequenceDiagram
    participant App as Application
    participant Helper as updatedb_helper
    participant DB as Database
    App->>Helper: checkUpdate()
    Helper->>DB: SELECT value FROM settings WHERE setting='DBVersion'
    DB-->>Helper: currentVersion
    Helper-->>App: versionMismatch
    App->>Helper: upgradeDatabase()
    loop For each missing version
        Helper->>DB: Execute SQL Alterations
        Helper->>DB: UPDATE settings SET value=newVersion
    end
```

*The sequence diagram illustrates the flow from version checking to the execution of database updates.*

## DatabaseUpdateBase Class

All update scripts inherit from `DatabaseUpdateBase`. This base class provides utility methods to simplify common database alterations like adding columns, dropping tables, or modifying indexes across different database types.

### Key Utility Methods
- `addColumn()`: Safely adds a new column to an existing table.
- `dropColumn()`: Removes a column after checking for its existence.
- `insert()`: Utility for inserting default configuration data during upgrades.

Sources: [application/helpers/update/DatabaseUpdateBase.php:15-100](application/helpers/update/DatabaseUpdateBase.php#L15-L100)

## Database Engine Specifics

The system handles differences in how various engines handle constraints and column modifications. For instance, `MssqlSchema` manages specific primary key constraints and default value naming conventions that differ from the MySQL implementation.
Sources: [application/core/db/MssqlSchema.php:70-120](application/core/db/MssqlSchema.php#L70-L120), [application/core/db/MysqlSchema.php:80-110](application/core/db/MysqlSchema.php#L80-L110)

## Conclusion
The Database Schema & Upgrades system provides a robust framework for evolving the database structure without manual intervention. By abstracting schema definitions and providing a structured upgrade path, it maintains data integrity across diverse environments and multiple supported database management systems. Sources: [application/core/db/DbConnection.php](application/core/db/DbConnection.php), [application/helpers/update/updatedb_helper.php](application/helpers/update/updatedb_helper.php)
