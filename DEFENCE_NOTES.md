# Project Defence Notes

## Attendance workflow

A lecturer starts an attendance session. The server creates a random 64-character token with an expiry, and the QR code contains a link carrying that token. A student scans the code, signs in, and the server validates the request before recording attendance.

## Server-side validation

The scan workflow checks that the token exists, the session is open and within its time window, the student is registered for the course, and the student has not already submitted attendance. Optional location validation uses the Haversine distance calculation. Attendance is marked present or late based on the configured time rule.

## Security mechanisms

- `password_hash` and `password_verify` for password storage and verification
- PDO prepared statements to reduce SQL injection risk
- Output escaping to reduce cross-site scripting risk
- CSRF tokens on POST forms
- Session ID regeneration at login
- Role-based access checks
- Lecturer ownership checks for sessions
- A unique `(session_id, student_id)` constraint to prevent duplicate records

## Attendance calculation

Attendance percentage = `(present + late) / total sessions held for the course × 100`.

A student below the administrator-configured threshold (75% by default) receives a dashboard alert and notification. The system does not predict grades.

## Likely defence questions

**Can a student share a QR code with a friend?** The other student must sign in with their own account, be registered for the course and, when enabled, be within the configured distance. Account sharing remains a limitation; biometric verification or device binding could be explored as future work.

**Why not fully trust browser GPS?** Browser location can be spoofed. It is a deterrent and supporting signal, not proof of physical presence.

**What are the limitations?** Attendance currently counts all sessions of a course, including sessions before a student registered. PDF export uses the browser print dialog, and email notifications are not implemented.

## Future work

- Rotating QR codes
- Email and SMS alerts
- Device binding
- Docker-based deployment
