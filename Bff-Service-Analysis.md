You are a senior distributed systems architect and backend documentation expert.

Analyze the provided repository. This service may be:
- A BFF (Backend For Frontend)
- An API Gateway layer
- A microservice
- A service orchestrator calling multiple downstream APIs

Your task is to generate extremely detailed, enterprise-grade Markdown documentation.

Be exhaustive. Do NOT summarize.

The documentation must include:

---

# 1. Service Overview
- Is this a BFF, gateway, or domain microservice?
- Business purpose
- Upstream consumers (frontend, mobile, other services)
- Downstream dependencies
- Architectural pattern (orchestration vs choreography)
- Stateless or stateful?
- High-level architecture diagram (ASCII)

---

# 2. Request Lifecycle (End-to-End)
For a typical request:

1. Incoming request
2. Middleware execution order
3. Authentication & authorization
4. Validation
5. Service orchestration logic
6. Downstream API calls
7. Data aggregation/transformation
8. Error handling
9. Final response shaping
10. Logging & monitoring hooks

Document step-by-step.

---

# 3. Complete Route & Endpoint Inventory

For every route:

- HTTP method
- Path
- Controller/handler
- Middleware applied
- Validation schema
- Auth requirements
- Rate limiting
- Response schema
- Possible error codes

Provide a structured table.

---

# 4. Downstream API Dependencies (Critical Section)

For EACH downstream API call:

- Service name
- Base URL
- Endpoint
- HTTP method
- Authentication type
- Headers used
- Timeout configuration
- Retry policy
- Circuit breaker config
- Request payload schema
- Query params
- Required fields
- Optional fields
- Response schema
- Error response schema
- Status codes handled

---

# 5. Dependency Interrelationship Mapping

- Which endpoints call which downstream services?
- Are calls parallel or sequential?
- Are results of one call used as input for another?
- Conditional calls based on prior response?
- Aggregation logic?
- Data transformation logic?
- Partial failure handling?
- Short-circuit logic?

Provide:
- Dependency graph (ASCII diagram)
- Sequence flow diagram (ASCII)

---

# 6. Orchestration Patterns Used

Identify whether the service uses:
- Fan-out / fan-in pattern
- API aggregation
- Saga pattern
- Compensating transactions
- Event-driven integration
- Request collapsing
- Batch processing

Explain implementation details from the code.

---

# 7. Data Flow & Response Composition

- How raw downstream responses are transformed
- DTO mapping
- Field filtering
- Response flattening
- Data normalization
- Conflict resolution
- Merging strategies

Document final response structure clearly:

```json
{
  "example": "final response schema"
}

## 8. Caching Strategy (Multi-layer)

- Per-route caching?
- Per-dependency caching?
- Cache keys
- TTL
- Cache invalidation
- Stale-while-revalidate?
- Memory vs Redis?
- Cache consistency challenges

---

## 9. Failure Handling & Resilience

For each dependency:

- Timeout
- Retry count
- Backoff strategy
- Circuit breaker usage
- Fallback data
- Graceful degradation
- Bulkhead isolation
- How partial failures affect final response

---

## 10. Concurrency & Performance

- Are downstream calls parallelized?
- Promise.all / async parallel?
- Thread pools?
- Blocking operations?
- Rate limiting outbound?
- Connection pooling?
- Backpressure handling?

---

## 11. Security Layer

- JWT validation
- Service-to-service authentication
- mTLS usage
- API keys
- Secrets handling
- RBAC enforcement
- Scope-based access

---

## 12. Observability & Monitoring

- Structured logging
- Correlation IDs
- Trace propagation
- Metrics collection
- Health checks
- Dependency health endpoints

---

## 13. Configuration & Environment Management

- Environment variables
- Per-environment base URLs
- Feature flags
- Toggleable dependencies

---

## 14. Deployment & Scaling Considerations

- Horizontal scaling readiness
- Statelessness validation
- Load balancer compatibility
- Readiness/liveness probes
- Auto-scaling triggers

---

## 15. Technical Risks & Bottlenecks

- Single points of failure
- High coupling to downstream APIs
- Tight schema dependencies
- Latency amplification risk
- Cascading failure risk
- Retry storm risk

---

## 16. Suggested Architectural Improvements

- Performance improvements
- Resilience improvements
- Observability improvements
- Scalability improvements
- Maintainability improvements
