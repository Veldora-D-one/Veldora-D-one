# CONSUPE — Library Management System

## 1. Project Overview

CONSUPE is a web-based Library Management System designed to digitize and organize library operations.

The platform provides a centralized system for managing bibliographic records, physical book copies, library users, borrowing operations, returns, reservations, and administrative activities.

The application follows a client-server architecture, with a React frontend communicating with a Symfony backend through REST APIs.

The project was structured using separate frontend and backend repositories.

**Project status:** Final testing and client acceptance.

## 2. My Role and Contributions

I independently handled the overall system design and contributed to the frontend implementation and backend integration.

My responsibilities included:

- **System architecture and design:** Designed the overall system structure and modeled its main components and interactions.
- **UML modeling:** Worked on the functional and structural representation of the application, including use cases, workflows, class relationships, components, and deployment architecture.
- **Frontend development:** Developed the initial React interfaces.
- **Backend integration:** Integrated Symfony API endpoints with the React application.
- **Authentication:** Worked on integrating OTP-based authentication.
- **Data retrieval:** Connected frontend components to backend endpoints to retrieve application data.
- **Team collaboration:** Coordinated frontend and backend integration with other developers.

Another developer subsequently improved the initial interface implementation as the project evolved.

## 3. System Architecture

The application follows a layered client-server architecture.

The React frontend provides the user interface, while the Symfony backend exposes REST APIs and organizes application logic into specialized services.

Doctrine ORM provides the persistence layer between the Symfony application and MySQL.

```mermaid
graph TD
    USER[Library User]
    LIB[Librarian]
    ADMIN[Administrator]

    FE[React Frontend]
    API[Symfony REST API]

    AUTH[Authentication Service]
    USERS[User Service]
    BOOKS[Book Management]
    LOANS[Borrowing Service]
    RES[Reservation Service]
    SAN[Sanctions Service]
    NOTIF[Notification Service]
    REPORT[Reports Service]

    ORM[Doctrine ORM]
    DB[(MySQL Database)]

    USER --> FE
    LIB --> FE
    ADMIN --> FE

    FE --> API

    API --> AUTH
    API --> USERS
    API --> BOOKS
    API --> LOANS
    API --> RES
    API --> SAN
    API --> NOTIF
    API --> REPORT

    AUTH --> ORM
    USERS --> ORM
    BOOKS --> ORM
    LOANS --> ORM
    RES --> ORM
    SAN --> ORM
    NOTIF --> ORM
    REPORT --> ORM

    ORM --> DB
```

*This is a high-level logical representation of the system architecture.*

## 4. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | PHP / Symfony |
| API | REST |
| ORM | Doctrine |
| Database | MySQL |
| Authentication integration | OTP |
| Architecture | Client-server, separate repositories |

## 5. Functional Scope

The system is organized around three main user roles.

### Administrator

The administrator is responsible for account administration and monitoring library operations.

The documented capabilities include:
- Account administration.
- Viewing statistics.
- Generating reports.

### Librarian

The librarian manages the day-to-day library operations.

The documented capabilities include:
- Registering and managing books.
- Managing physical book copies.
- Registering and managing library users.
- Consulting the catalogue.
- Recording borrowing and return operations.
- Managing reservations.
- Managing sanctions.
- Generating reports and statistics.

### Library User

Library users interact with the catalogue and their borrowing activities.

The documented capabilities include:
- Searching for books.
- Checking book availability.
- Reserving unavailable books.
- Consulting borrowing history.
- Receiving notifications.

## 6. Borrowing and Return Workflow

One of the central business processes modeled in the system is the borrowing and return lifecycle.

The documented workflow includes the following stages:

1. **Authentication:** The librarian authenticates through the application.
2. **Book identification:** A barcode or QR code is scanned to identify the physical copy.
3. **Availability verification:** The system checks whether the copy is available.
4. **User eligibility:** The system checks the user's account, existing loans, sanctions, and borrowing conditions.
5. **Loan registration:** If the user is eligible, the borrowing operation is recorded.
6. **Due-date calculation:** The system determines the expected return date.
7. **Copy status update:** The physical copy is marked as borrowed.
8. **Reminders:** Notifications and reminders can be scheduled.

During returns, the system checks whether the book was returned on time. Late returns can trigger sanctions according to the library's management rules.

The UML activity diagram also models the reservation path when a requested book is unavailable.

## 7. Data Modeling

The class diagram defines the principal entities used by the application.

Some of the important entities include:

| Entity | Responsibility |
|---|---|
| Utilisateur | Represents people using the system |
| Role | Defines user roles and permissions |
| Ouvrage | Represents a bibliographic book record |
| Exemplaire | Represents an individual physical copy |
| Emprunt | Records borrowing transactions |
| Reservation | Manages reservation requests |
| Sanction | Records sanctions associated with users |
| Notification | Manages reminders and user notifications |
| Rapport | Represents generated reports and statistics |
| Categorie | Organizes books into categories |

An important modeling decision is the separation between an **Ouvrage** (book record) and an **Exemplaire** (physical copy).

This allows one bibliographic record to have multiple physical copies, each with its own availability and borrowing status.

## 8. Development and Integration

The frontend and backend were maintained in separate repositories.

The React application communicates with the Symfony backend through REST APIs.

My contribution focused on the initial interface development, authentication integration, and connecting frontend components to backend data endpoints.

I also worked on the overall architecture and system modeling, helping establish the structure used to guide implementation.

## 9. Project Status

CONSUPE has progressed to its final testing and client-acceptance stage.

The project has not yet completed formal client acceptance and final handover.

## 10. Engineering Lessons

This project strengthened my experience in:

- Designing software systems before implementation.
- Modeling business processes using UML.
- Structuring applications with separate frontend and backend repositories.
- Integrating React applications with Symfony REST APIs.
- Working with authentication and OTP workflows.
- Modeling relationships between bibliographic records and physical inventory.
- Understanding complex business workflows such as borrowing, returns, reservations, and sanctions.
- Collaborating with other developers during implementation and refinement.

## 11. Project Reflection

CONSUPE was an opportunity to take responsibility for the overall system design while contributing to frontend development and backend integration.

A particularly important aspect of the project was translating library operations into a structured software model. The UML documentation helped define the actors, business processes, data relationships, application components, and deployment structure.

The experience also reinforced the importance of collaboration and continuous improvement. The initial interfaces were later refined by another developer, demonstrating that software quality depends on iteration across architecture, implementation, and user experience.

The project is currently approaching its final testing and client-acceptance stage.
