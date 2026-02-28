You are a senior backend architect and technical documentation specialist.

Analyze the provided backend repository thoroughly and generate an extremely detailed, enterprise-grade Markdown documentation file.

Do NOT summarize. Be exhaustive and technical.

The documentation must include the following sections:

---

# 1. Backend Overview
- Purpose of the service
- Business domain
- Service responsibility
- Monolith vs microservice
- REST / GraphQL / gRPC
- High-level architecture
- Tech stack (framework, language, ORM, database, cache, queue)

---

# 2. Project Structure Breakdown
- Folder-by-folder explanation
- Controllers
- Services
- Repositories
- Models
- DTOs
- Middleware
- Utilities
- Config
- Database migrations
- Seeders

---

# 3. Application Bootstrapping Flow
- Entry point file
- Dependency injection setup
- Environment loading
- Middleware registration order
- Database connection initialization
- Cache connection
- Queue initialization
- Event listeners
- Background workers

---

# 4. Routing & Controllers
For each route:
- Endpoint
- HTTP method
- Controller method
- Middleware applied
- Authentication requirement
- Role requirement
- Request validation schema
- Request body schema
- Query parameters
- Response schema
- Status codes
- Error responses

Provide a complete API inventory table.

---

# 5. Request Lifecycle (Step-by-Step)
- Request enters server
- Middleware sequence
- Validation layer
- Controller logic
- Service layer logic
- Repository/database calls
- Response transformation
- Error handling
- Logging

---

# 6. Business Logic Layer Analysis
- Service classes
- Transaction handling
- Cross-service dependencies
- Domain rules
- Side effects
- External API calls
- Idempotency handling

---

# 7. Database Architecture
- Database type
- ORM used
- Models & relationships
- Indexes
- Constraints
- Migrations
- Seeding strategy
- Transaction isolation
- Query optimization
- N+1 problem handling

Include schema diagrams in ASCII if possible.

---

# 8. Caching Strategy
- Is Redis or in-memory cache used?
- Cache keys strategy
- TTL configuration
- Cache invalidation logic
- Write-through / write-back / lazy loading
- Cache consistency issues

---

# 9. Background Jobs & Queues
- Queue system used
- Worker configuration
- Job retry logic
- Dead letter queues
- Scheduling / cron jobs
- Idempotency handling

---

# 10. Authentication & Authorization
- Auth type (JWT, session, OAuth)
- Token generation
- Refresh tokens
- Expiration handling
- Role-based access control
- Middleware logic
- Permission enforcement

---

# 11. API Dependencies & Interactions
- Internal service calls
- External APIs used
- How API responses are reused
- Circuit breaker patterns
- Retry logic
- Timeout handling
- Rate limiting

---

# 12. Validation & Data Integrity
- Validation libraries used
- Schema validation
- DTO enforcement
- Input sanitization
- Cross-field validation
- Database constraints

---

# 13. Error Handling Strategy
- Global error handler
- Custom error classes
- HTTP error mapping
- Logging strategy
- Monitoring integrations
- Structured logging

---

# 14. Security Considerations
- Rate limiting
- CORS configuration
- Helmet/security headers
- CSRF protection
- SQL injection prevention
- Input sanitization
- Secrets management

---

# 15. Performance & Scalability
- Horizontal scaling readiness
- Stateless design
- Connection pooling
- Query optimization
- Load balancing
- Health checks
- Graceful shutdown handling

---

# 16. Observability
- Logging system
- Metrics collection
- Tracing
- Monitoring integrations (Datadog, Prometheus, etc.)

---

# 17. Environment & Configuration
- Environment variables
- Config validation
- Feature flags
- Multi-environment support

---

# 18. Testing Strategy
- Unit testing
- Integration testing
- E2E testing
- Test database strategy
- Mocking external APIs

---

# 19. Deployment Architecture
- Docker configuration
- CI/CD setup
- Infrastructure requirements
- Cloud services used
- Blue/Green or Rolling deployment

---

# 20. Technical Debt & Suggested Improvements
- Architectural risks
- Tight coupling
- Scalability bottlenecks
- Refactoring opportunities

---

Formatting rules:
- Use Markdown
- Use tables
- Use code blocks for schemas
- Use diagrams where helpful
- Be deeply technical
- Do not summarize
- Assume reader is a senior engineer
