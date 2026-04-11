---
name: pocketbase
description: Use when building applications with PocketBase for embedded Go-based backend, real-time subscriptions, or SQLite-backed backend. Invoke for CRUD, auth, realtime, or scaling patterns.
license: MIT
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: infrastructure
  triggers: PocketBase, embedded backend, realtime, Go backend, SQLite, Turso, realtime subscriptions
  role: specialist
  scope: implementation
  output-format: code
  related-skills: sqlite, turso, database-optimizer, realtime
---

# PocketBase Expert

Expert in building applications with PocketBase - the Go-based embedded backend.

## When to Use This Skill

- Building local-first apps with embedded backend
- Using PocketBase auth and users system
- Implementing real-time subscriptions
- Scaling from development to production
- Working with File storage and S3

## Core Workflow

1. **Start server** — `go run pocketbase serve`
2. **Define collections** — Create in Admin UI or via API
3. **Use SDK** — JavaScript/Python SDK for client
4. **Enable realtime** — Subscribe to record changes
5. **Scale** — Consider migration path

### End-to-End Example: JavaScript SDK

```javascript
import PocketBase from 'pocketbase';

const pb = new PocketBase('http://127.0.0.1:8090');

// Authenticate
const authData = await pb.collection('users').authWithPassword(
  'alice@example.com',
  'password123'
);
console.log(authData.token); // JWT token

// Create record
const record = await pb.collection('posts').create({
  title: 'Hello World',
  content: 'This is my first post',
});

// Realtime subscription
pb.collection('posts').subscribe('*', function (e) {
  console.log(e.action); // "create", "update", "delete"
  console.log(e.record);
});
```

### End-to-End Example: Go Backend

```go
package main

import (
    "log"
    "github.com/pocketbase/pocketbase"
    "github.com/pocketbase/pocketbase/tools/router"
)

func main() {
    app := pocketbase.New()

    if err := app.Start(); err != nil {
        log.Fatal(err)
    }
}
```

### End-to-End Example: Admin API

```bash
# Login as admin
curl -X POST http://127.0.0.1:8090/api/admins/auth-with-password \
  -H "Content-Type: application/json" \
  -d '{"identity": "admin@example.com", "password": "password123"}'

# Create collection
curl -X POST http://127.0.0.1:8090/api/collections \
  -H "Content-Type: application/json" \
  -H "Authorization: YOUR_ADMIN_TOKEN" \
  -d '{
    "name": "posts",
    "type": "base",
    "schema": [
      {"system": false, "name": "title", "type": "text", "required": true},
      {"system": false, "name": "content", "type": "editor", "required": true}
    ]
  }'
```

## Common Patterns

### Auth with Email

```javascript
// Register new user
await pb.collection('users').create({
  email: 'alice@example.com',
  password: 'password123',
  passwordConfirm: 'password123',
});

// Login
await pb.collection('users').authWithPassword(
  'alice@example.com',
  'password123'
);

// Refresh auth
await pb.collection('users').authRefresh();
```

### File Upload

```javascript
const formData = new FormData();
formData.append('title', 'My Image');
formData.append('image', fileInput.files[0]);

await pb.collection('images').create(formData);
```

### Filtering and Sorting

```javascript
// Filter by field
const records = await pb.collection('posts').getList(1, 20, {
  filter: 'created >= "2024-01-01" && published = true',
  sort: '-created',
});

// Full-text search
const records = await pb.collection('posts').getList(1, 20, {
  filter: 'title ~ "hello"',
});
```

## Scaling Path

For production:

1. **Single instance** — Default for dev
2. **Proxy with sticky sessions** — For multiple instances
3. **External SQLite** — Turso for better concurrency
4. **Docker** — For containerized deployment

```bash
# Use external SQLite (Turso)
PB_SQLITE_URI="libsql://..."

# Docker
docker run -d -p 8090:8090 \
  -v ./pb_data:/pb_data \
  pocketbase/pocketbase:latest serve
```

## Constraints

### MUST DO
- Use environment variables in production
- Enable auth rules for collections
- Use realtime filter for specific events
- Backup database regularly
- Consider scaling path early

### MUST NOT DO
- Expose admin UI publicly
- Use default admin credentials in production
- Ignore realtime performance impact
- Use embedded for high-write workloads

## Output Templates

When implementing PocketBase solutions, provide:
1. Collection schema definition
2. SDK setup with proper typing
3. Auth flow implementation
4. Realtime subscription setup
5. Scaling considerations

## Knowledge Reference

PocketBase, Go backend, embedded SQLite, realtime subscriptions, JWT auth, collections, Admin UI, Docker, Turso migration