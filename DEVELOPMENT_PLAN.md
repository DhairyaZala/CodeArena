# CodeArena Development Plan

## Guiding Principles

- Build the core platform before AI, contests, and community features.
- Keep API, domain, persistence, security, and execution concerns separated.
- Use MySQL in development and Docker Compose; keep the application provider-independent.
- Never execute user submissions in the Spring Boot process.
- Add tests with each implementation phase and verify behavior through REST APIs.

## Current Baseline

The workspace currently contains a Spring Boot 4.1.3 backend skeleton with Java 21, Maven, JPA, validation, WebMVC, Actuator, MySQL, Lombok, and test dependencies. The application properties do not yet contain a database or security configuration, and no domain or API packages have been created.

## Phase 1: Backend Foundation

1. Configure MySQL and establish a local Docker Compose environment.
2. Create the package structure for authentication, users, problems, submissions, judge, and configuration.
3. Add shared API models for validation errors and consistent REST responses.
4. Implement health and configuration checks.
5. Add focused unit and integration tests.

**Exit criteria:** The backend starts reliably with MySQL, exposes documented health endpoints, and uses consistent error responses.

## Phase 2: Domain and Problem Management

1. Implement `User`, `Problem`, `ProblemExample`, `TestCase`, `Submission`, and supporting entities.
2. Add Spring Data repositories and database migrations.
3. Create CRUD APIs for problem management with role-based authorization.
4. Add search, topic, difficulty, company, and pagination filters.
5. Add bookmarks, editorials, and submission history.

**Exit criteria:** Administrators can publish problems and users can browse, filter, and read them.

## Phase 3: Authentication and Authorization

1. Add Spring Security and JWT dependencies.
2. Implement registration, login, logout strategy, refresh tokens, and password reset.
3. Hash passwords with BCrypt.
4. Add `USER`, `ADMIN`, and `MODERATOR` roles and method-level authorization.
5. Configure CORS, validation, rate limiting, and security headers.
6. Add authentication integration tests and negative security tests.

**Exit criteria:** Protected endpoints reject unauthenticated or unauthorized requests and credentials are stored securely.

## Phase 4: Submission and Judge Infrastructure

1. Define submission, language, verdict, execution, and test-case models.
2. Add an asynchronous submission queue.
3. Implement judge workers that run language runtimes in isolated Docker containers.
4. Enforce CPU, memory, time, network, filesystem, and process limits.
5. Capture compilation output and normalized execution results.
6. Generate verdicts for accepted, wrong-answer, runtime-error, compilation-error, and resource-limit cases.
7. Guarantee cleanup of containers and temporary files.
8. Ensure hidden test cases are never exposed through public APIs.

**Exit criteria:** A submitted solution is queued, executed safely, evaluated against test cases, and persisted with a final verdict.

## Phase 5: Integrated Coding Experience

1. Provide problem boilerplate generation by language.
2. Add custom-input execution.
3. Add submission history and detailed execution reports.
4. Implement problem statistics and user performance summaries.
5. Add language support incrementally, starting with Java.

**Exit criteria:** The backend supports the APIs needed for an editor to run, submit, and inspect solutions.

## Phase 6: React Frontend

1. Create a responsive React application with routing and authentication.
2. Build registration, login, profile, dashboard, problem list, and problem-detail pages.
3. Integrate the code editor and language selection.
4. Show run and submission results, history, editorials, and statistics.
5. Use an API client with centralized authentication and error handling.
6. Add loading, empty, permission, and failure states.

**Exit criteria:** A user can register, solve a problem, submit code, and review results end to end.

## Phase 7: Learning and Analytics

1. Track solved problems, streaks, topic accuracy, difficulty accuracy, and speed.
2. Implement learning paths and prerequisite sequencing.
3. Calculate weakness categories from submission outcomes.
4. Generate daily and weekly goals.
5. Add XP, levels, and achievement rules.
6. Build progress and leaderboard endpoints.

**Exit criteria:** The platform produces measurable progress data and recommends relevant next problems.

## Phase 8: AI Tutor

1. Add an AI provider abstraction and configuration.
2. Implement prompt templates and provider response validation.
3. Add progressive hints with one level of guidance per request.
4. Implement explanation, debugging, code review, complexity, optimization, and edge-case features.
5. Prevent prompts or data from exposing hidden test cases or private source code.
6. Apply request limits and usage tracking.
7. Add provider fallback behavior and timeout handling.

**Exit criteria:** AI features provide useful, bounded guidance without replacing the judge or exposing protected data.

## Phase 9: AI Interviewer and Resume Preparation

1. Define interview configuration and session entities.
2. Implement interview stages and dynamic follow-up generation.
3. Support DSA, Java, Spring Boot, DBMS, OOP, and system-design modes.
4. Add live-coding prompts and interview evaluation.
5. Implement secure resume upload, text extraction, skill detection, and question generation.
6. Store interview history and score trends.
7. Add voice interaction only after text sessions are stable.

**Exit criteria:** Users can complete text-based mock interviews and receive structured, persisted feedback.

## Phase 10: AI Mentor

1. Combine submission, learning, and interview data into a user profile.
2. Generate study plans and daily recommendations.
3. Identify recurring weaknesses and interview readiness.
4. Track recommendation completion and feedback.
5. Keep recommendations explainable and deterministic where possible.

**Exit criteria:** The mentor produces a personalized plan that evolves with verified user activity.

## Phase 11: Contests and Battles

1. Implement contests, contest problems, schedules, and registrations.
2. Add timed submissions and contest-specific rankings.
3. Implement virtual contests and historical records.
4. Add real-time coding battles and winner determination.
5. Introduce persistent ratings and leaderboards.

**Exit criteria:** Contests and battles use the existing judge and produce accurate rankings.

## Phase 12: Community Features

1. Implement problem discussions, comments, reactions, and moderation.
2. Add official and community solutions.
3. Add friends, follows, activity feeds, and groups.
4. Apply spam control and abuse reporting.
5. Moderate hidden-test-case and copyrighted solution leakage.

**Exit criteria:** Community features operate safely without bypassing submission or content rules.

## Phase 13: Security, Performance, and Operations

1. Add automated security checks and dependency updates.
2. Enforce API rate limits and request size limits.
3. Tune database indexes and queries.
4. Add structured logs and distributed tracing.
5. Configure metrics and dashboards.
6. Harden Docker, secrets, and network isolation.
7. Add backup and restore procedures.
8. Document threat models and failure recovery.

**Exit criteria:** The system has observable health, bounded resources, protected secrets, and documented recovery procedures.

## Phase 14: Deployment and CI/CD

1. Containerize the frontend and backend.
2. Create Docker Compose and environment-specific configuration.
3. Add GitHub Actions for build, test, security, and image publication.
4. Configure Nginx routing and TLS.
5. Deploy to a staging environment before production.
6. Add migrations, rollback, and smoke-test procedures.
7. Deploy and monitor the production environment.

**Exit criteria:** Changes can be tested, built, published, deployed, verified, and rolled back consistently.

## Recommended First Sprint

1. Update `application.properties` or environment configuration for MySQL.
2. Add Docker Compose for MySQL and the backend.
3. Create shared package structure and API error handling.
4. Implement the `User` entity, repository, registration, and login foundation.
5. Implement the `Problem` entity and read-only problem APIs.
6. Add integration tests for startup, persistence, validation, and API behavior.
7. Establish CI to run Maven tests on every change.
