# Security Management System

A console-based Java application that manages accounts using role-based access control (RBAC).

## Features

- Login with `ADMIN`, `OFFICER`, and `USER` roles
- Admin can list, add, and delete accounts
- Officers can view accounts and run security checks
- Passwords are stored as salted PBKDF2 hashes (not plain text)
- Audit logs record successful/failed logins and administrative actions
- Data persistence using `data/users.db` and `data/audit.log`
- Demonstrates interfaces, abstract classes, inheritance, exception handling, and multithreading
- Deadlock-prevention demonstration using a consistent lock order

## Requirements

- JDK 17 or later
- Visual Studio Code (optional)
- Java Extension Pack for VS Code (optional)

## Project Structure

```text
Security-Management-System/
│
├── src/
│   └── securitymanagement/
│       └── Java source files
│
├── out/
├── data/
├── README.md
└── .gitignore
```

## How to Run

### 1. Open the Project

Extract the downloaded ZIP file.

If the extracted folder contains another folder named `Security-Management-System-main`, open the **inner folder** in VS Code.

Make sure your terminal is opened in the folder containing `src`, not the outer downloaded folder.

### 2. Compile the Project

**Windows PowerShell:**

```powershell
mkdir out -Force
javac -d out src/securitymanagement/*.java
```

**Linux / macOS / Git Bash:**

```bash
mkdir -p out
javac -d out src/securitymanagement/*.java
```

### 3. Run the Application

```bash
java -cp out securitymanagement.sms
```

## First Login

On the first run, use the default administrator credentials:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `admin123` |

Immediately create a different administrator account and delete or retire the demo account after confirming the new login works.

## Data Files

The application automatically creates a `data` directory.

- `users.db` — Stores account names, roles, salts, and password hashes.
- `audit.log` — Stores timestamped audit events.

**Note:** Do not commit real users' data or audit logs to GitHub. The `.gitignore` file excludes these files.

## Security Notice

This is an educational/student project designed to demonstrate Java programming and basic security management concepts. It is not intended for production identity or access management systems.
