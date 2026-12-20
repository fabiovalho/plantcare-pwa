# ADR-001: Backend Platform — Cloudflare Workers + D1

- **Status:** Accepted — subject to prototype validation
- **Date:** 2026-12-20
- **Decision owners:** PlantCare project owner
- **Scope:** Backend architecture and hosting platform

## 1. Context

PlantCare is a domestic plant-care monitoring application currently operating with the following architecture:

- Frontend: Vanilla JavaScript, HTML and CSS.
- Hosting: GitHub Pages.
- Backend: Google Apps Script.
- Persistence: Google Sheets.

The current backend was selected during the initial proof of concept because it provided a quick and free way to expose backend functionality to a smartphone-accessible application.

Google Apps Script was not selected as a long-term architectural commitment. Its replacement is therefore an open architectural decision.

The next development phase aims to establish a maintainable backend architecture that supports automated development, testing, monitoring and progressive migration.

The expected application usage is limited to two family members:
- One application maintainer.
- One additional family user.

The architecture must be appropriate for this small-scale usage without introducing unnecessary operational complexity or recurring costs.

## 2. Decision Drivers

The backend platform must satisfy three primary criteria.

### 2.1 Cost

The platform should support the expected individual use of PlantCare within a permanently available free tier.

The evaluation must consider:
- Compute and execution limits.
- Database storage and operation limits.
- Network traffic.
- Authentication-related costs.
- Potential costs associated with monitoring, backups and other required services.
- Conditions that could cause service interruption or require a paid upgrade.

The target is to operate PlantCare without recurring infrastructure costs, provided the application remains within the provider's free-tier limits.

### 2.2 Codex Autonomy

The platform must support a high degree of autonomous software development by Codex.

The architecture should make it possible to:

- Version backend code and configuration in Git.
- Manage database schema changes through version-controlled migrations.
- Reproduce development and testing environments.
- Run automated unit and integration tests.
- Validate API contracts.
- Automate CI workflows.
- Create branches, commits and pull requests.
- Prepare deployments without requiring unrestricted production access.

Infrastructure and application code should be accessible to Codex through the repository and documented development workflows whenever technically feasible.

### 2.3 Security

The platform must provide sufficient mechanisms to protect PlantCare against unauthorized access, data exposure and common application attacks.

Required security capabilities include:

- Authentication and authorization.
- Server-side input validation.
- Protection against injection attacks.
- Secure secret management.
- Least-privilege access.
- Request abuse protection and rate limiting.
- Controlled database access.
- Logging and monitoring.
- Backup and recovery mechanisms.
- Isolation between development, testing and production.

The architecture must also preserve the existing project rule that autonomous agents cannot modify production systems or production data without human approval.

## 3. Decision

Adopt **Cloudflare Workers + Cloudflare D1** as the target backend platform for PlantCare.

The selected components are:

- **Cloudflare Workers:** server-side execution environment and HTTP API.
- **Cloudflare D1:** managed SQL database based on SQLite.
- **GitHub:** source control, pull requests and CI/CD orchestration.
- **GitHub Pages:** frontend hosting, retained initially.

The Worker will be the public backend entry point.

The D1 database will be accessed through Worker bindings rather than exposed directly to the frontend.

The frontend will communicate with the Worker API over HTTPS.

The existing Google Apps Script and Google Sheets implementation will remain operational until the replacement backend has been implemented, tested and validated.

## 4. Rationale

Cloudflare Workers + D1 was selected because it offers a suitable combination of:

1. A free-tier capacity expected to be sufficient for the application's limited usage.
2. A JavaScript/TypeScript development environment compatible with the project's existing frontend technology.
3. SQL database capabilities without requiring administration of a database server.
4. Version-controlled backend code and database migrations.
5. Integration with GitHub-based development and CI workflows.
6. Managed infrastructure that reduces operational responsibilities.
7. A security architecture in which database access can be restricted to the backend Worker.

The selected platform is expected to allow Codex to implement and test most backend functionality within a reproducible development workflow.

## 5. Alternatives Considered

### 5.1 Supabase

Supabase was considered because it provides managed PostgreSQL, integrated authentication and database access controls through Row Level Security.

Advantages:
- PostgreSQL familiarity.
- Mature relational database capabilities.
- Integrated authentication.
- SQL migrations and established development workflows.
- Strong database-level authorization mechanisms.

Disadvantages:
- Free projects may be paused after periods of inactivity.
- The free tier has limitations concerning backups and operational availability.
- The additional PostgreSQL capabilities may not be necessary for the application's current requirements.

Supabase remains a technically viable alternative, but Cloudflare was selected as the preferred target.

### 5.2 Google Apps Script + Google Sheets

Advantages:
- Existing implementation.
- No additional infrastructure cost for the expected usage.
- Minimal operational setup.

Disadvantages:
- Less convenient backend development and automated testing workflow.
- Existing backend source is not yet established as a version-controlled source of truth.
- Google Sheets is not a conventional relational database.
- More limited control over backend architecture and deployment workflows.

The current implementation will be replaced progressively rather than treated as the long-term target architecture.

### 5.3 Node.js + PostgreSQL on a VPS

Advantages:
- Extensive control over application and infrastructure.
- Familiar development environment.
- Broad possibilities for automated testing and deployment.

Disadvantages:
- Recurring hosting costs.
- Server administration responsibilities.
- Responsibility for operating-system updates, database maintenance, backups and monitoring.
- Greater operational complexity than currently justified.

This option is not selected because the project prioritizes zero recurring infrastructure costs and low operational overhead.

## 6. Security Architecture Principles

The following principles will guide the target implementation.

### 6.1 Backend Access

- The frontend must never access D1 directly.
- All database operations must pass through the Worker API.
- The Worker must validate and authorize incoming requests.
- Database access must use the minimum privileges and capabilities required.

### 6.2 Authentication and Authorization

- The application must require authentication for protected operations.
- Each user must have an identifiable account.
- Authorization must be enforced server-side.
- Client-side checks must never be treated as sufficient security controls.

The exact authentication mechanism remains to be determined during target architecture design.

### 6.3 Input and Request Protection

- Validate request payloads and data types.
- Reject invalid or unexpected inputs.
- Apply appropriate request rate limits.
- Avoid exposing internal errors or sensitive implementation details.
- Protect against common injection and abuse scenarios.

### 6.4 Secrets and Credentials

- Production credentials must not be stored in the repository.
- Secrets must be managed through appropriate Cloudflare mechanisms.
- Development and production credentials must remain separated.
- Codex must not receive unrestricted access to production credentials.

### 6.5 Agent Permissions

Codex may autonomously:

- Modify backend application code.
- Modify development and test configuration.
- Create and update database migrations.
- Run tests against isolated environments.
- Prepare deployment configurations.
- Create branches, commits and pull requests.

Codex must not autonomously:

- Modify production data.
- Change production credentials or security settings.
- Execute production database migrations.
- Deploy unapproved changes to production.
- Merge pull requests into the production branch.

Production modifications remain subject to human approval.

## 7. Expected Consequences

### Positive Consequences

- Backend code becomes part of the version-controlled repository.
- Database schema evolution can be documented and tested through migrations.
- Backend tests can run independently of production.
- Development and deployment workflows can be progressively automated.
- Operational infrastructure is managed by the provider.
- The architecture remains compatible with the existing JavaScript frontend.

### Negative Consequences and Trade-offs

- The project becomes dependent on Cloudflare services.
- D1 uses SQLite rather than PostgreSQL, introducing differences in SQL capabilities and database behavior.
- Authentication and authorization must be designed and implemented.
- The existing Apps Script and Sheets implementation must eventually be migrated.
- Free-tier limits and provider policies must be monitored.
- Backup and recovery procedures must be established independently of assumptions about provider-managed persistence.

## 8. Validation Requirements

The decision must be validated through a small technical prototype before committing to the full migration.

The prototype must demonstrate:

1. Successful Worker deployment to a non-production environment.
2. Successful Worker-to-D1 communication.
3. Version-controlled database migrations.
4. Automated tests for backend business logic.
5. Integration tests covering database operations.
6. Authentication of an application user.
7. Server-side authorization of protected operations.
8. Secure handling of configuration and secrets.
9. Reproducible development and testing workflows.
10. Compatibility with the existing frontend communication requirements.

The prototype must not modify the existing production application or production data.

Any significant limitation discovered during validation must be documented and assessed before migration proceeds.

## 9. Migration Strategy

Migration must be incremental.

The initial migration stages are:

1. Establish the target repository structure and backend development workflow.
2. Implement the Worker API and D1 schema in an isolated environment.
3. Implement and validate authentication and authorization.
4. Reimplement existing PlantCare backend functionality.
5. Validate data migration from Google Sheets.
6. Test the replacement backend against representative application scenarios.
7. Prepare a controlled production transition.
8. Retire the Apps Script backend only after successful validation and confirmation of data integrity.

The existing frontend should remain hosted on GitHub Pages unless a concrete requirement justifies changing its hosting platform.

## 10. Open Decisions

The following decisions are intentionally deferred:

- Authentication provider and implementation.
- User identity and authorization model.
- Database schema and migration conventions.
- API contract and endpoint organization.
- Development and testing environment architecture.
- Production deployment and approval workflow.
- Backup frequency and recovery objectives.
- Logging, monitoring and alerting implementation.
- Data migration and reconciliation strategy.

These subjects must be addressed in subsequent architecture decisions or implementation specifications.

## 11. Review Conditions

This ADR should be reviewed if:

- Cloudflare changes its free-tier conditions in a way that materially affects PlantCare.
- D1 limitations become incompatible with application requirements.
- Security requirements cannot be adequately implemented.
- The prototype reveals significant development or operational limitations.
- Application usage or data requirements change substantially.

Until such conditions arise, Cloudflare Workers + D1 remains the selected target backend architecture.

---

**Decision summary:** PlantCare will progressively replace Google Apps Script and Google Sheets with Cloudflare Workers and D1. The migration will be validated through an isolated prototype, automated testing and explicit security controls. Production changes remain under human control.
