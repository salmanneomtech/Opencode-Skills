# SolidJS

Expert guidance for SolidJS applications with fine-grained reactivity.

## Installation

```bash
npm create solid
# Choose: typescript, javascript, vanilla
cd my-app
npm install
```

## Core Concepts

### Signal-Based Reactivity

SolidJS uses signals instead of useState/useEffect:

```tsx
import { createSignal, createEffect, createMemo } from "solid-js";

function Counter() {
  const [count, setCount] = createSignal(0);
  
  // Effect runs when count changes
  createEffect(() => {
    console.log("Count is:", count());
  });
  
  // Derived value - only recalculates when dependencies change
  const doubled = createMemo(() => count() * 2);
  
  return (
    <button onClick={() => setCount(c => c + 1)}>
      {count()} × 2 = {doubled()}
    </button>
  );
}
```

### Key Differences from React

| React | SolidJS |
|-------|--------|
| Component re-renders on state change | Components execute once; only signals update |
| useState | createSignal |
| useEffect | createEffect |
| useMemo | createMemo |
| useCallback | - (functions are already stable) |
| Virtual DOM | Fine-grained reactivity (no VDOM) |
| useReducer | createReducer |

### Control Flow

```tsx
// Show/Hide
<Show when={isLoggedIn()} fallback={<Login />}>
  <Dashboard />
</Show>

// For loop with index
<For each={items()}>
  {(item, index) => <li>{index()}: {item.name}</li>}
</For>

// Conditional
<Switch>
  <Match when={status() === "loading"}>Loading...</Match>
  <Match when={status() === "error"}>Error: {error()}</Match>
  <Match when={status() === "success"}>Data: {data()}</Match>
</Switch>

// List with key
<For each={items()}>{item => <div>{item.id}</div>}</For>

// Index (when you don't need keys)
<Index each={items()}>
  {(item, i) => <div>{i()}: {item()}</div>}
</Index>
```

### Stores (Complex State)

```tsx
import { createStore } from "solid-js/store";

const [state, setState] = createStore({
  user: { name: "Alice", age: 30 },
  items: []
});

// Nested updates
setState("user", "name", "Bob");
setState("items", (items) => [...items, newItem]);
```

### Resources (Async Data)

```tsx
import { createResource, Suspense } from "solid-js";

async function fetchUser(id) {
  const res = await fetch(`/api/users/${id}`);
  return res.json();
}

function UserProfile({ userId }) {
  const [user] = createResource(userId, fetchUser);
  
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <div>{user()?.name}</div>
    </Suspense>
  );
}
```

### Stores API

SolidJS has complete store utilities:

```tsx
import { createStore, reconcile, produce } from "solid-js/store";

// reconcile - merge changes without replacing entire object
setState(reconcile(newData));

// produce - immer-like mutations
setState(produce((state) => {
  state.items.push(newItem);
}));
```

## Framework Features

### SSR (SolidStart)

```bash
npm create solid@latest my-app
# Choose "SolidStart" for SSR framework
```

### Router

```bash
npm install @solidjs/router
```

```tsx
import { Router, Route } from "@solidjs/router";

<Router>
  <Route path="/" component={Home} />
  <Route path="/users/:id" component={UserProfile} />
</Router>
```

### Form Actions

```tsx
import { action } from "@solidjs/router";

const submitForm = action(async (formData) => {
  "use server";
  await db.users.create(formData);
});

// In component
<form action={submitForm}>
  <input name="email" />
  <button>Submit</button>
</form>
```

## Trigger Keywords

- "solidjs"
- "solid js"
- "fine-grained reactivity"
- "signals"
- "solidstart"
- "performance"
- "no virtual dom"
- "reactive primitive"

## Resources

- [SolidJS Docs](https://solidjs.com/docs)
- [SolidStart](https://start.solidjs.com)
- [SolidJS Tutorial](https://solidjs.com/tutorial)