# Felicity Hope — Deployment and Infrastructure Case Study

## 1. Project Overview

Felicity Hope is a solidarity platform developed to support its intended community and operational needs.

My contribution focused on deploying the application to a Linux VPS, configuring its infrastructure, and resolving environment-related issues that arose during deployment.

My primary responsibility was infrastructure setup, deployment, configuration, and troubleshooting.

## 2. My Responsibilities

- Connecting to and managing the remote Linux VPS through SSH.
- Installing and configuring Docker.
- Building and launching application containers.
- Configuring environment variables.
- Setting up Nginx as a reverse proxy.
- Configuring Cloudflare for domain connectivity.
- Setting up HTTPS and SSL.
- Installing and configuring the MySQL database directly on the VPS.
- Running database migrations and seeding.
- Troubleshooting deployment and environment compatibility issues.

## 3. Architecture Overview

The deployment used Docker for the application, while MySQL was installed directly on the VPS.

```mermaid
graph TD
    USER[User Browser]
    CF[Cloudflare]
    VPS[Linux VPS]
    NGINX[Nginx Reverse Proxy]
    APP[Docker Application Container]
    DB[MySQL Database]

    USER --> CF
    CF --> VPS
    VPS --> NGINX
    NGINX --> APP
    APP --> DB
```

**Architecture details:**

- Cloudflare handled domain connectivity and HTTPS-related configuration.
- Nginx handled incoming requests and reverse proxy routing.
- The application ran inside a Docker container.
- MySQL ran directly on the VPS, outside Docker.
- The application connected to MySQL through the server's database configuration.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Linux VPS | Application hosting |
| Docker | Application containerization |
| Nginx | Reverse proxy |
| Cloudflare | Domain and HTTPS configuration |
| Node.js / Express | Backend technology |
| TanStack Start | Application framework |
| Bun | JavaScript runtime and tooling |
| Prisma ORM | Database access and migrations |
| MySQL 8.0 | Relational database |

## 5. Deployment Workflow

### Infrastructure Preparation

I accessed the VPS through SSH and prepared the server environment.

Docker was installed and configured to support the application's containerized deployment.

### Application Containerization

I built and launched the application containers, configured the necessary environment variables, and ensured that the application could communicate with the database.

### Reverse Proxy Configuration

I configured Nginx to act as a reverse proxy between incoming requests and the application container.

This allowed the application to be accessed through the configured server endpoint without exposing its internal application port directly.

### Domain and HTTPS Configuration

I configured Cloudflare for domain connectivity and HTTPS-related settings.

I also configured the necessary SSL/HTTPS setup for the deployment.

### Database Setup

Unlike the application, the MySQL database was not containerized.

I installed and configured MySQL directly on the VPS, then handled database initialization using Prisma migrations and seeding.

## 6. Technical Challenges

### Deployment Environment Adaptation

The application was initially designed around a Cloudflare deployment environment.

However, the deployment target required adapting the application to run on a traditional Linux VPS.

This meant configuring the server, application containers, reverse proxy, environment variables, and database connectivity to work together in the new environment.

### Database Seeding Compatibility

During deployment, database seeding failed because of a JavaScript runtime version compatibility issue involving the server environment.

I investigated the issue and modified the seeding setup to make it compatible with the deployment environment.

This reinforced the importance of testing database initialization and runtime compatibility outside the local development environment.

## 7. Outcome

The application was successfully deployed to the VPS and handed over to the client.

The deployment involved configuring the server infrastructure, containerizing the application, establishing reverse proxy routing, configuring HTTPS, and resolving database initialization issues.

This experience gave me practical exposure to the infrastructure and operational side of deploying web applications.

## 8. Engineering Lessons

- Application deployment requires more than simply running application containers.
- Local development environments can differ significantly from remote server environments.
- Runtime and dependency compatibility must be considered during deployment.
- Database migrations and seeding need to be tested independently.
- Reverse proxies help separate public request handling from internal application services.
- Infrastructure configuration is an important part of delivering a working application.

## 9. Skills Demonstrated

- Linux server administration
- SSH-based server management
- Docker and containerized deployment
- Nginx reverse proxy configuration
- Cloudflare configuration
- HTTPS and SSL setup
- Node.js deployment
- Prisma ORM
- MySQL database configuration
- Deployment troubleshooting
- Environment compatibility debugging

---

**Contribution:** Deployment and infrastructure configuration  
**Deployment environment:** Linux VPS  
**Project status:** Deployed and handed over to the client
