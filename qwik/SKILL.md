# Qwik

Expert guidance for Qwik applications - resumable framework with O(1) loading.

## Core Concepts

### Resumability over Hydration

Qwik doesn't hydrate - it resumes. JavaScript only loads when needed:

```tsx
import { component$ } from '@builder.io/qwik';

export default component$(() => {
  return <div>Hello Qwik!</div>;
});
```

### Lazy Loading by Default

```tsx
import { component$, useSignal, useVisibleTask$ } from '@builder.io/qwik';

// This code only loads when button is clicked
export const Counter = component$(() => {
  const count = useSignal(0);
  
  return (
    <button onClick$={() => count.value++}>
      Clicked {count.value} times
    </button>
  );
});
```

### useSignal (Reactivity)

```tsx
import { component$, useSignal } from '@builder.io/qwik';

export const Counter = component$(() => {
  const count = useSignal(0);
  
  return (
    <button onClick$={() => count.value++}>
      {count.value}
    </button>
  );
});
```

### useStore (Objects)

```tsx
import { component$, useStore } from '@builder.io/qwik';

export const Todo = component$(() => {
  const state = useStore({ items: [], input: '' });
  
  return (
    <input 
      onInput$={(e) => state.input = e.target.value}
      value={state.input}
    />
  );
});
```

### useTask$ (Side Effects)

```tsx
import { component$, useTask$ } from '@builder.io/qwik';

export const Data = component$(() => {
  useTask$(({ track }) => {
    track(() => someValue);
    // Runs when someValue changes
  });
  
  return <div>Content</div>;
});
```

## Qwik City (Routing)

```bash
npm create qwik@latest
```

### Routes

```
src/routes/
├── index.tsx           # /
├── about/
│   └── index.tsx       # /about
└── [id]/
    └── index.tsx       # /:id
```

### Loaders (Server Data)

```tsx
import { routeLoader$ } from '@builder.io/qwik-city';

export const useUser = routeLoader$(async (requestEvent) => {
  return await db.getUser(requestEvent.params.id);
});
```

### Actions (Form Handling)

```tsx
import { routeAction$, z } from '@builder.io/qwik-city';

export const useSubmit = routeAction$(async (data) => {
  await db.create(data);
}, zod$({ name: z.string() }));
```

## Trigger Keywords

- "qwik"
- "qwik city"
- "resumable"
- "lazy loading"
- "o(1) hydration"
- "quantum"

## Resources

- [Qwik Docs](https://qwik.dev)
- [Qwik City](https://qwik.dev/docs/qwik-city)