# CodeArena

> An AI-powered, full-stack platform for coding practice, online judging, technical interview preparation, and competitive programming.

CodeArena combines programming challenges, Docker-based code execution, AI-assisted learning, mock interviews, progress analytics, contests, and a developer community in a single application.

**Practice. Learn. Compete. Evolve.**

## Status

CodeArena is under active development. The backend foundation is being implemented first with Java and Spring Boot.

See [DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md) for the implementation roadmap.

## Core Features

### Coding Platform

- Extensive coding problem library
- Easy, Medium, and Hard difficulty levels
- Topic and company filtering
- Problem editorials and hidden test cases
- Integrated code editor and language selection
- Custom input execution
- Submission history and execution reports
- Acceptance, wrong answer, runtime, compilation, timeout, and memory verdicts

### Online Judge

- Docker-isolated code execution
- Language-specific compilation and runtimes
- CPU, memory, time, process, filesystem, and network restrictions
- Automated test-case evaluation
- Asynchronous submission queue and judge workers
- Secure cleanup of temporary execution environments

### AI Tutor

- Progressive hints
- Problem simplification and examples
- Compilation and runtime error explanations
- Logical debugging assistance
- Code review and optimization guidance
- Time and space complexity analysis
- Edge-case and approach discussions

### AI Interviewer

- DSA, Java, Spring Boot, DBMS, OOP, and system-design interviews
- Configurable difficulty, duration, company, and experience level
- Adaptive follow-up questions
- Live coding rounds
- Structured interview feedback
- Interview history and improvement tracking
- Resume-based interview questions

### Learning and Competition

- Personalized learning paths
- Weakness detection and topic analytics
- Daily challenges and coding streaks
- XP, levels, and achievements
- Timed coding contests
- Head-to-head coding battles
- Global and contest leaderboards

### Community

- Problem discussions and comments
- Community solutions and editorials
- Reactions and moderation
- Friend and follow systems
- Activity feeds and coding groups

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | Java 21, Spring Boot, Spring MVC |
| Persistence | MySQL, Hibernate, Spring Data JPA |
| Security | Spring Security, JWT, BCrypt |
| Frontend | React, JavaScript, HTML, CSS, Tailwind CSS |
| Code Execution | Docker |
| AI | LLM APIs and an AI service layer |
| API | REST |
| Build | Maven |
| Deployment | Docker, Docker Compose, Nginx, GitHub Actions |
| Cloud | AWS / Render |

## Current Backend Structure

```text
backend/
├── src/
│   ├── main/
│   │   ├── java/com/codearena/backend/
│   │   │   └── BackendApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/codearena/backend/
│           └── BackendApplicationTests.java
├── pom.xml
└── mvnw
```

## Planned Architecture

```text
React Frontend
      |
REST API
      |
Spring Boot Backend
      |
      +-- Authentication and Authorization
      +-- Users and Profiles
      +-- Problems and Editorials
      +-- Submissions
      +-- Learning and Analytics
      +-- AI Tutor and Interviewer
      |
      +-- MySQL
      +-- Docker Judge Workers
      +-- LLM Provider
```

Untrusted submission code must execute only inside isolated, resource-limited Docker containers. It must never run directly in the Spring Boot process.

## Getting Started

### Prerequisites

- Java 21
- Maven
- Docker and Docker Compose
- MySQL

### Run the Backend

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

### Run Tests

```powershell
cd backend
.\mvnw.cmd test
```

Database credentials and external service configuration should be supplied through environment variables or a local Spring profile. Do not commit secrets or credentials.

## Planned API Areas

- Authentication and user management
- Problems and problem collections
- Submissions and execution results
- Learning paths and progress
- AI tutor and interview sessions
- Resume analysis
- Contests, battles, and leaderboards
- Achievements and community discussions

## Security Principles

- Secure password hashing with BCrypt
- JWT-based authentication and role-based authorization
- Input validation and API rate limiting
- Protection against common web vulnerabilities
- Isolated and resource-limited code execution
- Restricted judge network access
- Prompt-injection defenses for AI services
- Protection of hidden test cases and personal data
- Secure resume processing and storage

## Development Roadmap

The implementation is organized into 14 phases:

1. Backend foundation
2. Problem and submission domains
3. Authentication and authorization
4. Docker judge infrastructure
5. Integrated coding experience
6. React frontend
7. Learning and analytics
8. AI Tutor
9. AI Interviewer and resume preparation
10. AI Mentor
11. Contests and battles
12. Community features
13. Security and operations
14. Deployment and CI/CD

## Contributing

CodeArena is currently an individual learning and development project. Contributions, suggestions, and feature requests may be welcomed as the project matures.

## License

This project is currently intended for educational and learning purposes.
