# JEMBA — Web & Mobile Platform

## 1. Project Overview

JEMBA is a web and mobile platform designed to connect blue-collar professionals with potential clients.

The platform allows clients to discover service providers, explore their profiles, and manage service requests. Professionals can manage their profiles and service-related activities, while administrators oversee platform operations.

The system consists of a Flutter mobile application, a web application, and a Symfony backend exposing REST APIs.

**Project status:** Ongoing development. Google Play testing and review are in progress, and payment integration remains under development. The application has not yet been publicly launched.

## 2. My Contributions

I contributed to the development of the platform, with significant responsibility for backend functionality, API development, application features, and integration workflows.

My implemented areas included:

- **Authentication and account management:** Registration, authentication, OTP-based account verification, and account management.
- **Role-based access control:** Client, service provider, and administrator roles, with permissions appropriate to each role.
- **Profile management:** User and service-provider profile functionality.
- **Service discovery:** Categories, service listings, search, and filtering.
- **Service requests:** Functionality for clients to request services.
- **Booking management:** Managing service requests and bookings.
- **Notifications:** Application notification functionality.
- **Administration:** Administrative tools for managing platform data and operations.
- **Backend development:** REST API endpoints, database structures, request validation, and business logic.
- **Payment integration work:** Paymooney integration and webhook-related development.

## 3. Architecture Overview

The platform follows a client-server architecture. The mobile and web applications communicate with the Symfony backend through REST APIs.

```mermaid
graph TD
    CLIENT[Client]
    PROVIDER[Service Provider]
    ADMIN[Administrator]

    WEB[Web Application]
    MOBILE[Flutter Mobile App]

    API[Symfony Backend]
    AUTH[Authentication and OTP]
    USERS[User and Profile Management]
    SERVICES[Categories and Listings]
    BOOKINGS[Requests and Bookings]
    NOTIFY[Notifications]
    PAYMENT[Payment Integration]
    DB[(Database)]

    CLIENT --> WEB
    PROVIDER --> WEB
    ADMIN --> WEB

    CLIENT --> MOBILE
    PROVIDER --> MOBILE

    WEB --> API
    MOBILE --> API

    API --> AUTH
    API --> USERS
    API --> SERVICES
    API --> BOOKINGS
    API --> NOTIFY
    API --> PAYMENT

    AUTH --> DB
    USERS --> DB
    SERVICES --> DB
    BOOKINGS --> DB
    NOTIFY --> DB
    PAYMENT --> DB
```

*The diagram represents the main logical components, not a complete deployment topology.*

## 4. Technology Stack

| Area | Technology |
|---|---|
| Backend | PHP, Symfony |
| Mobile application | Flutter |
| Web application | Web client |
| API communication | REST APIs |
| Authentication | OTP verification |
| Payment provider | Paymooney |
| Backend architecture | Role-based access control |

## 5. Core Features

### Authentication and User Management
The platform supports different user roles, including clients, service providers, and administrators.

Registration and authentication workflows include OTP-based account verification. Access to application functionality is controlled through role-based permissions.

### Service Discovery
Clients can browse service categories, view available listings, and search or filter service providers.

### Service Requests and Booking Management
The platform provides workflows for clients to request services and manage related bookings.

### Administration
Administrative functionality supports the management of platform users and application data.

### Payment Integration
Paymooney was selected for payment processing. Integration and webhook-related development form part of the payment workflow, but the complete payment integration is still ongoing.

## 6. Engineering Challenges

### Coordinating Multiple User Roles

The platform serves clients, service providers, and administrators. Each role requires different permissions and access to different application features.

Implementing role-based access control helped structure these permissions and keep role-specific functionality within the appropriate boundaries.

### Maintaining Consistency Across Applications

The platform has both web and mobile clients. Exposing functionality through REST APIs provides a shared backend interface for these applications.

### Account Verification

OTP-based verification adds an additional step to account registration and authentication workflows.

### Payment Integration

Integrating an external payment provider requires more than initiating payment requests. The application must also handle payment-related events and webhook processing reliably.

This part of the project remains in progress.

## 7. Testing and Release Status

The project is still going through its release process.

The Android application is undergoing Google Play testing and review. The closed-testing process requires recruiting testers who must remain enrolled for two weeks and open the application at least three times per week.

Payment integration also remains incomplete.

For these reasons, JEMBA is presented as an ongoing development project rather than a publicly launched product.

## 8. Engineering Lessons

Working on JEMBA provided practical experience in:

- Designing and implementing REST API-driven applications.
- Structuring backend functionality around multiple user roles.
- Implementing OTP-based authentication.
- Building service discovery and booking workflows.
- Integrating backend functionality with a Flutter application.
- Developing administrative functionality.
- Working with third-party payment integration and webhook workflows.
- Preparing a mobile application for its release process.

## 9. Skills Demonstrated

**Backend Engineering**
- PHP
- Symfony
- REST API development
- Database design
- Request validation
- Role-based access control
- Authentication and authorization

**Application Development**
- Flutter
- API integration
- Client-server architecture

**Integration**
- OTP verification
- Paymooney payment integration
- Webhook development

**Software Engineering**
- Feature development
- Application architecture
- Backend business logic
- Testing and release preparation

## 10. Project Reflection

JEMBA represents practical experience building a multi-role service marketplace across web and mobile platforms.

Beyond implementing individual features, the project involved connecting authentication, service discovery, booking workflows, administration, and external integrations into a coherent application.

The project is still progressing toward public release, with payment integration and the mobile application release process remaining important milestones.
