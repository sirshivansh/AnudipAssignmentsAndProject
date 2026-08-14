# 🖥️ Eclipse IDE Setup & Run Guide — Smart Library Management System

This guide provides step-by-step instructions on how to import, build, execute, and test the **Smart Library Management System** using **Eclipse IDE**.

---

## 📋 Prerequisites

Before opening the project in Eclipse IDE, ensure you have:

1. **Eclipse IDE**:
   - Eclipse IDE for Enterprise Java and Web Developers (or Eclipse IDE for Java Developers).
   - Built-in **Maven (m2e)** support (included by default in modern Eclipse versions).
2. **Java Development Kit (JDK)**:
   - **JDK 11** or higher installed and configured in Eclipse.
3. **MySQL Database**:
   - MySQL Server 8.x running on `localhost:3306`.
   - Default DB user: `root` | password: `root` (configured in [DbConnection.java](file:///c:/ANP-D6594/WORKSPACED6594/AnudipAssignmentsAndProject/smart_library_system/src/main/java/com/shivansh/org/util/DbConnection.java)).

---

## 📥 Step 1: Import Maven Project into Eclipse

1. Launch **Eclipse IDE** and select your workspace directory.
2. Click **`File` ➔ `Import...`** from the top menu bar.
3. In the Import wizard:
   - Expand the **`Maven`** folder.
   - Select **`Existing Maven Projects`** and click **`Next >`**.
4. Click **`Browse...`** next to *Root Directory* and select the project root directory (`smart_library_system`).
5. Eclipse will scan and detect `pom.xml`. Ensure `/pom.xml com.shivansh.org:smart-library-system:0.0.1-SNAPSHOT` is checked.
6. Click **`Finish`**.
7. Wait a few seconds while Eclipse imports the project and builds workspace dependencies.

---

## ⚙️ Step 2: Verify Java JDK Configuration

1. In Eclipse **Package Explorer**, right-click the `smart-library-system` project ➔ **`Properties`**.
2. Navigate to **`Java Build Path`** ➔ select the **`Libraries`** tab.
3. Ensure **`JRE System Library`** points to **JavaSE-11** (or JDK 11+).
4. If it shows an unbound or incorrect JDK:
   - Select `JRE System Library` ➔ click **`Edit...`**.
   - Choose **`Execution environment`** (JavaSE-11) or **`Workspace default JRE`** (JDK 11+).
   - Click **`Finish`**.
5. Select **`Java Compiler`** from the left panel:
   - Ensure **`Compiler compliance level`** is set to **`11`** (or higher).
6. Click **`Apply and Close`**.

---

## 🗄️ Step 3: Database Setup

The application features an **automatic schema migration engine** in [DbConnection.java](file:///c:/ANP-D6594/WORKSPACED6594/AnudipAssignmentsAndProject/smart_library_system/src/main/java/com/shivansh/org/util/DbConnection.java).

1. Ensure MySQL Server is running on port `3306`.
2. When you run the application for the first time, it will automatically:
   - Create the `smart_library_system` database schema if missing.
   - Create the `books`, `members`, and `transactions` tables.
   - Seed sample initial books and admin account.
3. *(Optional)* If you prefer to manually initialize the database:
   - Open [schema.sql](file:///c:/ANP-D6594/WORKSPACED6594/AnudipAssignmentsAndProject/smart_library_system/schema.sql) in Eclipse or MySQL Workbench and execute it against your MySQL server.

---

## ▶️ Step 4: Run the Application in Eclipse

### Method A: Direct Execution (Recommended)

1. In Eclipse **Package Explorer**, expand:
   `src/main/java` ➔ `com.shivansh.org.view` ➔ **[Dashboard.java](file:///c:/ANP-D6594/WORKSPACED6594/AnudipAssignmentsAndProject/smart_library_system/src/main/java/com/shivansh/org/view/Dashboard.java)**.
2. Right-click **`Dashboard.java`**.
3. Select **`Run As` ➔ `1 Java Application`**.
4. The application will start in the Eclipse **Console Window** (located at the bottom of the screen).
5. You can now interact with the CLI menu directly inside the Eclipse Console by typing options and pressing `Enter`.

### Method B: Run via Maven Exec Goal

1. Right-click project `smart-library-system` ➔ **`Run As` ➔ `Maven build...`**.
2. In the **Goals** field, enter:
   ```text
   exec:java
   ```
3. Click **`Run`**.

---

## 🧪 Step 5: Run Unit Tests in Eclipse

1. In **Package Explorer**, expand `src/test/java`.
2. Right-click `src/test/java` (or any individual `*Test.java` file).
3. Select **`Run As` ➔ `JUnit Test`**.
4. View test progress and results in the **JUnit View** tab in Eclipse.

---

## 🔄 Step 6: Maven Update & Refresh in Eclipse

If you experience classpath issues or red error markers in Eclipse:

1. Right-click project `smart-library-system`.
2. Select **`Maven` ➔ `Update Project...`** (or shortcut **`Alt + F5`**).
3. Select `smart-library-system`, check **`Force Update of Snapshots/Releases`**, and click **`OK`**.

---

## 🔑 Login Credentials

Once the system dashboard prompt appears in the Eclipse Console:

| Role | Username / Email | Password | Access Level |
|---|---|---|---|
| **Admin** | `admin` | `123` | Full admin management, reports, metrics, book CRUD |
| **Member (Student)** | `shivnsh01@gmail.com` | `password123` | Borrow limit: **5 books** |
| **Member (Faculty)** | `jane.smith@example.com` | `password123` | Borrow limit: **10 books** |

---

## 🚨 Troubleshooting Common Eclipse Issues

### 1. ANSI Color Escape Sequences in Console
- **Symptom**: You see characters like `[31m` or `[34m` in the Eclipse Console.
- **Solution**: Install the **ANSI Escape in Console** Eclipse plugin:
  - Go to `Help` ➔ `Eclipse Marketplace...`
  - Search for `ANSI Escape in Console`
  - Click `Install` and restart Eclipse.

### 2. `Communications link failure` (MySQL Error)
- **Symptom**: Exception thrown while running `Dashboard.java` attempting to connect to MySQL.
- **Solution**: Check that MySQL Server is running on port `3306` and credentials in `DbConnection.java` match your MySQL password.

### 3. Build path specifies execution environment JRE-1.1 or mismatched JDK
- **Symptom**: Compiler warning/error regarding Java version.
- **Solution**: Right-click project ➔ `Properties` ➔ `Java Build Path` ➔ `Libraries` ➔ Update `JRE System Library` to JDK 11+.
