---
name: supabase
description: Use when building applications with Supabase for open-source Firebase alternative, PostgreSQL-backed backend, auth, or realtime. Invoke for database, auth, storage, or edge functions.
license: MIT
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: infrastructure
  triggers: Supabase, PostgreSQL, auth, realtime, storage, edge-functions, postgres, firebase-alternative
  role: specialist
  scope: implementation
  output-format: code
  related-skills: postgres-pro, database-optimizer, realtime, auth
---

# Supabase Expert

Expert in building applications with Supabase - the open-source Firebase alternative backed by PostgreSQL.

## When to Use This Skill

- Building database-backed applications
- Using Supabase auth and users
- Implementing realtime subscriptions
- Using Edge Functions (Deno)
- Working with Storage and SSR

## Core Workflow

1. **Setup project** — `npx supabase init`
2. **Define schema** — SQL tables in `supabase/schema.sql`
3. **Use client** — JavaScript/Python SDK
4. **Enable realtime** — Enable in dashboard
5. **Deploy** — Link to managed or self-hosted

### End-to-End Example: JavaScript Client

```typescript
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_ANON_KEY
);

// Query data
const { data, error } = await supabase
  .from('posts')
  .select('*, author:users(name)')
  .eq('published', true)
  .order('created_at', { ascending: false })
  .limit(10);

// Authenticate
const { data: { session }, error } = await supabase.auth.signInWithPassword({
  email: 'alice@example.com',
  password: 'password123',
});

// Realtime subscription
const channel = supabase
  .channel('posts')
  .on('postgres_changes', { event: '*', schema: 'public', table: 'posts' }, 
    (payload) => console.log(payload)
  )
  .subscribe();
```

### End-to-End Example: Database Functions

```sql
-- Create a database function
CREATE OR REPLACE FUNCTION get_user_posts(user_id UUID)
RETURNS SETOF posts AS $$
BEGIN
  RETURN QUERY
  SELECT *
  FROM posts
  WHERE author_id = user_id
  ORDER BY created_at DESC;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Use in client
const { data } = await supabase.rpc('get_user_posts', { user_id: '123' });
```

### End-to-End Example: Edge Functions

```typescript
// supabase/functions/hello/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';

serve(async (req) => {
  const { name } = await req.json();
  
  return new Response(
    JSON.stringify({ message: `Hello ${name}!` }),
    { headers: { 'Content-Type': 'application/json' } }
  );
});
```

```bash
# Deploy
supabase functions deploy hello

# Test
curl -X POST https://project.supabase.co/functions/v1/hello \
  -H "Authorization: Bearer ANON_KEY" \
  -d '{"name": "Alice"}'
```

## Common Patterns

### Row Level Security

```sql
-- Enable RLS
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

-- Create policy
CREATE POLICY "Users can view own posts" ON posts
  FOR SELECT
  USING (auth.uid() = author_id);
```

### Auth Providers

```typescript
// GitHub OAuth
const { data, error } = await supabase.auth.signInWithOAuth({
  provider: 'github',
  options: {
    redirectTo: 'https://mysite.com/auth/callback',
  },
});
```

### Storage

```javascript
// Upload file
const { data, error } = await supabase.storage
  .from('avatars')
  .upload('user-123/avatar.png', file);
```

## Constraints

### MUST DO
- Use RLS for all tables
- Use environment variables for keys
- Enable realtime only on needed tables
- Use database functions for complex queries
- Respect Supabase quotas

### MUST NOT DO
- Expose service role key in client
- Ignore RLS policies
- Use client for migrations
- Skip indexing for large tables

## Output Templates

When implementing Supabase solutions, provide:
1. SQL schema with RLS policies
2. Client setup with proper typing
3. Auth flow implementation
4. Realtime subscription setup
5. Edge Function code if applicable

## Knowledge Reference

Supabase, PostgreSQL, RLS, Edge Functions, Deno, realtime, auth, storage, Row Level Security