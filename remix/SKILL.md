# Remix

Expert guidance for Remix full-stack React framework.

## Quick Start

```bash
npx create-remix@latest my-app
# Choose: Remix App Server or Express
cd my-app
npm run dev
```

## Core Concepts

### File-Based Routing

```
app/
├── routes/
│   ├── _index.tsx        # /
│   ├── about.tsx         # /about
│   ├── users.$id.tsx    # /users/:id
│   └── api.users.ts     # /api/users (API route)
```

### Loaders (Server Data)

```tsx
import { LoaderFunctionArgs } from "@remix-run/node";
import { json } from "@remix-run/node";
import { useLoaderData } from "@remix-run/react";

export async function loader({ params }: LoaderFunctionArgs) {
  const user = await db.users.find(params.id);
  if (!user) throw new Response("Not Found", { status: 404 });
  return json({ user });
}

export default function UserRoute() {
  const { user } = useLoaderData<typeof loader>();
  return <div>{user.name}</div>;
}
```

### Actions (Form Handling)

```tsx
import { ActionFunctionArgs, redirect } from "@remix-run/node";
import { json } from "@remix-run/node";
import { Form, useActionData, useNavigation } from "@remix-run/react";

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const email = formData.get("email");
  
  const errors = {};
  if (!email) errors.email = "Email required";
  if (Object.keys(errors).length) return json({ errors }, { status: 400 });
  
  await db.users.create({ email });
  return redirect("/success");
}

export default function Subscribe() {
  const actionData = useActionData<typeof action>();
  const navigation = useNavigation();
  const isSubmitting = navigation.state === "submitting";
  
  return (
    <Form method="post">
      <input name="email" type="email" />
      {actionData?.errors?.email && <span>{actionData.errors.email}</span>}
      <button disabled={isSubmitting}>
        {isSubmitting ? "Submitting..." : "Subscribe"}
      </button>
    </Form>
  );
}
```

### Dynamic Segments

```tsx
// routes/users.$id.tsx
export async function loader({ params }: LoaderFunctionArgs) {
  // params.id from URL
}
```

### Hierarchical Layouts

```tsx
// routes/dashboard.tsx (parent layout)
export default function DashboardLayout() {
  return (
    <div class="dashboard">
      <nav>...</nav>
      <Outlet />  {/* Renders child routes */}
    </div>
  );
}

// routes/dashboard._index.tsx (child)
// routes/dashboard.settings.tsx (child)
```

### JSON Responses

```tsx
// API routes return JSON
export async function loader() {
  return json({ data: "result" });
}

export async function action() {
  return json({ success: true });
}
```

### Error Handling

```tsx
import { ErrorBoundary } from "@remix-run/react";

export function ErrorBoundary() {
  return <div>Something went wrong!</div>;
}
```

### Streaming with defer

```tsx
import { defer } from "@remix-run/node";

export async function loader() {
  const slow = await slowDbQuery();
  const fast = await fastDbQuery();
  
  return defer({
    slow,
    fast // loads immediately
  });
}
```

```tsx
import { Suspense, Await } from "@remix-run/react";

export default function Page() {
  const data = useLoaderData<typeof loader>();
  
  return (
    <div>
      <h1>{data.fast}</h1>
      <Suspense fallback={<Loading />}>
        <Await resolve={data.slow}>
          {(slow) => <div>{slow}</div>}
        </Await>
      </Suspense>
    </div>
  );
}
```

## SSR & Client Navigation

- **Automatic SSR** - Pages render on server
- **Client-side navigation** - Link uses client routing
- **Pending UI** - useNavigation shows loading states
- **Optimistic UI** - useFetcher for background updates

## Deployment

```bash
# Node.js
npm run build
node build/server.js

# Serverless (Vercel, Netlify, Cloudflare)
npm run build
```

## Dependencies

```json
{
  "@remix-run/node": "^2.x",
  "@remix-run/react": "^2.x",
  "@remix-run/serve": "^2.x"
}
```

## Trigger Keywords

- "remix"
- "remix run"
- "full-stack react"
- "loader"
- "action"
- "ssr react"
- "route"
- "remix routing"

## Resources

- [Remix Docs](https://remix.run/docs)
- [Remix Tutorial](https://remix.run/tutorial)