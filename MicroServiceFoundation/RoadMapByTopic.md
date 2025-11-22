# MicroService

## Foundations

- Monolith vs microservices architecture (pros/cons, when to use)
- Service boundaries and domain-driven design basics (bounded contexts)
- Principles: loose coupling, high cohesion, scalability, fault tolerance

## Core Building Blocks

- Service discovery and registration
- API design (REST, gRPC, GraphQL)
- Inter-service communication (sync vs async, message queues, event streaming)
- Data management patterns (database-per-service, shared DB pitfalls)
- Distributed transactions (saga pattern, eventual consistency)

## Infrastructure & Deployment

- Containerization (Docker basics)
- Orchestration (Kubernetes, ECS, etc.)
- API Gateway and load balancing
- Configuration management and secrets handling

## Cross-Cutting Concerns

- Authentication & authorization (OAuth2, JWT, OpenID Connect)
- Logging, monitoring, observability (centralized logging, metrics, tracing)
- Error handling and retries
- Circuit breakers and rate limiting
- Versioning and backward compatibility of APIs

## Advanced Patterns

- Event-driven architecture (Kafka, RabbitMQ, etc.)
- CQRS (Command Query Responsibility Segregation)
- Event sourcing
- Strangler Fig pattern (migration from monolith)
- Sidecar pattern, Ambassador pattern, etc.

## Testing & Quality

- Unit, integration, and contract testing (e.g., Pact)
- Testcontainers for service isolation
- Chaos testing (resilience validation)

## DevOps & Scalability

- CI/CD pipelines for microservices
- Blue-green / canary deployments
- Service mesh (Istio, Linkerd)
- Auto-scaling and resource management

## Security & Compliance

- Zero trust principles
- Secure service-to-service communication (mTLS)
- Rate limiting and throttling
- Auditing and compliance logs