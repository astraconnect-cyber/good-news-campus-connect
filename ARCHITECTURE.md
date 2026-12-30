Good News Campus Connect — System Architecture

1. Project Overview

Good News Campus Connect is a web-based marketplace designed to connect university students with service providers, job opportunities and campus-based services.

Tagline: Find Services. Find Jobs. Earn While You Study.

The platform is designed to support three main user groups:

- Customers
- Service providers
- Administrators

2. Technology Stack

Technology| Purpose
HTML5| Website structure
CSS3| Layout and visual design
JavaScript| Website functionality
Firebase Authentication| User authentication
Cloud Firestore| Application data storage
GitHub| Source code management
GitHub Pages| Website hosting

3. High-Level Architecture

The application follows a client-side web architecture.

             WEBSITE USERS
                   |
       +-----------+-----------+
       |           |           |
   Customers   Providers   Admins
       |           |           |
       +-----------+-----------+
                   |
          FRONTEND WEBSITE
        HTML / CSS / JavaScript
                   |
          FIREBASE SERVICES
          |                |
     Authentication    Firestore
          |                |
          +--------+-------+
                   |
             APPLICATION DATA

4. Main Application Modules

Customer Module

Designed to allow customers to:

- Create an account and log in.
- Browse available services.
- View service providers.
- Submit service requests.
- Explore job opportunities.
- Access their customer dashboard.

Service Provider Module

Designed to allow providers to:

- Register and access their accounts.
- Create provider profiles.
- Present their services.
- Manage their provider dashboard.
- Receive relevant customer requests.

Administrator Module

The administrative system is intended to support:

- Reviewing provider applications.
- Approving or rejecting submitted information.
- Reviewing job requests before publication or provider access.
- Managing platform activities.

Administrative permissions must be enforced through secure backend rules and authorization checks, not merely by hiding dashboard pages.

5. Project File Structure

The main project files include:

good-news-campus-connect/
│
├── index.html
├── customer.html
├── provider.html
├── customer-dashboard.html
├── provider-dashboard.html
├── admin.html
├── booking.html
├── providers.html
├── provider-profile.html
├── jobs.html
├── about.html
├── contact.html
├── privacy.html
├── terms.html
├── script.js
├── style.css
├── README.md
└── ARCHITECTURE.md

6. Data and Authentication

Firebase Authentication is used for account authentication.

Cloud Firestore is used as the application's database.

The application should use appropriate access rules to ensure:

- Customers can only access information permitted for their accounts.
- Providers cannot access another provider's private information.
- Administrative operations are restricted to authorized administrators.
- Sensitive information is not exposed publicly.

7. Service Request Workflow

The intended service workflow is:

1. A customer browses available services.
2. The customer selects a service or provider.
3. The customer submits a request.
4. The request is stored for processing.
5. The relevant provider receives access to the request when permitted.
6. The request status can be updated as the service progresses.

8. Job Request Workflow

Job submissions are intended to pass through administrative review before being made available to providers.

This helps reduce inappropriate listings and gives administrators control over published opportunities.

9. Deployment

The project is hosted using GitHub Pages.

Live website:

https://astraconnect-cyber.github.io/good-news-campus-connect/

Source repository:

https://github.com/astraconnect-cyber/good-news-campus-connect

10. Security and Reliability

Security is an ongoing development responsibility.

Future reviews should cover:

- Firebase Authentication configuration.
- Firestore security rules.
- Role-based authorization.
- Input validation.
- Protection of administrative operations.
- Safe handling of user information.
- Error handling and application reliability.

No private credentials, passwords or secret API keys should be committed to the public repository.

11. Development Roadmap

Planned areas of improvement include:

- Stronger role-based access control.
- Improved service request management.
- Provider verification and approval.
- Job listing moderation.
- Payment workflow improvements.
- Testing and performance improvements.
- Better documentation and automated quality checks.

12. Project Ownership

The project is maintained in the GitHub repository under the "astraconnect-cyber" account.

Public repository access does not, by itself, transfer ownership or intellectual property rights.

Any collaboration, licensing or ownership changes should be agreed upon in writing by the relevant parties.
