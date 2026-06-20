# WellU Wellness Platform

WellU is a full-stack graduation project for a fitness and wellness platform. The system combines a Flutter frontend with a microservices-based backend responsible for authentication, user profile management, personalized workout and nutrition generation, educational content delivery, community features, and AI-powered plan inference.

The backend is structured around clear service boundaries: a Spring Boot user domain service, a Spring Boot workout and nutrition orchestration service, a Spring Boot education service, a Spring Boot community service, and a Python FastAPI AI service that integrates with external LLM APIs. The Flutter client acts as the user-facing application layer, consuming the backend APIs and presenting the generated plans, profile data, educational content, community features, and progress-related features.

## Architecture

```mermaid
flowchart LR
    Client["Flutter Frontend"]
    UserSvc["User Management Service<br/>Spring Boot"]
    WorkoutSvc["Workout & Nutrition Service<br/>Spring Boot"]
    EducationSvc["Education Service<br/>Spring Boot"]
    CommunitySvc["Community Service<br/>Spring Boot"]
    AISvc["AI Service<br/>FastAPI + LangChain"]
    UserDB["PostgreSQL<br/>user_management"]
    WorkoutDB["PostgreSQL<br/>workout_nutrition"]
    EducationDB["PostgreSQL<br/>education"]
    CommunityDB["PostgreSQL<br/>wellu_community"]
    CommunityGraph["Neo4j<br/>community graph"]
    LLM["External LLM API"]

    Client --> UserSvc
    Client --> WorkoutSvc
    Client --> EducationSvc
    Client --> CommunitySvc
    UserSvc --> UserDB
    WorkoutSvc --> WorkoutDB
    EducationSvc --> EducationDB
    CommunitySvc --> CommunityDB
    CommunitySvc --> CommunityGraph
    WorkoutSvc --> UserSvc
    WorkoutSvc --> AISvc
    EducationSvc --> AISvc
    AISvc --> LLM
```

## Services

### Frontend Application
- Built with Flutter as the client-facing application layer.
- Consumes backend REST APIs for authentication, profile management, workout generation, nutrition generation, educational content, and community interactions.
- Acts as the entry point for users interacting with the platform across the mobile UI.
- Delegates business logic, persistence, and AI orchestration to backend services rather than embedding domain logic in the client.

### 1. User Management Service
- Owns registration, login, JWT-based authentication, and user profile management.
- Manages health profile data including injuries, allergies, and medications.
- Stores goals, progress entries, and exercise logs.
- Exposes authenticated endpoints used by other services to retrieve structured user context for downstream plan generation.

### 2. Workout & Nutrition Service
- Acts as the orchestration layer for personalized plan generation.
- Receives authenticated generation requests from the client.
- Calls the user service to retrieve generation inputs derived from the authenticated user profile.
- Calls the AI service synchronously over HTTP to generate workout or nutrition plans.
- Persists generated workout and nutrition plans in PostgreSQL and returns structured results to the caller.

### 3. Education Service
- Owns quiz and question management features for wellness education flows.
- Supports quiz creation, CSV-based question import, quiz attempts, and daily fact retrieval.
- Calls the AI service to generate daily fact content.
- Persists quizzes, questions, quiz attempts, and daily facts in PostgreSQL.

### 4. Community Service
- Owns social and community-facing interactions.
- Supports post creation and deletion as well as follow and unfollow relationships.
- Stores post data in PostgreSQL.
- Stores follow graph relationships in Neo4j for follower and following queries.

### 5. AI Service
- Implemented with FastAPI and LangChain.
- Provides `/generate-workout`, `/generate-nutrition`, and `/generate-daily-fact` endpoints.
- Uses external LLM APIs only; no local LLM inference is part of the active generation flow.
- Applies prompt templates and structured output parsing using Pydantic schemas to keep AI responses machine-readable and compatible with downstream services.

## Technical Highlights

- Full-stack architecture with a Flutter client and microservices-based backend.
- Microservices architecture with service-level separation of concerns.
- Spring Boot 3 + Java 21 for core backend services.
- FastAPI for AI-facing inference APIs.
- PostgreSQL with Flyway migrations for schema management.
- Neo4j for community graph relationships.
- JWT authentication with stateless request processing.
- OpenFeign-based synchronous inter-service communication.
- Dockerized service packaging and per-service Docker Compose setups.
- DTO / mapper / service / repository layering for maintainable backend structure.

## Authentication & Security

- Authentication is handled centrally in the user management service.
- Passwords are stored using BCrypt hashing.
- Successful login returns a signed JWT containing the authenticated user identifier.
- Protected endpoints rely on stateless JWT validation through a custom security filter.
- Downstream plan generation requests forward the same bearer token when calling the user service, allowing the user service to remain the source of truth for identity resolution.

## Data Ownership

The current implementation follows service-level data ownership:

- `user_management` database
  - Users
  - Profiles
  - Health profiles
  - Goals
  - Progress entries
  - Exercise logs

- `workout_nutrition` database
  - Workout plans
  - Workout days
  - Exercises
  - Nutrition plan entities
  - Meals
  - Food items

- `education` database
  - Quizzes
  - Questions
  - Quiz attempts
  - Daily facts

- `wellu_community` database
  - Posts

- `community` graph database
  - Follow relationships

This separation reduces direct coupling between domains and makes it possible to evolve each service independently.

## Request Flow

Example: workout generation

1. The client sends `POST /workouts/generate` with a bearer token.
2. The workout service forwards the token to the user service.
3. The user service validates the token and returns a reduced DTO containing user-specific workout inputs.
4. The workout service maps that DTO into an AI request contract.
5. The AI service generates a structured workout plan using an external LLM.
6. The workout service maps the response into domain entities, stores the generated workout plan, and returns the result to the client.

The nutrition generation flow follows the same orchestration pattern, with service-specific DTOs and prompts.

The education service follows a similar pattern for AI-assisted daily facts, while the community service manages its own persistence and graph relationships without routing through the AI service.

## Frontend Role

- The Flutter application is responsible for user interaction, API consumption, and presentation of generated content.
- Authentication tokens issued by the backend are used by the client to access protected endpoints.
- The frontend remains decoupled from backend implementation details by interacting through REST contracts rather than direct database or service-level coupling.
- This separation allows the mobile client and backend services to evolve independently.

## Tech Stack

- Flutter
- Dart
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- OpenFeign
- Flyway
- PostgreSQL
- Neo4j
- Docker / Docker Compose
- Python
- FastAPI
- LangChain
- OpenAI-compatible LLM APIs

## Repository Structure

```text
.
|-- frontend (Flutter application)
|-- user-management-service
|-- wellu-workout-and-nutrition-service
|-- wellu-education-service
|-- wellu-community-service
|-- WellU-AI-Service
`-- AI_service
```

## Running Locally

### Prerequisites
- Java 21
- Maven
- Python 3.12+
- PostgreSQL via Docker
- Neo4j via Docker
- Docker and Docker Compose

### Start the user management service

```powershell
cd user-management-service
docker compose up --build
```

Runs on `http://localhost:8081`

### Start the workout and nutrition service

```powershell
cd wellu-workout-and-nutrition-service
docker compose up --build
```

Runs on `http://localhost:8082`

### Start the education service

```powershell
cd wellu-education-service
docker compose up --build
```

Runs on `http://localhost:8083`

### Start the community service

```powershell
cd wellu-community-service
docker compose up --build
```

Runs on `http://localhost:8084`

### Start the AI service

```powershell
cd WellU-AI-Service
pip install -r requirements.txt
python run.py
```

Runs on `http://127.0.0.1:8000`

## Engineering Focus

This project was built as a graduation project with an emphasis on backend system design rather than a monolithic CRUD implementation. The main engineering goals were:

- building an end-to-end platform with a Flutter frontend and service-oriented backend
- designing clean service boundaries
- separating transactional business logic from AI inference logic
- implementing JWT-based stateless authentication
- modeling domain data with migration-managed PostgreSQL schemas
- supporting dedicated education and community domains through separate services
- exposing machine-oriented APIs suitable for service-to-service consumption
- keeping the system deployable in local containerized environments


## Authors

- Abdelrahman Tawfik
- Maryam Ayman
- Omar Khaled
- Rola Khaled
- Youssef Kawouk



<!--

**Here are some ideas to get you started:**

A short introduction - what is your organization all about?
Contribution guidelines - how can the community get involved?
Useful resources - where can the community find your docs? Is there anything else the community should know?
Fun facts - what does your team eat for breakfast?
Remember, you can do mighty things with the power of [Markdown](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-syntax)
-->
