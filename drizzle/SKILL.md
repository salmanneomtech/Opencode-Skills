---
name: drizzle
description: Use when building applications with Drizzle ORM for lightweight, type-safe SQL. Invoke for schema design, queries, or migrations with PostgreSQL, SQLite, or edge databases.
license: MIT
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: infrastructure
  triggers: Drizzle ORM, drizzle-orm, schema, queries, PostgreSQL, SQLite, type-safe SQL
  role: specialist
  scope: implementation
  output-format: code
  related-skills: postgres-pro, sqlite, prisma
---

# Drizzle ORM Expert

Expert in building applications with Drizzle ORM - the lightweight, type-safe SQL toolkit.

## When to Use This Skill

- Building type-safe database applications
- Using Drizzle with PostgreSQL or SQLite
- Defining schema with Drizzle Kit
- Writing queries with type safety
- Managing migrations

## Core Workflow

1. **Define schema** — Use Drizzle table definitions
2. **Generate client** — `drizzle-kit generate`
3. **Write queries** — Type-safe with Drizzle
4. **Run migrations** — `drizzle-kit migrate`
5. **Deploy** — Build for production

### End-to-End Example: Schema

```typescript
// schema.ts
import { pgTable, serial, text, timestamp, integer } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: serial('id').primaryKey(),
  name: text('name').notNull(),
  email: text('email').notNull().unique(),
  createdAt: timestamp('created_at').defaultNow(),
});

export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
```

### End-to-End Example: Queries

```typescript
import { db } from './db';
import { users } from './schema';

// Select
const allUsers = await db.select().from(users);

// Insert
const [newUser] = await db.insert(users).values({
  name: 'Alice',
  email: 'alice@example.com',
}).returning();

// Update
await db.update(users)
  .set({ name: 'Bob' })
  .where(eq(users.id, 1));

// Delete
await db.delete(users).where(eq(users.email, 'old@example.com'));
```

### End-to-End Example: SQLite with libSQL

```typescript
import { sqliteTable, text, integer } from 'drizzle-orm/sqlite-core';
import { drizzle } from 'drizzle-orm/libsql';
import { createClient } from '@libsql/client';

const client = createClient({ url: 'file:local.db' });
const db = drizzle(client);

export const posts = sqliteTable('posts', {
  id: integer('id').primaryKey({ autoIncrement: true }),
  title: text('title').notNull(),
  content: text('content'),
});
```

### End-to-End Example: Drizzle Kit CLI

```json
// drizzle.config.ts
import type { Config } from 'drizzle-kit';

export default {
  schema: './schema.ts',
  out: './drizzle',
  driver: 'pg',
  dbUrl: process.env.DATABASE_URL,
} satisfies Config;
```

```bash
# Generate migration
npx drizzle-kit generate:pg

# Push schema
npx drizzle-kit push:pg

# Studio
npx drizzle-kit studio
```

## Common Patterns

### Relations

```typescript
import { relations } from 'drizzle-orm';

export const users = pgTable('users', {
  id: serial('id').primaryKey(),
  name: text('name').notNull(),
});

export const posts = pgTable('posts', {
  id: serial('id').primaryKey(),
  userId: serial('user_id').references(() => users.id),
  title: text('title').notNull(),
});

export const usersRelations = relations(users, ({ many }) => ({
  posts: many(posts),
}));

export const postsRelations = relations(posts, ({ one }) => ({
  author: one(users, {
    fields: [posts.userId],
    references: [users.id],
  }),
}));
```

### Queries with Joins

```typescript
const result = await db
  .select({
    postTitle: posts.title,
    authorName: users.name,
  })
  .from(posts)
  .innerJoin(users, eq(posts.userId, users.id));
```

### Where Clauses

```typescript
import { and, or, like, gte, eq } from 'drizzle-orm';

// AND
await db.select().from(users).where(
  and(
    like(users.name, 'A%'),
    gte(users.age, 18)
  )
);
```

## Constraints

### MUST DO
- Use type inference with `$inferSelect` and `$inferInsert`
- Run `generate` before migrations
- Use relations for foreign keys
- Use proper indexes for queries

### MUST NOT DO
- Skip generating before schema changes
- Use raw SQL without need
- Ignore type safety
- Deploy migrations without backup

## Output Templates

When implementing Drizzle solutions, provide:
1. Schema definition with proper typing
2. Database client setup
3. Query examples with types
4. Migration commands
5. Drizzle Kit configuration

## Knowledge Reference

Drizzle ORM, Drizzle Kit, PostgreSQL, SQLite, libSQL, type-safe SQL, migrations, relations, queries