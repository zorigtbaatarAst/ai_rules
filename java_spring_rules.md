# Java / Spring Boot Rules

## Layering
- Controller = request/response only
- Service = business logic
- Repository = data access only

## Rules
- Avoid N+1 queries
- Use DTO where needed
- Validate input early
- Fail fast
- Always consider null safety
- Use pagination
- Use projection when full entity not needed
