# Gym Membership Management System

A Java console application for managing gym memberships, users, merchandise and workout classes. The application uses PostgreSQL for persistent storage and provides different functionality based on user roles.

## Technologies

- Java 25
- PostgreSQL
- JDBC
- Maven
- BCrypt
- Git and GitHub

## User Roles

| Role | Functionality |
| --- | --- |
| Admin | Manage users, trainers, merchandise, workout classes, revenue and reports |
| Trainer | Manage workout classes, purchase memberships and browse merchandise |
| Member | Purchase memberships, browse classes and merchandise, and view membership expenses |

## Features

- User registration and authentication
- BCrypt password hashing
- Role-based access control
- Membership management
- Merchandise inventory management
- Workout class scheduling
- Revenue calculations
- Report exporting
- Application logging and input validation

## Application Architecture

```mermaid
flowchart TD
    A[Console Menus] --> B[Service Classes]
    B --> C[Data Access Objects]
    C --> D[JDBC]
    D --> E[(PostgreSQL)]
```

The application separates user interaction, business logic and database operations using a layered architecture.

## Database Design

```mermaid
erDiagram
    USERS ||--o{ MEMBERSHIPS : purchases
    USERS ||--o{ WORKOUT_CLASSES : teaches
    MERCHANDISE {
        int merchandise_id PK
        string product_name
        string type
        decimal price
        int stock_level
    }
```

## Running Locally

### Requirements

- Java 25
- Maven
- PostgreSQL

### Setup

1. Clone the repository and open it in IntelliJ IDEA.
2. Create a PostgreSQL database named `gym_management`.
3. Execute the SQL statements in `database/schema.sql`.
4. Copy `application.properties.example` to `application.properties` in `src/main/resources`.
5. Enter your local database credentials.
6. Reload the Maven dependencies.
7. Run `Main.java`.

The first registered user is assigned the administrator role.

Database credentials are excluded from version control.

## Future Improvements

- Automated unit and integration testing
- Graphical user interface
- Workout class booking
- Additional reporting functionality

## Contributors

- [Megan Hickey](https://github.com/meganhickey)
- [Victoria Leigh Smith](https://github.com/VictoriaLeighSmith)
