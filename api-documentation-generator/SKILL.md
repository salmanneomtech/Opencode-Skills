---
name: api-documentation-generator
description: Generate comprehensive, accurate API documentation from source code. Use when creating or updating API documentation, generating OpenAPI specs, or when users mention API docs, endpoints, or documentation.
license: MIT
allowed-tools: Read, Grep, Glob, Write, WebFetch
metadata:
  author: https://github.com/luongnv89
  version: "1.0.0"
  domain: documentation
  triggers: API docs, endpoint documentation, OpenAPI, Swagger, documentation generator
  role: specialist
  scope: generation
  output-format: documentation
---

# API Documentation Generator

Generates API documentation including:

## Output Types

- OpenAPI/Swagger specifications
- API endpoint documentation
- SDK usage examples
- Integration guides
- Error code references
- Authentication guides

## Documentation Structure

### For Each Endpoint

```markdown
## GET /api/v1/users/:id

### Description
Brief explanation of what this endpoint does

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| id | string | Yes | User ID |

### Response

**200 Success**
```json
{
  "id": "usr_123",
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2025-01-15T10:30:00Z"
}
```

**404 Not Found**
```json
{
  "error": "USER_NOT_FOUND",
  "message": "User does not exist"
}
```

### Examples

**cURL**
```bash
curl -X GET "https://api.example.com/api/v1/users/usr_123" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**JavaScript**
```javascript
const user = await fetch('/api/v1/users/usr_123', {
  headers: { 'Authorization': 'Bearer token' }
}).then(r => r.json());
```

**Python**
```python
response = requests.get(
    'https://api.example.com/api/v1/users/usr_123',
    headers={'Authorization': 'Bearer token'}
)
user = response.json()
```

## Workflow

1. **Analyze** — Read source code to identify API endpoints
2. **Extract** — Gather parameter types, request/response schemas
3. **Document** — Generate structured documentation with examples
4. **Validate** — Ensure all endpoints are documented

## Constraints

- Include code examples in multiple languages
- Document all error responses
- Specify authentication requirements
- Keep documentation in sync with code