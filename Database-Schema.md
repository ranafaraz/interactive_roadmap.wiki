= Database Schema and Architecture Design for Interactive RoadMap LifeHub App
:sectnums:
:toc:

== Introduction

The Interactive RoadMap LifeHub App uses a modular database design to store core user data, role-based access control (RBAC) information, and module/plugin data. It is designed to be scalable, using MySQL for relational data and MongoDB for auditing and logging purposes. This document provides an overview of the database architecture and the schema for core tables in MySQL and collections in MongoDB.

== MySQL Database Schema

The relational database in MySQL handles core system data, such as users, roles, modules, and plugins. Each table is designed with scalability and modularity in mind, allowing for expansion as new features or modules are added.

== Sample ER:
![ER](https://github.com/user-attachments/assets/0ea7d3dd-268d-40af-a048-304fbaa300d7)


=== Core Tables

==== users
This table stores information for all registered users, including authentication details and role assignment.

| Column        | Data Type     | Constraints              |
|---------------|---------------|--------------------------|
| id            | BIGINT (PK)   | Auto-increment, Primary Key |
| name          | VARCHAR(255)  | Not Null                 |
| email         | VARCHAR(255)  | Unique, Not Null         |
| password      | VARCHAR(255)  | Not Null                 |
| role_id       | BIGINT (FK)   | Foreign Key to `roles` table |
| created_at    | TIMESTAMP     | Default Current Timestamp |
| updated_at    | TIMESTAMP     | On Update Current Timestamp |

==== roles
This table defines the various user roles in the system, such as admin, teacher, student, and developer. Each role determines the level of access a user has within the application.

| Column        | Data Type     | Constraints              |
|---------------|---------------|--------------------------|
| id            | BIGINT (PK)   | Auto-increment, Primary Key |
| role_name     | VARCHAR(255)  | Not Null, Unique          |
| created_at    | TIMESTAMP     | Default Current Timestamp |
| updated_at    | TIMESTAMP     | On Update Current Timestamp |

==== modules
The modules table tracks all modules installed in the system. Each module is either active or inactive, depending on its current state.

| Column        | Data Type     | Constraints              |
|---------------|---------------|--------------------------|
| id            | BIGINT (PK)   | Auto-increment, Primary Key |
| module_name   | VARCHAR(255)  | Not Null, Unique          |
| status        | ENUM('active', 'inactive') | Not Null    |
| created_at    | TIMESTAMP     | Default Current Timestamp |
| updated_at    | TIMESTAMP     | On Update Current Timestamp |

==== plugins
The plugins table tracks the plugins installed by users. Plugins interact with both the backend and frontend to extend the system's functionality.

| Column        | Data Type     | Constraints              |
|---------------|---------------|--------------------------|
| id            | BIGINT (PK)   | Auto-increment, Primary Key |
| plugin_name   | VARCHAR(255)  | Not Null, Unique          |
| version       | VARCHAR(50)   | Not Null                 |
| status        | ENUM('active', 'inactive') | Not Null    |
| created_at    | TIMESTAMP     | Default Current Timestamp |
| updated_at    | TIMESTAMP     | On Update Current Timestamp |

==== plugin_logs
This table stores activity logs related to plugin management (e.g., installation, activation, and deactivation).

| Column        | Data Type     | Constraints              |
|---------------|---------------|--------------------------|
| id            | BIGINT (PK)   | Auto-increment, Primary Key |
| plugin_name   | VARCHAR(255)  | Not Null                 |
| action        | ENUM('installed', 'activated', 'deactivated') | Not Null |
| timestamp     | TIMESTAMP     | Default Current Timestamp |

=== Relationships Between Tables

- **users.role_id** references **roles.id** (Foreign Key): Each user is assigned a role.
- **modules** and **plugins** are independent but may interact depending on how plugins extend modules.
  
== MongoDB Collections

MongoDB is used to store audit logs for all CRUD operations across the system. This enables the platform to maintain detailed records of data changes for security and auditing purposes.

### CRUD_logs Collection
This collection logs all Create, Read, Update, and Delete operations performed on the MySQL tables.

| Field         | Data Type     | Description                               |
|---------------|---------------|-------------------------------------------|
| _id           | ObjectId      | Auto-generated primary key                |
| operation     | String        | Type of CRUD operation (Create, Read, Update, Delete) |
| table         | String        | The table on which the operation was performed |
| old_data      | Object        | The data before the operation (for updates and deletes) |
| new_data      | Object        | The data after the operation (for inserts and updates) |
| user_id       | String        | The ID of the user performing the operation |
| timestamp     | Date          | The time when the operation occurred       |

### Example CRUD Log Entry
```json
{
  "_id": ObjectId("60d5fdd9e06d88e3b2c9a1d5"),
  "operation": "update",
  "table": "users",
  "old_data": {
    "name": "John Doe",
    "email": "johndoe@example.com"
  },
  "new_data": {
    "name": "John Doe",
    "email": "john.doe@newmail.com"
  },
  "user_id": "1",
  "timestamp": "2024-09-15T12:30:00Z"
}
```

== Entity Relationship Diagram (ERD)

The following diagram illustrates the relationships between key entities in the MySQL database:

## [plantuml] @startuml entity users { *id: BIGINT (PK)

name: VARCHAR(255) email: VARCHAR(255) password: VARCHAR(255) role_id: BIGINT (FK) created_at: TIMESTAMP updated_at: TIMESTAMP }

## entity roles { *id: BIGINT (PK)

role_name: VARCHAR(255) created_at: TIMESTAMP updated_at: TIMESTAMP }

## entity modules { *id: BIGINT (PK)

module_name: VARCHAR(255) status: ENUM created_at: TIMESTAMP updated_at: TIMESTAMP }

## entity plugins { *id: BIGINT (PK)

plugin_name: VARCHAR(255) version: VARCHAR(50) status: ENUM created_at: TIMESTAMP updated_at: TIMESTAMP }

## entity plugin_logs { *id: BIGINT (PK)

plugin_name: VARCHAR(255) action: ENUM timestamp: TIMESTAMP }

users ||--o{ roles users ||--o{ plugin_logs roles ||--o{ modules modules ||--o{ plugins @enduml

== Data Storage Strategy

The system uses two databases: MySQL for relational data and MongoDB for logging and auditing purposes.

* MySQL stores core, relational data such as users, roles, modules, and plugins. This ensures data integrity and supports complex queries, foreign keys, and indexing.
* MongoDB stores audit logs of CRUD operations. This allows for flexibility in logging and enables the storage of large amounts of data with a schema-less design.
Data Backup Plan
* MySQL: Daily backups using mysqldump or automated cloud backups for production.
* MongoDB: Automated backups using MongoDB Atlas or a similar service, with snapshots taken at regular intervals.
== Scalability Considerations

* Horizontal Scaling:

MySQL can be scaled horizontally using read replicas, and data can be sharded across different nodes as needed.
MongoDB is designed for horizontal scaling and can scale easily with sharding and replica sets.
* Vertical Scaling:

Both databases can be vertically scaled by upgrading to higher-performance cloud instances (e.g., AWS RDS for MySQL, MongoDB Atlas).
* Data Partitioning:

For MySQL, partitioning the users and modules tables may be necessary as the number of users grows.
== Conclusion

The database architecture for the Interactive RoadMap LifeHub App is designed to be scalable, secure, and modular. MySQL provides relational data storage for core system functionality, while MongoDB ensures detailed logging of all CRUD operations for auditing purposes. This hybrid approach ensures both performance and traceability, enabling long-term scalability as the platform grows.