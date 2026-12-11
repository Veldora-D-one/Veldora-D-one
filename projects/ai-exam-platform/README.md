# AI-Driven Exam Preparation Platform

**Project type:** Independent academic capstone project (third-year graduation project)  
**Status:** Working local prototype; not publicly deployed  
**Backend:** Node.js, TypeScript  
**Data and messaging:** PostgreSQL, RabbitMQ  
**AI and document processing:** Ollama, Qwen (<3B parameters), OCR subsystem  
**Application delivery:** REST APIs, WebSockets, Docker

> This project was developed as an academic prototype. It was tested locally with classmates over a shared network, but it was not released as a production application.

## Overview

The AI-Driven Exam Preparation Platform was designed to help turn PDF learning material into multiple-choice examinations and provide students with results and explanatory feedback.

I independently designed and developed the application. Its backend was organized into services for authentication, user management, examinations, and AI processing. The examination service also contained the OCR subsystem used to extract and prepare text from PDF documents.

The project explored how asynchronous processing, document extraction, and a locally hosted language model could be combined in an examination workflow.

## Architecture at a glance

```mermaid
flowchart TD
    FE[Frontend]
    AUTH[Authentication service]
    USERS[User management service]
    EXAM[Examination service]
    OCR[OCR module within examination service]
    AI[AI service]
    MQ[(RabbitMQ)]
    DB[(Centralized PostgreSQL)]
    OLLAMA[Ollama / Qwen model]

    FE -->|REST API| AUTH
    FE -->|REST API| USERS
    FE -->|REST API| EXAM

    EXAM --> OCR
    OCR -->|Extracted PDF text| OLLAMA
    OLLAMA -->|Cleaned and reformulated text| EXAM

    EXAM -->|Question and answer data| DB
    AUTH -->|Backend access| DB
    USERS -->|Backend access| DB

    FE -->|Submit examination| EXAM
    EXAM -->|Queue evaluation/feedback task| MQ
    MQ -->|Consume queued task| AI
    AI -->|Request generated comments| OLLAMA
    AI -->|Feedback/result event| EXAM
    EXAM -->|WebSocket result delivery| FE
    EXAM -->|Answer comparison| DB
```

The diagram represents the logical architecture as implemented and described for the project. It does not imply that every service had a separate database or that Ollama itself consumed RabbitMQ messages. The AI service consumed queued work and interacted with Ollama.

## Main components

| Component | Responsibility |
|---|---|
| Authentication service | Authentication workflows for the application's main user types |
| User management service | Management of regular users and administrators |
| Examination service | Examination workflows, question handling, answer submission, and result processing |
| OCR module | PDF text extraction; implemented as a module within the examination service rather than a separate microservice |
| AI service | Consumed asynchronous tasks and generated AI-assisted explanatory comments |
| RabbitMQ | Queued examination-related work for background AI processing |
| PostgreSQL | Centralized storage for application data, questions, correct answers, submissions, and related results |
| Ollama / Qwen | Local language-model runtime used for text preparation, question generation, and explanatory comments |
| WebSockets | Delivered processing results to the frontend |
| Docker | Packaged the application environment to make application testing on another machine easier |

The frontend did not connect directly to PostgreSQL. Database operations were handled through the backend.

## Key workflows

### 1. Creating an examination from PDF material

1. A user supplied PDF learning material through the application.
2. The OCR module extracted text from the document.
3. The extracted text was sent through the local Ollama/Qwen workflow to be cleaned and reformulated.
4. The prepared text was used to generate multiple-choice questions.
5. The generated questions were converted into forms that students could answer.

The implementation focused on MCQs. Longer free-text examination content was outside the practical capability of the prototype's model and available hardware.

### 2. Submitting and evaluating an examination

1. A student submitted an examination through the frontend.
2. The backend handled the submission and placed the required asynchronous work on RabbitMQ.
3. The AI service consumed the queued message and called the locally hosted model when AI-generated comments were required.
4. The examination service compared the student's submitted answers with the correct answers stored in PostgreSQL.
5. The resulting score was based on the backend's answer comparison; the language model generated explanatory comments rather than acting as the authoritative scoring mechanism.
6. Results were delivered to the frontend through WebSockets.

This separation kept deterministic answer verification distinct from AI-generated explanations.

## Engineering decisions

### Asynchronous processing with RabbitMQ

AI inference could take long enough to interrupt a normal request/response experience. RabbitMQ was used to move examination-related work into background processing, with the AI service consuming queued tasks.

### Real-time updates with WebSockets

WebSockets were used to deliver results to the frontend without requiring the user to rely only on a synchronous HTTP response.

### Centralized database access

The application used a centralized PostgreSQL database. The frontend did not access the database directly; database operations were handled by the backend.

### Local language-model integration

Ollama provided a way to experiment with language-model features without paying for a hosted AI API during development. The selected Qwen model had fewer than three billion parameters, chosen to fit the hardware available for development.

## Error handling and user experience

The prototype included basic handling for slow or unavailable AI processing:

- **Long-running AI requests:** A timeout was used, and a small waiting bot kept users occupied while processing continued.
- **Ollama errors:** The backend interpreted errors returned by Ollama and showed users an appropriate message, such as asking them to return later or restart the session.
- **WebSocket interruption:** The application displayed an error message. Sessions were associated with user IDs, which made it easier to recover the relevant user session.

These were practical prototype-level measures; the project should not be represented as having a production-grade observability or fault-tolerance system.

## Testing and deployment status

The application was tested locally. I used my computer and a router to make the application accessible over a local network so classmates could try it during class.

Docker was introduced to package the application environment and make it easier to test the application on another machine. However, Ollama remained a significant external dependency. Requiring another tester to install the model runtime and download model files was impractical given the available hardware, internet bandwidth, and data costs.

**The application was not deployed publicly and was not used as a production service.** Testing was limited to the local classroom environment.

## Constraints encountered

### 1. Model performance and context retention

The development machine could safely run only a small Qwen model (under 3B parameters). Inference was slow, and the model could lose context during longer interactions.

### 2. Scope of generated examinations

To keep the workflow manageable with the model's capabilities, the prototype focused on multiple-choice questions rather than lengthy free-text assessments.

### 3. Production infrastructure cost

The development workflow used a locally hosted model because it was free to run apart from local computing and download costs. Moving to production would have required either funding a hosted AI API or provisioning a server with enough resources to run the model. Neither option was financially practical for the project at the time.

### 4. Portability of the AI runtime

Docker made the application components easier to package, but it did not remove the resource and model-download requirements of Ollama. This limited how easily the complete environment could be reproduced on another machine.

## What I learned

- How to separate synchronous API interactions from asynchronous background processing.
- How RabbitMQ can decouple a user-facing workflow from slower AI tasks.
- How to combine REST APIs and WebSockets in one application.
- Why deterministic answer checking should remain separate from probabilistic AI-generated feedback.
- How model size, context capacity, inference latency, hardware, and connectivity affect AI application design.
- Why packaging an application in Docker does not automatically make every external runtime dependency portable.
- The importance of defining deployment requirements and operational costs early in an AI-enabled project.

## My contribution

I independently designed and developed this academic capstone project, including its backend services, examination workflow, OCR module integration, RabbitMQ-based asynchronous processing, local Ollama integration, database-backed answer comparison, WebSocket result delivery, and classroom testing setup.

## Honest project summary

This project demonstrates hands-on exploration of backend service organization, asynchronous messaging, document processing, real-time communication, and local AI integration. It is an academic prototype—not a production deployment—and its resource limitations were a central part of the engineering work and lessons learned.
