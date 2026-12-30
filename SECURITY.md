Security Policy — Good News Campus Connect

1. Purpose

The security of Good News Campus Connect and its users is important.

This document explains how security issues should be reported and how the project approaches application security.

2. Supported Versions

Security updates will primarily target the latest actively maintained version of the project.

3. Reporting a Vulnerability

If you discover a security vulnerability, please report it privately to the project maintainer.

Do not publish sensitive vulnerability details before the issue has been investigated.

A report should include:

- A description of the vulnerability.
- The affected page or feature.
- Steps to reproduce the issue.
- Potential impact.
- Screenshots or technical evidence where appropriate.

Do not include real passwords, private user records or secret credentials in reports.

4. Security Measures

The project uses Firebase Authentication and Cloud Firestore.

Security improvements should include:

- Authentication for protected accounts.
- Role-based authorization for customers, providers and administrators.
- Firestore security rules.
- Server-side validation of sensitive operations.
- Input validation and sanitisation.
- Protection of personal information.
- Secure handling of application errors.

5. Administrator Protection

Administrative functions must be restricted to authorised administrators.

A user should never gain administrative privileges simply by editing browser code or changing information stored locally on their device.

Administrative permissions must be verified through trusted backend controls.

6. Firebase Security

Firebase configuration values used in a browser are not a substitute for database security.

Firestore security rules must restrict access to data and operations according to the user's authenticated identity and authorised role.

Never commit private service-account credentials or other secret keys to this public repository.

7. Responsible Disclosure

Security researchers and contributors are expected to:

- Avoid accessing other users' private information.
- Avoid disrupting the live platform.
- Avoid destructive testing without permission.
- Report findings responsibly.

8. Response Process

Reported vulnerabilities should be reviewed by the project maintainer.

Where appropriate, fixes will be developed, tested and deployed.

9. Ongoing Improvements

Security is an ongoing process. The project will continue improving its authentication, authorisation, database protection and application reliability as development progresses.
