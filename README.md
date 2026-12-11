# Anudip Assignments & Projects (Java · DSA · JDBC · MySQL)

A structured repository of **Core Java**, **Data Structures & Algorithms (DSA)**, and layered **JDBC/MySQL** database applications developed during the **Anudip Foundation DeepTech Java Training Program**.

---

## Problem Statement

Bridging academic Java syntax to industry-ready backend development requires mastering both algorithmic problem solving (Collections, Comparators, Strings, Generics, OOP) and clean multi-layer database architecture (Controller → Service → DAO → MySQL) without mixing SQL directly into UI code.

## Solution

This repository organizes foundational Java/DSA drills alongside two complete layered Maven applications:
1. **DSA & Core Java Practice (`DSA/`):** Topic-wise implementations of sorting, frequency counting, `Comparable` vs `Comparator`, `HashMap`/`HashCode`/`Equals`, `Set`, Generics, Iterators, and String internals.
2. **Online Food Plaza (`onlinefoodplaza/`):** Console food ordering application implementing strict MVC + DAO layering with MySQL.
3. **Smart Library System (`smart_library_system/`):** Full-featured capstone library management platform with SHA-256 password hashing, dynamic overdue fine calculation, custom exception hierarchy, and JUnit 4 tests.

---

## Features

- **DSA & Collections Modules (`DSA/`):** Practical examples covering arrays vs collections, custom object sorting, `FailSafe` vs `FailFast` iterators, `StringBuffer` vs `StringBuilder`, and static initialization blocks.
- **Online Food Plaza (`onlinefoodplaza/`):** User registration/login, admin food-item CRUD, customer browsing, cart management, and order booking backed by MySQL.
- **Smart Library System (`smart_library_system/`):**
  - Role-based interactive console dashboard (`Admin` / `Member`)
  - SHA-256 password hashing (`PasswordUtil`) and regex input validation
  - Membership borrow limits and runtime overdue fine calculation
  - Custom exception hierarchy (`LibraryException`, `BookNotFoundException`, `MemberNotFoundException`, `TransactionException`, `ValidationException`)

---

## Technology Stack

| Component | Technology |
| :--- | :--- |
| **Language** | Java (Java 11+ / Java 17+) |
| **Build & Formatting** | Apache Maven (`pom.xml`), `exec-maven-plugin`, Spotless Maven Plugin |
| **Database & Persistence** | MySQL 8.x, JDBC (`mysql-connector-j`) |
| **Testing** | JUnit 4 (`4.13.2` in `smart_library_system`) & JUnit 3 (`3.8.1` in `onlinefoodplaza`) |

---

## System Architecture

```mermaid
flowchart TB
    subgraph DSA["DSA & Core Java Module"]
        D1["Collections · Comparators · Generics · Strings"]
    end
    subgraph LayeredApps["Layered Java Applications (onlinefoodplaza & smart_library_system)"]
        View["View Layer (Console Dashboard)"] --> Ctrl["Controller Layer (Request Routing)"]
        Ctrl --> Svc["Service Layer (Business Logic & Validation)"]
        Svc --> DAO["DAO Layer (JDBC Interfaces & Impls)"]
        DAO --> DB[("MySQL 8.x Database")]
        DTO["DTO / Model Layer"] -.-> Ctrl
        DTO -.-> Svc
        DTO -.-> DAO
    end
```

### Repository Structure

```text
AnudipAssignmentsAndProject/
├── DSA/                        # Core Java & Data Structures practice sessions
│   └── src/
│       ├── arrayfrequency/
│       ├── InterviewPreparation/
│       └── com/anudip/session3..session7/
├── onlinefoodplaza/            # Maven + JDBC + MySQL console food ordering app
└── smart_library_system/       # Final capstone: Maven + MVC/DAO + MySQL + JUnit 4
```

---

## Screenshots

No screenshots are currently committed in this repository (all modules are console/CLI-based Java applications).

---

## Installation

### Prerequisites
- **JDK 11+** (or JDK 17+)
- **Apache Maven 3.6+**
- **MySQL 8.x** running locally (`localhost:3306`)

```bash
git clone https://github.com/sirshivansh/AnudipAssignmentsAndProject.git
cd AnudipAssignmentsAndProject
```

---

## Environment & Database Configuration

Database credentials are configured in the JDBC utility helper (`DbConnection`) inside `onlinefoodplaza` and `smart_library_system` (default local MySQL setup uses `localhost:3306` with `schema.sql` in `smart_library_system`). Ensure MySQL is running and update the JDBC URL/credentials before compiling if your local MySQL password differs.

---

## Usage

### Run Smart Library System (Capstone)

```bash
cd smart_library_system
mysql -u root -p < schema.sql   # Optional — DbConnection also initializes schema
mvn clean compile
mvn exec:java
```

See [smart_library_system/PROJECT_DOCUMENTATION.md](./smart_library_system/PROJECT_DOCUMENTATION.md) and [smart_library_system/RUN_GUIDE.md](./smart_library_system/RUN_GUIDE.md) for detailed walkthroughs.

### Run Online Food Plaza

```bash
cd onlinefoodplaza
mvn clean compile
```

---

## Testing

Run JUnit tests inside the Maven modules:

```bash
# Smart Library System (JUnit 4.13.2)
cd smart_library_system
mvn test

# Online Food Plaza (JUnit 3.8.1)
cd ../onlinefoodplaza
mvn test
```

---

## Deployment

These modules are local CLI/console Maven projects packaged as `jar` artifacts (`mvn package`). They are intended for local execution with a running MySQL server rather than cloud web hosting.

---

## Future Enhancements

- Externalize JDBC connection settings to environment variables or a `config.properties` file.
- Add Spring Boot REST API wrappers over the existing Service and DAO layers.
- Expand JUnit 5 test coverage across `onlinefoodplaza` and `DSA` modules.

---

## Author & Credits

- **Author:** [Shivansh Mishra](https://github.com/sirshivansh) (`AF05068519` — Anudip Foundation Batch `D6594`)
- **License:** [MIT](./LICENSE)
