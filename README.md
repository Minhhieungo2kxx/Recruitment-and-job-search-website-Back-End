<div align="center">

# Recruitment & Job Search Platform - Backend

</div>

A comprehensive recruitment and job search platform built with **Java 21** and **Spring Boot 3.4.7**, providing RESTful
APIs for job seekers, recruiters, and administrators.

The backend features advanced job search powered by Elasticsearch, AI-driven job recommendations and CV–job matching,
real-time messaging, event-driven asynchronous processing, and secure role-based access control.

## Technology Stack

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/Spring_Boot-3.4.7-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot 3.4.7"/>
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Redis-Caching-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/RabbitMQ-Message_Broker-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white" alt="RabbitMQ"/>
  <img src="https://img.shields.io/badge/Elasticsearch-Search-005571?style=for-the-badge&logo=elasticsearch&logoColor=white" alt="Elasticsearch"/>
  <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven"/>
</p>

## Project Information

| Item                   | Description                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------|
| **Project Type**       | Backend RESTful API                                                                                 |
| **Primary Language**   | Java 21                                                                                             |
| **Framework**          | Spring Boot 3.4.7                                                                                   |
| **Build Tool**         | Apache Maven                                                                                        |
| **Repository**         | [GitHub Repository](https://github.com/Minhhieungo2kxx/Recruitment-and-job-search-website-Back-End) |
| **Development Status** | Backend Implementation                                                                              |

---

<div align="center">

## 02. Project Overview

</div>

### 2.1. What the Project Is

The **Recruitment & Job Search Platform** is a backend system designed to support the recruitment process and connect
job seekers with potential employers through a centralized platform.

Built with **Java 21** and **Spring Boot 3.4.7**, the system provides RESTful APIs and backend services for candidates,
HR professionals, recruiters, and administrators. It supports essential recruitment workflows, including job management,
candidate applications, resume management, job searching, notifications, and real-time communication.

Beyond traditional recruitment functionality, the platform incorporates technologies such as **Elasticsearch** for
advanced job and company search, **Gemini AI** for conversational recruitment assistance and CV–job matching, **Redis**
for caching and real-time coordination, and **RabbitMQ** for asynchronous event processing.

The backend is designed to provide a structured and reliable foundation for managing interactions between candidates and
employers throughout the recruitment process.

### 2.2. Main Objectives

The main objectives of this project are:

- **Centralize Recruitment Operations:** Provide a unified backend system for managing job postings, companies,
  candidate profiles, resumes, and job applications.
- **Improve Job Discovery:** Deliver advanced job and company search capabilities with multiple filters, keyword
  matching, and relevance-based sorting.
- **Support Candidate–Recruiter Interaction:** Enable real-time messaging, notifications, and application status
  management to facilitate communication between candidates and HR professionals.
- **Apply AI to Recruitment Workflows:** Integrate AI-powered features for recruitment assistance, CV parsing, job
  recommendations, and CV–job matching.
- **Improve System Reliability and Performance:** Apply caching, asynchronous processing, distributed locking, database
  constraints, and reliable event-handling mechanisms.
- **Ensure Secure Access Control:** Implement JWT-based authentication, Google OAuth2 login, role-based access control (
  RBAC), and API-level permission checks.
- **Support Maintainable Development and Deployment:** Organize the backend into structured modules and provide
  automated testing, database migrations, containerization, and CI/CD workflows.

### 2.3. Problems the Project Solves

Traditional recruitment workflows can involve disconnected processes for publishing jobs, receiving applications,
reviewing resumes, communicating with candidates, and tracking recruitment activities.

This platform addresses several of these challenges:

| Recruitment Challenges                                                         | Platform Solutions                                                                                     |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| Candidates have difficulty finding relevant job opportunities.                 | Advanced job search with multiple filters, keyword matching, and AI-powered job recommendations.       |
| Recruiters need to manage job postings and candidate applications efficiently. | APIs for job management, company management, resume access, and application lifecycle management.      |
| Reviewing resumes against job requirements can be time-consuming.              | CV parsing, skill extraction, and AI-assisted CV–job matching with structured scores and explanations. |
| Communication between candidates and recruiters may be fragmented.             | Real-time messaging, conversation management, online/offline presence, and message notifications.      |
| Important recruitment updates may be missed.                                   | Email notifications, job alerts, and in-app notification management.                                   |
| Background operations can increase the processing workload of API requests.    | Asynchronous event processing using RabbitMQ, with retry mechanisms and Dead Letter Queues.            |
| Concurrent requests may cause inconsistent business data.                      | Distributed locking, database constraints, and atomic database updates for critical operations.        |
| Different user groups require different access permissions.                    | JWT authentication, RBAC, and API-level authorization.                                                 |

### 2.4. Target Users

The platform is designed to support three primary user groups:

#### 2.4.1. Candidates (Job Seekers)

Candidates use the platform to manage their professional profiles and explore employment opportunities.

Key capabilities include:

- Registering and managing personal accounts.
- Creating and updating resumes.
- Searching and filtering job opportunities.
- Saving jobs and following companies.
- Applying for jobs and tracking application-related information.
- Receiving job alerts and recruitment notifications.
- Communicating with recruiters through real-time messaging.
- Using the AI recruitment chatbot for job-related assistance.
- Receiving AI-powered job recommendations and CV–job matching results.

#### 2.4.2. HR / Recruiters

HR professionals and recruiters use the platform to manage recruitment activities and interact with candidates.

Key capabilities include:

- Managing company information and job postings.
- Searching and filtering candidate applications.
- Accessing resumes submitted to jobs associated with their company, subject to authorization rules.
- Reviewing candidate information and CV–job matching results.
- Managing recruitment applications throughout their lifecycle.
- Communicating with candidates through real-time chat.
- Receiving notifications about relevant recruitment activities.
- Viewing candidate application statistics through the supported payment-based features.

#### 2.4.3. Administrators

Administrators are responsible for managing and supervising platform resources and user activities through
administrative APIs.

Key capabilities include:

- Managing user accounts and access permissions.
- Managing companies, jobs, skills, and other platform data.
- Managing conversations and messages.
- Supervising platform-level recruitment resources.
- Controlling access through role-based permissions.

<p align="center">
  <img
    src="docs/images/architecture/user-roles-overview.png"
    alt="User Roles and Platform Capabilities"
    width="850"
  />
</p>

<p align="center">
  <em>User Roles and Platform Capabilities</em>
</p>

### 2.5. Project Scope

This repository focuses on the **backend implementation** of the recruitment platform. It provides business logic,
RESTful APIs, authentication and authorization, data persistence, integrations with external services, asynchronous
processing, and real-time communication.

The backend is intended to serve as the core service layer for a recruitment application, while client-facing interfaces
can consume its APIs and real-time communication endpoints.

---

<div align="center">

## 03. Key Features

</div>

### 3.1. Candidate Management

- Manage candidate accounts and personal profiles.
- Create, update, and manage resumes.
- Upload and manage CV files (PDF).
- Apply for jobs and manage application information.
- Save jobs and follow companies.
- Track job alerts and recruitment notifications.

### 3.2. Recruitment & Job Management

- Create, update, delete, and manage job postings.
- Manage job categories, industries, and required skills.
- Handle job applications throughout their lifecycle.
- Validate resume ownership and job availability during application processing.
- Track application counts and job engagement data.

### 3.3. HR & Company Management

- Manage company profiles and recruitment information.
- Support HR operations for company job postings.
- Access resumes submitted to jobs belonging to the HR user's company, based on permissions.
- Search and filter candidate applications.
- Manage company followers and related notifications.

### 3.4. Authentication & Authorization

- JWT-based authentication with access and refresh tokens.
- Google OAuth2 login integration.
- Role-Based Access Control (RBAC) with API-level permission checks.
- Token invalidation through Redis-based token blacklisting.
- Multi-layer permission caching using Caffeine and Redis.
- API rate limiting based on IP address, token, endpoint, and HTTP method.

### 3.5. AI-Powered Recruitment

- **AI Recruitment Chatbot:** Answer recruitment-related queries and interact with recruitment services through Gemini
  Function Calling.
- **CV Parsing:** Extract resume content and identify skills using Apache Tika and Trie-based skill extraction.
- **AI Job Recommendations:** Recommend relevant jobs based on candidate skills, experience, preferences, and job
  history.
- **CV–Job Matching:** Evaluate candidate-job compatibility using skills, experience, education, projects, and
  certifications.
- **Matching Explanations:** Generate structured insights, including strengths, concerns, and interview focus areas.

### 3.6. Real-time Communication

- Real-time messaging using STOMP over WebSocket.
- JWT authentication for WebSocket connections.
- Online/offline presence and typing indicators.
- Message editing, deletion, and read status.
- Conversation history and unread message counts.
- Image and PDF file sharing.
- Redis Pub/Sub for synchronizing real-time events across application instances.

### 3.7. Notification & Payment

- Email notifications for registration-related events, login, password reset, and job applications.
- Job alerts and recommended job notifications.
- In-app notifications with read, unread, pin, and delete operations.
- Asynchronous email and notification processing using RabbitMQ.
- Retry mechanisms and Dead Letter Queues (DLQ) for failed messages.
- VNPay and MoMo QR payment integrations for accessing candidate application statistics.

### 3.8. Job Search & Recommendation

- Advanced job and company search powered by Elasticsearch.
- Keyword, phrase, AND, fuzzy, and nested search capabilities.
- Multi-criteria filtering and relevance-based sorting.
- Custom analyzers, normalizers, and field mappings.
- AI-powered job recommendations based on candidate profiles and resumes.
- Cached recommendation results using Caffeine and Redis.

---

<div align="center">

## 04. System Architecture

</div>

### 4.1. Overall Architecture

<p align="center">
  <img
    src="docs/images/architecture/system-architecture.png"
    alt="Overall Architecture"
    width="850"
  />
</p>
<p align="center">
  <em>Overall Architecture</em>
</p>

The system follows a **Spring Boot-based backend architecture**, with a centralized application responsible for core
recruitment business logic and integrating with supporting infrastructure services.

The backend communicates with external clients through REST APIs and WebSocket connections. Supporting services handle
data persistence, caching, asynchronous event processing, search, file storage, and AI-powered features.

### 4.2. Main Application Components

| Component               | Responsibility                                                                                      |
|-------------------------|-----------------------------------------------------------------------------------------------------|
| Spring Boot Application | Handles REST APIs, business logic, and application workflows.                                       |
| Spring Security         | Handles authentication, authorization, JWT validation, and access control.                          |
| MySQL                   | Stores core application data and transactional records.                                             |
| Redis                   | Provides caching, token management, rate limiting, distributed coordination, and Pub/Sub messaging. |
| RabbitMQ                | Handles asynchronous events, email processing, notifications, and background tasks.                 |
| Elasticsearch           | Provides advanced job and company search.                                                           |
| Cloudinary              | Stores uploaded images and PDF files.                                                               |
| Gemini AI               | Supports the recruitment chatbot, CV analysis, job recommendations, and CV–job matching.            |
| Nginx                   | Acts as a reverse proxy and supports WebSocket and SSE connections.                                 |

### 4.3. Communication Between Components

The application uses different communication mechanisms depending on the processing requirements:

- **REST API:** Handles synchronous communication between clients and the Spring Boot application.
- **WebSocket (STOMP):** Supports real-time chat, presence, typing indicators, and message status updates.
- **Redis Pub/Sub:** Synchronizes real-time events across application instances.
- **RabbitMQ:** Transfers asynchronous events between producers and consumers.
- **Database communication:** Uses Spring Data JPA and MySQL for persistent data operations.
- **External API integration:** Communicates with Gemini AI, Cloudinary, VNPay, and MoMo.

### 4.4. Event-Driven Architecture

RabbitMQ is used to process background tasks asynchronously, reducing the need to execute time-consuming operations
within the main request flow.

Key mechanisms include:

- Domain events published after successful transaction commits.
- Transactional Outbox for reliable event publishing.
- RabbitMQ exchanges, queues, bindings, and consumers.
- Retry mechanisms and Dead Letter Queues (DLQ).
- Scheduled event publishing and background processing.
- Redis-based message deduplication for selected event workflows.

For Elasticsearch synchronization, the system uses concurrent workers, database row-level locking, `SKIP LOCKED`, retry
handling, and expired-event recovery.

Redis Pub/Sub is used separately for distributing real-time chat, presence, and notification events.

### 4.5. High-Level Processing Workflows

**1. Synchronous API Request**

1. Client sends an HTTP request.
2. Nginx forwards the request to the Spring Boot application.
3. Spring Security validates authentication and authorization.
4. Controller receives the request and delegates to the service layer.
5. Business logic interacts with MySQL, Redis, Elasticsearch, or external services when required.
6. The application returns the response to the client.

**2. Asynchronous Event Processing**

1. A business operation is performed.
2. The application publishes an event after transaction commit.
3. The event is delivered through the configured messaging workflow.
4. RabbitMQ consumers process the corresponding background tasks.
5. Failed messages are handled through retry mechanisms and Dead Letter Queues.

**3. Real-time Communication**

1. Client establishes an authenticated WebSocket connection.
2. The application processes chat and presence events.
3. Redis Pub/Sub distributes relevant events across application instances.
4. Connected clients receive real-time updates.

---

<div align="center">

## 05. Technology Stack

</div>

### 5.1. Backend Development

| Technology        | Purpose                           |
|-------------------|-----------------------------------|
| Java 21           | Primary programming language.     |
| Spring Boot 3.4.7 | Backend application framework.    |
| Spring Security   | Authentication and authorization. |
| Spring Data JPA   | Database access and ORM.          |

### 5.2. Database & Migration

| Technology | Purpose                                        |
|------------|------------------------------------------------|
| MySQL      | Relational database for application data.      |
| Flyway     | Version-controlled database schema migrations. |

### 5.3. Caching & Distributed Processing

| Technology | Purpose                                                          |
|------------|------------------------------------------------------------------|
| Redis      | Caching, token management, rate limiting, and Pub/Sub messaging. |
| Caffeine   | In-memory caching for frequently accessed data.                  |
| RabbitMQ   | Asynchronous message processing and event-driven workflows.      |
| Redisson   | Distributed locks and coordination.                              |

### 5.4. Search Engine

| Technology    | Purpose                                                                  |
|---------------|--------------------------------------------------------------------------|
| Elasticsearch | Advanced job and company search, filtering, and relevance-based sorting. |

### 5.5. Artificial Intelligence

| Technology    | Purpose                                                                     |
|---------------|-----------------------------------------------------------------------------|
| Google Gemini | Recruitment chatbot, CV analysis, job recommendations, and CV–job matching. |

### 5.6. File Storage

| Technology | Purpose                                     |
|------------|---------------------------------------------|
| Cloudinary | Uploading and storing images and PDF files. |

### 5.7. Real-time Communication

| Technology | Purpose                                            |
|------------|----------------------------------------------------|
| WebSocket  | Persistent connection for real-time communication. |
| STOMP      | Messaging protocol over WebSocket.                 |

### 5.8. Testing

| Technology | Purpose                                  |
|------------|------------------------------------------|
| JUnit 5    | Unit testing framework.                  |
| Mockito    | Mocking dependencies in tests.           |
| AssertJ    | Fluent assertions for test verification. |

### 5.9. DevOps & Deployment

| Technology     | Purpose                                                         |
|----------------|-----------------------------------------------------------------|
| Docker         | Containerizing the backend application.                         |
| Docker Compose | Running the application and supporting infrastructure services. |
| Nginx          | Reverse proxy with WebSocket and SSE support.                   |
| GitHub Actions | Automating CI/CD workflows.                                     |

---

<div align="center">

## 06. Core Business Modules

</div>

This section describes the main business modules and their responsibilities within the recruitment platform.

### 6.1. User & Access Management

- Manage user accounts, profiles, roles, and permissions.
- Support candidate, HR, and administrator access.
- Provide JWT authentication and Google OAuth2 login.
- Manage access and refresh tokens, password changes, and password recovery.
- Enforce role-based and API-level authorization.

### 6.2. Company & HR Management

- Manage company profiles and related information.
- Support HR operations within their assigned companies.
- Restrict HR access to applications and resumes associated with jobs from their own company.
- Manage company followers and notification preferences.

### 6.3. Job Management

- Create, update, delete, and manage job postings.
- Manage job categories, industries, and required skills.
- Support job filtering and advanced search.
- Track job engagement and application counts.
- Synchronize job data with Elasticsearch for search operations.

### 6.4. Resume & Application Management

- Create and manage candidate resumes.
- Upload and retrieve CV files in PDF format.
- Submit job applications and manage their lifecycle.
- Validate job availability and resume ownership during application processing.
- Prevent duplicate applications and maintain application count consistency.
- Provide HR with access to applications according to company permissions.

### 6.5. Job Search & Recommendation

- Search jobs and companies using Elasticsearch.
- Support keyword, phrase, AND, fuzzy, and nested queries.
- Filter and sort search results by multiple criteria.
- Recommend jobs based on candidate profiles, skills, experience, preferences, and job history.
- Manage saved jobs and company follow relationships.

### 6.6. AI-Powered Recruitment

- Provide an AI chatbot for recruitment-related queries.
- Retrieve job, company, and application information through Gemini Function Calling.
- Parse CV content and extract candidate skills.
- Evaluate CV–job compatibility using skills, experience, education, projects, and certifications.
- Generate matching explanations, including strengths, concerns, and interview focus areas.

### 6.7. Communication & Notification

- Support real-time messaging between candidates and HR.
- Manage conversations, message history, unread counts, and read status.
- Provide online/offline presence and typing indicators.
- Support message editing, deletion, and image/PDF sharing.
- Manage in-app notifications and job alerts.
- Send email notifications for account activities, applications, and recommended jobs.

### 6.8. Payment & Application Statistics

- Integrate VNPay and MoMo QR payment methods.
- Support payment workflows for accessing candidate application statistics.
- Provide information about the number of candidates applying for a job.

---

<div align="center">

## 07. Advanced Features & Technical Highlights

</div>

### 7.1. AI-Powered Job Recommendations

- Parse CV content using Apache Tika.
- Extract and normalize skills using Trie-based matching, aliases, and semantic matching.
- Generate personalized job recommendations based on CV, skills, experience, preferences, and job history.
- Return match scores, matched skills, missing skills, and recommendation reasons.
- Cache recommendation results using Caffeine and Redis.
- Apply cache invalidation when relevant candidate data changes.

### 7.2. AI-Based CV–Job Matching

- Parse CVs and extract structured candidate information.
- Combine deterministic scoring and AI-based skill matching.
- Evaluate compatibility across skills, experience, education, projects, and certifications.
- Generate AI-powered explanations, including strengths, concerns, and interview focus areas.
- Process matching tasks asynchronously using RabbitMQ.
- Cache matching explanations and invalidate stale results when rematching.

### 7.3. Advanced Elasticsearch Search

- Configure custom analyzers, normalizers, and field mappings.
- Support keyword, phrase, AND, fuzzy, and nested queries.
- Provide multi-criteria filtering and relevance-based sorting.
- Implement single-document and bulk indexing for jobs and companies.
- Support soft delete, restore, and job engagement count updates.
- Synchronize search data through asynchronous event processing.

### 7.4. Transactional Outbox Pattern

<p align="center">
  <img
    src="docs/images/workflows/transactional-outbox-workflow.png"
    alt="Transactional Outbox Workflow"
    width="850"
  />
</p>

<p align="center">
  <em>Transactional Outbox Workflow</em>
</p>
- Store events in the database as part of the business transaction.
- Publish pending events through scheduled publishers and concurrent workers.
- Use row-level locking and `SKIP LOCKED` to coordinate event processing.
- Implement retry mechanisms, exponential backoff, and expired-event recovery.
- Apply Redis-based message deduplication and Dead Letter Queues (DLQ) for failed events.

### 7.5. Distributed Locking & Data Consistency

- Use Redisson distributed locks to coordinate concurrent operations.
- Prevent duplicate job applications and conflicting favorite-job operations.
- Retain database unique constraints as a final safeguard against duplicate records.
- Use atomic SQL increment/decrement operations to maintain application counts.
- Apply distributed locking in selected recommendation and caching workflows.

### 7.6. Asynchronous Processing

- Use RabbitMQ producers and consumers for background tasks.
- Process email notifications, job alerts, recommendation notifications, and matching tasks asynchronously.
- Configure exchanges, queues, bindings, retry mechanisms, and DLQs.
- Publish relevant domain events after transaction commits.
- Use scheduled tasks to process pending events and job alerts.

### 7.7. Multi-Layer Caching

- Implement Caffeine as an in-memory cache and Redis as a shared cache.
- Apply a multi-layer permission lookup strategy: Request → Caffeine → Redis → Database.
- Use L1 Caffeine and L2 Redis caching for job recommendations.
- Apply distributed locking to coordinate cache-related operations.
- Use version tracking and Redis Pub/Sub invalidation to manage recommendation cache consistency.
- Invalidate cached data when relevant business information changes.

### 7.8. Distributed Real-time Communication

- Use WebSocket with STOMP for real-time messaging.
- Implement Redis Pub/Sub to distribute chat, presence, and notification events.
- Synchronize real-time states across application instances.
- Use Redis message listeners to receive and process distributed events.
- Support real-time communication across clustered application instances.

---

<div align="center">

## 08. Security & Authentication

</div>

### 8.1. JWT Authentication

- Implement JWT-based authentication for securing REST API endpoints.
- Validate access tokens before processing protected requests.
- Support access and refresh tokens for session management.
- Apply authentication checks to protected resources.

### 8.2. Access Token & Refresh Token

- Use access tokens to authenticate API requests.
- Use refresh tokens to obtain new access tokens when required.
- Validate token information and expiration during authentication.
- Support token invalidation through Redis-based blacklisting.

### 8.3. Google OAuth2 Login

- Integrate Google OAuth2 for third-party authentication.
- Support user login through Google accounts.
- Integrate OAuth2 authentication with the application's security workflow.

### 8.4. Role-Based Access Control (RBAC)

- Define role-based access for different user groups, including candidates, HR users, and administrators.
- Associate roles with permissions to control access to application resources.
- Enforce access restrictions based on assigned roles and permissions.

### 8.5. Permission-Based Authorization

- Apply permission checks at the API level.
- Verify whether authenticated users have the required permissions before accessing protected operations.
- Use Caffeine and Redis to cache permission data and reduce repeated database lookups.
- Support permission-based access restrictions for company and recruitment resources.

### 8.6. Redis Token Blacklisting

- Store invalidated token information in Redis.
- Check the blacklist during authentication to reject revoked tokens.
- Support token invalidation before its expiration when required.

### 8.7. API Rate Limiting

- Implement rate limiting to control excessive API requests.
- Apply rate-limit rules using request context, including:
    - Client IP address.
    - Authentication token.
    - API endpoint.
    - HTTP method.
- Use Redis to support rate-limit tracking and enforcement.

---

<div align="center">

## 09. Real-time Communication

</div>

### 9.1. WebSocket & STOMP

<p align="center">
  <img
    src="docs/images/workflows/realtime-communication-architecture.png"
    alt="Real-time Communication Architecture"
    width="850"
  />
</p>

<p align="center">
  <em>Real-time Communication Architecture</em>
</p>
- Implement real-time communication using WebSocket with the STOMP messaging protocol.
- Support bidirectional messaging between connected clients and the backend.
- Handle chat messages and real-time conversation events.
- Use message destinations to route messages between clients and the application.

### 9.2. JWT Authentication for WebSocket

- Authenticate WebSocket connections using JWT.
- Validate user authentication before allowing access to protected messaging destinations.
- Associate authenticated connections with their corresponding users.
- Apply access control to messaging operations.

### 9.3. Distributed Communication with Redis Pub/Sub

- Use Redis Pub/Sub to distribute real-time events across application instances.
- Publish chat and presence events through Redis channels.
- Subscribe to relevant channels to receive and forward events to connected clients.
- Support real-time communication across multiple backend instances.

### 9.4. Online / Offline Presence

- Track users' online and offline status.
- Notify relevant clients when a user's presence changes.
- Synchronize presence events through Redis Pub/Sub.
- Support real-time presence updates across application instances.

### 9.5. Messaging & Conversation Features

- Send and receive messages in real time.
- Support typing indicators during active conversations.
- Track message read status and unread message counts.
- Support message editing and deletion.
- Manage conversation history.

### 9.6. Message History & File Sharing

- Retrieve conversation messages for chat history.
- Support image and PDF file sharing.
- Integrate with Cloudinary for file storage.
- Deliver file-sharing events through the real-time messaging workflow.

---

<div align="center">

## 10. AI Integration

</div>

The platform integrates Google Gemini to support AI-powered recruitment features, including conversational assistance,
CV analysis, job recommendations, and candidate-job matching.

<p align="center">
  <img
    src="docs/images/workflows/ai-recruitment-workflow.png"
    alt="sơ đồ AI Recruitment Workflow"
    width="850"
  />
</p>

<p align="center">
  <em> AI Recruitment Workflow</em>
</p>
### 10.1. Gemini Function Calling

- Integrate Google Gemini Function Calling to connect the AI model with backend recruitment services.
- Define callable functions for recruitment-related operations.
- Allow the chatbot to retrieve job and company information and access supported candidate application features.
- Process function calls through backend services and return results to the AI model.

### 10.2. AI Recruitment Chatbot

- Provide a conversational interface for recruitment-related queries.
- Support job and company searches through AI Function Calling.
- Retrieve job details and summarize candidate application information.
- Support queries about applied jobs and saved jobs.
- Provide job recommendations based on available candidate information.

### 10.3. CV Parsing

- Extract text and content from uploaded CV files using Apache Tika.
- Process extracted CV content to identify relevant candidate information.
- Prepare structured information for skill extraction and recruitment matching.

### 10.4. Skill Extraction & Matching

- Extract skills from CV content using Trie-based matching.
- Support skill aliases and normalization to improve skill recognition.
- Apply semantic matching to identify related skills.
- Prepare extracted skill information for job recommendation and CV–job matching.

### 10.5. AI-Powered Job Recommendation

- Recommend relevant jobs based on candidate profiles and CV information.
- Consider skills, experience, preferences, and job history.
- Evaluate job relevance using candidate information and matching criteria.
- Provide recommendation results with relevant matching information.
- Cache recommendation results using Caffeine and Redis.

### 10.6. AI-Powered CV–Job Matching

- Evaluate candidate-job compatibility across multiple criteria:
    - Skills and technical requirements.
    - Work experience.
    - Education.
    - Projects.
    - Certifications.
- Apply deterministic scoring to evaluate matching criteria.
- Use AI to generate explanations for matching results.
- Provide structured insights, including strengths, concerns, and interview focus areas.

---

<div align="center">

## 11. Database Design & Data Management

</div>

### 11.1. Database Overview

- Use MySQL as the primary relational database.
- Store core business data, including user accounts, companies, job postings, resumes, applications, and communication
  records.
- Use Spring Data JPA for database access and entity management.
- Use Flyway to manage database schema changes through version-controlled migrations.

### 11.2. Main Entities & Relationships

<p align="center">
  <img
    src="docs/images/database/database-erd.png"
    alt="Entity Relationship Diagram (ERD) - 36 Tables"
    width="100%"
  />
</p>

<p align="center">
  <em>Entity Relationship Diagram (ERD)</em>
</p>

The database consists of 36 entities, organized into the following business domains:

| Domain                        | Main Entities                                                                                                                                    |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| User & Authorization          | User, Role, Permission, RolePermission                                                                                                           |
| Company & Job Management      | Company, Job, Industry, JobCategory, JobCategorySkill, JobSkill, Skill, SkillAlias                                                               |
| Candidate Profile & Resume    | CandidateProfile, UserResume, CandidateExperience, CandidateEducation, CandidateProject, CandidateCertification, CandidateSkill, TemporaryUpload |
| Application & Job Interaction | Application, SavedJob, FollowCompany, JobAlert, Subscriber, SubscriberSkill                                                                      |
| AI Recommendation & Matching  | JobRecommendation, JobRecommendationItem, MatchResult, MatchResultSkillDetail                                                                    |
| Communication & Notification  | Conversation, Message, ChatMessage, Notification                                                                                                 |
| Payment                       | Payment                                                                                                                                          |
| Event Management              | OutboxEvent                                                                                                                                      |

These entities support the platform's core recruitment workflows, candidate management, AI-powered features,
communication, payment processing, and asynchronous event handling.

### 11.3. Database Migration with Flyway

- Manage database schema changes using Flyway versioned migration scripts.
- Apply migrations in a controlled and repeatable order.
- Keep database structure changes under version control.
- Support consistent database initialization and updates across development and deployment environments.

### 11.4. Data Consistency & Transaction Management

- Use Spring transaction management to maintain consistency across related database operations.
- Apply database unique constraints to prevent duplicate records in critical workflows.
- Use atomic SQL operations to update application counters safely.
- Apply row-level locking and `SKIP LOCKED` to coordinate concurrent Outbox event processing.
- Use the Transactional Outbox Pattern to persist business changes and corresponding events within the same transaction.
- Implement retry handling and expired-event recovery for pending asynchronous events.
- Use Redis-based deduplication to reduce duplicate event processing in selected workflows.
- Apply Redisson distributed locks to coordinate selected concurrent operations.

---

<div align="center">

## 12. Project Structure

</div>

### 12.1. Directory Structure

```text
Recruitment-and-job-search-website-Back-End/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
├── nginx/
│   └── conf.d/
├── src/
│   ├── main/
│   │   ├── java/com/webjob/application/
│   │   │   ├── annotation/
│   │   │   ├── component/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── dto/
│   │   │   ├── elasticsearch/
│   │   │   ├── enums/
│   │   │   ├── event/
│   │   │   ├── exception/
│   │   │   ├── mapper/
│   │   │   ├── messaging/
│   │   │   ├── models/
│   │   │   │   └── Entity/
│   │   │   ├── pubsub/
│   │   │   ├── repository/
│   │   │   ├── scheduler/
│   │   │   ├── service/
│   │   │   ├── utils/
│   │   │   └── WebJobApplication.java
│   │   └── resources/
│   │       ├── db/migration/
│   │       ├── static/
│   │       ├── templates/
│   │       ├── application.properties
│   │       ├── application-dev.properties
│   │       └── application-prod.properties
│   └── test/
│       └── java/com/webjob/application/
│           └── service/
├── .env.example
├── Dockerfile
├── docker-compose.yml
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

### 12.2. Important Packages

| Package         | Responsibility                                                                                     |
|-----------------|----------------------------------------------------------------------------------------------------|
| `controller`    | Exposes REST API and WebSocket endpoints.                                                          |
| `service`       | Implements business logic and application workflows.                                               |
| `repository`    | Handles database access through Spring Data JPA.                                                   |
| `models/Entity` | Defines JPA entities mapped to database tables.                                                    |
| `dto`           | Contains request, response, and data transfer objects.                                             |
| `mapper`        | Converts between entities and DTOs.                                                                |
| `config`        | Configures Spring Security, Redis, Elasticsearch, WebSocket, JPA, and application components.      |
| `component`     | Provides reusable components for authentication, authorization, file handling, and AI integration. |
| `elasticsearch` | Handles Elasticsearch operations, documents, and search-related functionality.                     |
| `messaging`     | Implements RabbitMQ producers, consumers, message DTOs, and messaging configuration.               |
| `pubsub`        | Handles Redis Pub/Sub publishers, subscribers, and event DTOs.                                     |
| `event`         | Defines application events and event listeners.                                                    |
| `scheduler`     | Handles scheduled jobs, including Outbox recovery, job alerts, and presence management.            |
| `exception`     | Provides custom exceptions and centralized exception handling.                                     |
| `annotation`    | Defines custom annotations and validation-related components.                                      |
| `enums`         | Defines shared enumeration types.                                                                  |
| `utils`         | Contains common utility classes.                                                                   |

### 12.3. Layered Architecture

The application organizes its main business operations around the Controller, Service, and Repository layers, supported
by Entity, DTO, and Mapper components.

| Layer              | Responsibility                                                              |
|--------------------|-----------------------------------------------------------------------------|
| Controller Layer   | Receives HTTP/WebSocket requests and delegates operations to services.      |
| Service Layer      | Executes business logic and coordinates application workflows.              |
| Repository Layer   | Performs database queries and persistence operations.                       |
| Entity Layer       | Represents persistent domain data.                                          |
| DTO & Mapper Layer | Transfers and transforms data between application layers and API responses. |

Supporting components such as messaging, event listeners, schedulers, Elasticsearch, Redis Pub/Sub, and configuration
packages provide infrastructure and cross-cutting functionality.

### 12.4. Testing Structure

- Unit tests are located under `src/test/java/com/webjob/application/`.
- Service-layer tests cover authentication, users, companies, jobs, applications, notifications, payments, and other
  business operations.
- Tests use JUnit 5, Mockito, and AssertJ.

---

<div align="center">

## 13. Prerequisites

</div>

Before running the application, ensure the following tools and services are available.

### 13.1. Development Tools

| Tool           | Requirement                                                                                      |
|----------------|--------------------------------------------------------------------------------------------------|
| Java JDK       | 21                                                                                               |
| Maven          | Required for building and running the project. The project also includes Maven Wrapper (`mvnw`). |
| Docker         | Required for running the application infrastructure through containers.                          |
| Docker Compose | Required for managing multi-container services.                                                  |
| Git            | Required for cloning the repository.                                                             |

### 13.2. Required Infrastructure

The application depends on the following infrastructure services:

- **MySQL** – Relational database.
- **Redis** – Caching, token management, and distributed coordination.
- **RabbitMQ** – Asynchronous message processing.
- **Elasticsearch** – Job and company search.

These services can be started using the provided `docker-compose.yml` configuration.

### 13.3. External Service Accounts

Configure credentials for the external services used by the application:

- **Google Gemini API** – AI chatbot and recruitment-related AI features.
- **Cloudinary** – Image and CV file storage.
- **Google OAuth2** – Google authentication.
- **VNPay and MoMo** – Payment integration.

Ensure the required API keys, client credentials, and payment configuration values are available before starting the
application.

---

<div align="center">

## 14. Environment Configuration

</div>

The application uses environment variables to manage database connections, infrastructure services, authentication, and
external API credentials.

### 14.1. Environment Variables

1. Copy `.env.example` to `.env`.
2. Replace placeholder values with your actual configuration.
3. Keep `.env` out of version control. Do not commit passwords, API keys, or secrets.

```bash
cp .env.example .env
```

### 14.2. Database Configuration

Configure the MySQL connection using:

| Variable                     | Description                                             |
|------------------------------|---------------------------------------------------------|
| `SPRING_DATASOURCE_URL`      | MySQL JDBC connection URL, including the database name. |
| `SPRING_DATASOURCE_USERNAME` | Database username.                                      |
| `SPRING_DATASOURCE_PASSWORD` | Database password.                                      |

The application uses Spring Data JPA for persistence and Flyway for database migrations in the production profile.

### 14.3. Infrastructure Services

Configure the following services:

| Service       | Environment Variables                                                                                        |
|---------------|--------------------------------------------------------------------------------------------------------------|
| Redis         | `SPRING_REDIS_HOST`, `SPRING_REDIS_PORT`, `SPRING_REDIS_PASSWORD`                                            |
| RabbitMQ      | `SPRING_RABBITMQ_HOST`, `SPRING_RABBITMQ_PORT`, `RABBITMQ_DEFAULT_USER`, `RABBITMQ_DEFAULT_PASS`             |
| Elasticsearch | `ELASTICSEARCH_HOST`, `ELASTICSEARCH_PORT`, `SPRING_ELASTICSEARCH_USERNAME`, `SPRING_ELASTICSEARCH_PASSWORD` |

When running the application with Docker Compose, use the service names (`mysql`, `redis`, `rabbitmq`,
and `elasticsearch`) as internal hostnames instead of `localhost`.

### 14.4. Authentication & AI Configuration

| Feature            | Environment Variables                       |
|--------------------|---------------------------------------------|
| JWT Authentication | `JWT_SECRET`, `ACCESS_TOKEN_TTL`, `JWT_TTL` |
| Google OAuth2      | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`  |
| Gemini AI          | `GEMINI_API_KEYS`                           |

Configure valid credentials and token expiration values before starting the application.

### 14.5. External Services Configuration

| Service      | Environment Variables                                                  |
|--------------|------------------------------------------------------------------------|
| Cloudinary   | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |
| Email (SMTP) | `EMAIL_USERNAME`, `EMAIL_PASSWORD`                                     |
| VNPay        | `VNP_TMNCODE`, `VNP_HASHSECRET`                                        |
| MoMo         | `ACCESS_KEY`, `SECRET_KEY`                                             |

Use the credentials provided by each service. Payment gateway URLs and callback settings may also need to be adjusted
for the target environment.

### 14.6. Application Profiles

The project provides separate Spring Boot configuration files:

- `application.properties`: Common application configuration.
- `application-dev.properties`: Development database configuration.
- `application-prod.properties`: Production database and Flyway configuration.

Select the required profile using:

```bash
SPRING_PROFILES_ACTIVE=dev
```

For production:

```bash
SPRING_PROFILES_ACTIVE=prod
```

---

<div align="center">

## 15. Installation & Getting Started

</div>

Follow these steps to run the backend application locally.

### 15.1. Clone the Repository

```bash
git clone https://github.com/Minhhieungo2kxx/Recruitment-and-job-search-website-Back-End.git

cd Recruitment-and-job-search-website-Back-End
```

### 15.2. Configure Environment Variables

Create a `.env` file from the provided example:

```bash
cp .env.example .env
```

On Windows:

```powershell
Copy-Item .env.example .env
```

Update the environment variables with your local database credentials and external service configurations.

Make sure the application configuration can access the required variables when running Spring Boot outside Docker.

### 15.3. Start Infrastructure Services

Start the required infrastructure using Docker Compose:

```bash
docker compose up -d
```

Check the service status:

```bash
docker compose ps
```

The infrastructure includes:

- MySQL
- Redis
- RabbitMQ
- Elasticsearch

Wait until the required services are healthy before starting the backend application.

### 15.4. Run Database Migrations

Flyway is configured to manage database schema migrations.

When the Spring Boot application starts, Flyway automatically applies the available migration scripts from:

```text
src/main/resources/db/migration/
```

The initial migration is maintained in:

```text
V1__init_schema_and_data.sql
```

Ensure that MySQL is running and the database connection settings are correct before proceeding.

### 15.5. Run the Spring Boot Application

Using Maven:

```bash
mvn spring-boot:run
```

Or use the Maven Wrapper included in the repository.

**Windows:**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

If the application requires a specific Spring profile, activate the corresponding profile configured in the project.

### 15.6. Verify Application Health

After startup, verify that:

- The Spring Boot application starts without errors.
- Flyway completes the database migration successfully.
- MySQL, Redis, RabbitMQ, and Elasticsearch connections are established.
- The application logs indicate that the server has started successfully.

You can also check the infrastructure containers:

```bash
docker compose ps
```

Once the application is running, access its API using the configured server host and port.

---

<div align="center">

## 16. API Documentation

</div>

The project provides interactive API documentation using **Swagger UI** and **OpenAPI 3**, powered by Springdoc.

### 16.1. Swagger UI & OpenAPI

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_1.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_2.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_3.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_4.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_5.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_6.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_7.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>
<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_8.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_9.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_10.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>
<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_11.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_12.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_13.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_14.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_15.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_16.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_17.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>

<p align="center">
  <img
    src="docs/images/screenshots/swagger-api-groups_18.jpg"
    alt="Swagger UI"
    width="850"
  />
</p>


After starting the Spring Boot application, access the API documentation at:

| Resource     | URL                                           |
|--------------|-----------------------------------------------|
| Swagger UI   | `http://localhost:8081/swagger-ui/index.html` |
| OpenAPI JSON | `http://localhost:8081/v3/api-docs`           |

Swagger UI allows developers to:

- Explore available API endpoints and HTTP methods.
- View request parameters, schemas, and response structures.
- Test API endpoints directly from the browser.
- Authorize requests using JWT Bearer tokens.

### 16.2. Main API Groups

The backend exposes REST APIs for the following functional areas:

| API Group                           | Main Responsibilities                                                |
|-------------------------------------|----------------------------------------------------------------------|
| Authentication                      | Registration, login, refresh token, logout, and account information. |
| Users & Permissions                 | User management, roles, and permissions.                             |
| Companies                           | Company profile and management.                                      |
| Jobs                                | Job posting, management, search, and filtering.                      |
| Resumes & Applications              | Resume management and job application processing.                    |
| Job Categories, Industries & Skills | Manage recruitment classification data.                              |
| Job Recommendations & Matching      | AI-powered job recommendations and CV–job matching.                  |
| Job Alerts & Subscribers            | Manage job alerts and skill-based subscriptions.                     |
| Saved Jobs & Followed Companies     | Manage saved jobs and company following.                             |
| Chat & Conversations                | Messaging, conversation history, and presence.                       |
| Notifications                       | Manage user notifications.                                           |
| File Management                     | Upload and download files.                                           |
| Payments                            | VNPay and MoMo payment integration.                                  |

### 16.3. Authentication Requirements

The API uses JWT Bearer authentication for protected endpoints.

To test an authenticated endpoint in Swagger UI:

1. Call the login API to obtain an access token.
2. Click **Authorize** in Swagger UI.
3. Enter the access token using the Bearer authentication scheme.
4. Execute the protected endpoint.

Authorization header format:

```http
Authorization: Bearer <access_token>
```

Public endpoints, such as registration and login, do not require an access token. Other endpoints may require specific
roles or permissions.

### 16.4. Request & Response Examples

**Example: Login Request**

```http
POST /api/v1/auth/login
Content-Type: application/json
```

```json
{
  "email": "user@example.com",
  "password": "your-password"
}
```

**Example: Successful API Response**

The project uses an `ApiResponse` wrapper for common successful REST responses:

```json
{
  "statusCode": 200,
  "error": null,
  "message": "Request successful",
  "data": {}
}
```

The `data` field contains the response payload and varies depending on the endpoint.

### 16.5. Error Response Format

The backend uses centralized exception handling through `GlobalExceptionHandler`.

A typical error response follows this structure:

```json
{
  "statusCode": 400,
  "message": "Exception Error",
  "timestamp": "2026-12-22T10:30:00",
  "error": "Invalid request",
  "data": null
}
```

Validation errors use a field-specific error structure. Rate-limit responses may also include a `retryAfter` field and
the HTTP `Retry-After` header.

Common HTTP status codes include:

| Status Code | Meaning                                       |
|-------------|-----------------------------------------------|
| `200`       | Request successful.                           |
| `201`       | Resource created successfully.                |
| `400`       | Invalid request or business validation error. |
| `401`       | Authentication required or failed.            |
| `403`       | Insufficient permissions.                     |
| `404`       | Resource not found.                           |
| `409`       | Resource conflict.                            |
| `429`       | Too many requests.                            |
| `503`       | External service unavailable.                 |

---

<div align="center">

## 17. Testing

</div>


The project includes unit tests focused primarily on the service layer to verify business logic, validation, exception
handling, and interactions with dependencies.

### 17.1. Testing Technologies

| Technology  | Purpose                                       |
|-------------|-----------------------------------------------|
| **JUnit 5** | Test execution and test lifecycle management. |
| **Mockito** | Mock dependencies and verify interactions.    |
| **AssertJ** | Write readable and expressive assertions.     |

These testing libraries are provided through `spring-boot-starter-test`.

### 17.2. Test Coverage Overview

Tests are mainly organized around service classes and cover key business operations, including:

- **Authentication & Users:** Authentication, user management, and password reset.
- **Jobs & Companies:** Job management, company management, and industry operations.
- **Applications & Resumes:** Application submission, deletion, queries, and status updates.
- **User Features:** Saved jobs, followed companies, notifications, and job alerts.
- **Other Services:** Payments, permissions, roles, skills, and subscriptions.
- **Conversations:** Conversation-related service logic.

Most tests use Mockito to isolate service dependencies and verify business behavior without requiring the complete
application infrastructure.

### 17.3. Running Tests

Run all tests using Maven:

```bash
mvn test
```

Or use the Maven Wrapper:

**Windows:**

```bash
.\mvnw.cmd test
```

**Linux / macOS:**

```bash
./mvnw test
```

To run a specific test class:

```bash
mvn -Dtest=JobServiceTest test
```

Test source files are located in:

```text
src/test/java/com/webjob/application/
```

**Test Execution Result**

<p align="center">
  <img
    src="docs/images/screenshots/test-execution-result.png"
    alt="Unit Test Execution Result"
    width="850"
  />
</p>

<p align="center">
  <em>Unit Test Execution Result</em>
</p>

### 17.4. Test Coverage

The current test suite focuses on service-layer business logic, including successful operations, validation failures,
exception handling, and dependency interactions.

A formal code coverage percentage is not reported because JaCoCo coverage reporting is not currently configured in the
Maven build.

---
<div align="center">

## 18. Docker Deployment & CI/CD

</div>



The project uses Docker and GitHub Actions to automate application packaging, testing, image publishing, and deployment
to an Ubuntu Server.

### 18.1. Docker Multi-stage Build

The application is packaged using a multi-stage Docker build to separate the build environment from the runtime
environment.

| Stage   | Base Image                       | Responsibility                                                    |
|---------|----------------------------------|-------------------------------------------------------------------|
| Build   | `maven:3.9.9-eclipse-temurin-21` | Resolve dependencies and package the Spring Boot application.     |
| Runtime | `eclipse-temurin:21-jre`         | Run the executable JAR in a lightweight Java runtime environment. |

The runtime image:

- Runs the application as a non-root user.
- Uses Vietnam timezone (`Asia/Ho_Chi_Minh`).
- Exposes port `8081`.
- Includes `curl` for health checks.

### 18.2. Docker Compose Services

Docker Compose orchestrates the application and its supporting infrastructure.

| Service            | Responsibility                                 |
|--------------------|------------------------------------------------|
| MySQL 8.0          | Relational database.                           |
| Redis 7.4          | Caching and supporting distributed operations. |
| RabbitMQ 3.13      | Message broker.                                |
| Elasticsearch 8.15 | Job and company search.                        |
| RecruitmentJob     | Spring Boot backend application.               |
| Nginx              | Reverse proxy and WebSocket/SSE forwarding.    |
| Ngrok              | Provides an external HTTPS tunnel to Nginx.    |

Additional deployment configurations include:

- Persistent Docker volumes for database and message broker data.
- Separate `frontend` and `backend` networks.
- Health checks for infrastructure services and application startup.
- Service dependencies configured with health-based startup conditions.

<p align="center">
  <img
    src="docs/images/architecture/docker-deployment-architecture.png"
    alt="User Roles and Platform Capabilities"
    width="850"
  />
</p>

<p align="center">
  <em>Deployment Architecture</em>
</p>

### 18.3. Nginx Reverse Proxy

Nginx acts as the entry point for incoming HTTP traffic and forwards requests to the Spring Boot application.

Key configurations include:

- Reverse proxy to `recruitmentjob:8081`.
- Forwarding client and original request information through proxy headers.
- WebSocket upgrade support for real-time communication.
- SSE support with proxy buffering disabled.
- Request body size limit of `20 MB`.
- Extended read timeout for long-lived connections.

### 18.4. GitHub Actions CI Pipeline

<p align="center">
  <img
    src="docs/images/workflows/ci-pipeline.png"
    alt="CI Pipeline"
    width="850"
  />
</p>

<p align="center">
  <em>CI Pipeline</em>
</p>

The Continuous Integration workflow is defined in:

```text
.github/workflows/ci.yml
```

It is triggered by:

- Pushes to the `dev` branch.
- Pull requests targeting the `main` branch.
- Manual workflow dispatch.

The pipeline performs the following steps:

1. Checkout the source code.
2. Set up Java 21 using Temurin.
3. Enable Maven dependency caching.
4. Run `mvn -B -ntp clean verify`.
5. Upload test reports as GitHub Actions artifacts, retained for 7 days.

### 18.5. Docker Image Publishing & Continuous Deployment (CD)

<p align="center">
  <img
    src="docs/images/workflows/cd-pipeline.png"
    alt="CD Pipeline"
    width="850"
  />
</p>

<p align="center">
  <em>CD Pipeline</em>
</p>
The Continuous Deployment workflow is defined in:

```text
.github/workflows/cd.yml
```

It is triggered by pushes to the `main` branch or manual workflow dispatch.

The deployment process includes:

1. Checkout source code and configure Java 21.
2. Build and verify the application using Maven.
3. Build the Docker image using Docker Buildx.
4. Publish the image to Docker Hub with two tags:

- Git commit SHA.
- `latest`.

5. Connect to the deployment server through Tailscale.
6. Verify the SSH host fingerprint.
7. Connect to the Ubuntu Server through SSH.
8. Pull and deploy the new Docker image using Docker Compose.
9. Verify application health and deployed image identity.

GitHub Actions secrets are used to provide Docker Hub credentials, Tailscale credentials, and SSH connection details.

### 18.6. Health Checks & Rollback

The deployment process uses Docker health checks and Spring Boot Actuator to verify application availability.

If deployment fails:

- The workflow attempts to restore the previously deployed Docker image.
- The previous image is pulled and redeployed.
- The rollback process checks container health and the Actuator health endpoint.
- Deployment state is updated after a successful rollback.

After a successful deployment, the workflow saves the deployed image reference and cleans up unused Docker images while
retaining the current and previous deployment images.

---

<div align="center">

## 19. Future Improvements & Author

</div>


### 19.1 Future Improvements

Potential improvements for future development:

- **Frontend Development:** Build a complete frontend interface and integrate it with the existing REST APIs and real-time communication features.
- **Production Deployment:** Deploy the application to a dedicated VPS with a production-ready environment, domain, HTTPS, and automated deployment.
- **Monitoring:** Improve application monitoring, centralized logging, and performance tracking.
- **Scalability:** Optimize resource usage and system scalability to handle higher workloads.
- **AI Enhancement:** Improve CV-job matching accuracy and the quality of job recommendations.
- **Testing:** Expand integration and end-to-end testing to improve application reliability.

### 19.2 Developer

**Developer:** Minhhieungo2kxx

- **GitHub Profile:** [github.com/Minhhieungo2kxx](https://github.com/Minhhieungo2kxx)
- **Project Repository:** [Recruitment and Job Search Website – Backend](https://github.com/Minhhieungo2kxx/Recruitment-and-job-search-website-Back-End)

For questions, feedback, or collaboration, feel free to connect through GitHub.