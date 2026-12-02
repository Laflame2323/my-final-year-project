# Smart QR-Code Attendance Management System

A PHP and MySQL web application for managing student attendance with time-limited QR-code sessions. The system provides separate dashboards for administrators, lecturers and students, with attendance records, reporting and analytics.

> **Academic project:** This repository contains the source code and database files for a final-year Computer Science project. Review and test the application in a local development environment before using it with real student data.

## Main features

- Role-based access for administrators, lecturers and students
- Student self-registration and account management
- Department, course, lecturer and student management
- Lecturer-created attendance sessions with expiring QR codes
- Student QR scanning and server-side attendance validation
- Duplicate-scan prevention and present/late status handling
- Optional location-distance validation
- Attendance history, reports, CSV export and analytics
- Attendance percentage alerts and notifications

## Technology stack

- **Backend:** PHP (PDO)
- **Database:** MySQL / MariaDB
- **Frontend:** HTML, CSS, Bootstrap 5 and JavaScript
- **Charts:** Chart.js
- **QR codes:** QRCode.js and html5-qrcode
- **Local development:** XAMPP (Apache + MySQL)

Some frontend libraries are loaded from public CDNs, so an internet connection is required for those assets unless you download and host them locally.

## Requirements

- PHP 8.0 or later with PDO MySQL enabled
- MySQL 5.7+ or a compatible MariaDB release
- Apache or another PHP-enabled web server
- A modern browser

## Installation (XAMPP on Windows)

1. Clone or download this repository into `C:\xampp\htdocs\attendance-system`.
2. Start **Apache** and **MySQL** from the XAMPP Control Panel.
3. Open phpMyAdmin at `http://localhost/phpmyadmin`.
4. Create a database named `attendance_system` (or import `database/attendance_system.sql`, which creates the database if needed).
5. If your local MySQL credentials differ from the defaults, set the environment variables `DB_HOST`, `DB_NAME`, `DB_USER` and `DB_PASS` for Apache/PHP. The defaults are `localhost`, `attendance_system`, `root` and an empty password for a standard local XAMPP setup.
6. Visit `http://localhost/attendance-system/setup.php` and create the first administrator account.
7. **Delete `setup.php` from the project directory immediately after creating the administrator.**
8. Sign in at `http://localhost/attendance-system/login.php`.

### Optional sample data

To populate the application with demonstration records, import `database/sample_data.sql` into the `attendance_system` database after importing the main schema. The sample dataset includes demonstration users, courses, students and past attendance sessions.

| Role | Demo login | Demo password |
|---|---|---|
| Lecturer | `amina.bello@uni.test` (or staff no. `STF001`) | `Lecturer123` |
| Student | `chidi.eze@student.test` (or reg. no. `CSC/2022/001`) | `Student123` |
| Admin | Create through `setup.php` | Set during setup |

These are public demonstration credentials. Do not use them in a live deployment or with real student information.

## Running a QR attendance demonstration

1. Sign in as a lecturer and start an attendance session.
2. Display the generated QR code.
3. Open the application on a phone connected to the same Wi-Fi network as the computer. Use the computer's LAN IP address rather than `localhost`.
4. Scan the QR code and sign in as a registered student.
5. Confirm the attendance result in the lecturer's live session view or attendance records.

For camera access and browser geolocation, browsers generally require a secure context (HTTPS), except for localhost. For testing across devices, use a properly configured HTTPS development tunnel or HTTPS server. Do not expose a development XAMPP server directly to the public internet.

## Security notes

The application uses password hashing and verification, PDO prepared statements, output escaping, CSRF checks, session ID regeneration at login, role checks and a database uniqueness constraint to reduce duplicate attendance records. Location checks rely on browser-provided coordinates and should be treated as a deterrent rather than proof of a student's physical location.

Before any production use, conduct a security review, configure HTTPS, use a dedicated least-privilege database account, remove setup/demo data, disable verbose error display, back up the database and test all workflows. Do not commit real credentials, personal student records or production database exports.

## Project structure

```text
attendance-system/
├── admin/          # Administrator pages
├── assets/         # CSS, JavaScript and images
├── config/         # Database configuration
├── database/       # Schema and optional sample data
├── includes/       # Shared authentication and application logic
├── lecturer/       # Lecturer dashboard and session tools
├── student/        # Student dashboard and attendance tools
├── index.php
├── login.php
├── register.php
└── setup.php       # Delete after initial administrator setup
```

## Documentation

- [`DEFENCE_NOTES.md`](DEFENCE_NOTES.md) — application workflow, security design, attendance calculation, limitations and likely project-defence questions.

## License

No license has been specified yet. All rights remain with the project author unless a license is added.
