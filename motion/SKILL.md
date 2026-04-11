# Motion (formerly Framer Motion)

Expert guidance for React animations using Motion library.

## Installation

```bash
npm install motion
# or
pnpm add motion
```

**Migration from Framer Motion:**
```bash
npm uninstall framer-motion
npm install motion
```

Update imports:
```diff
- import { motion } from "framer-motion"
+ import { motion } from "motion/react"
```

## Core Concepts

### Motion Component
Prefix any HTML element with `motion.` to make it animatable:

```tsx
import { motion } from "motion/react"

<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.4, ease: "easeOut" }}
>
  Content
</motion.div>
```

### Key Properties

| Property | Purpose |
|----------|---------|
| `initial` | Starting state |
| `animate` | Target state |
| `exit` | Exit state (requires AnimatePresence) |
| `transition` | Animation timing config |
| `whileHover` | Hover state |
| `whileTap` | Tap/click state |
| `whileInView` | Scroll into view state |
| `variants` | Named animation states |

### Transition Options

```tsx
transition={{
  duration: 0.4,
  ease: "easeOut",  // "linear" | "easeIn" | "easeOut" | "easeInOut" | "circIn" | ...
  delay: 0.1,
  type: "spring",  // or "tween"
  stiffness: 300,  // spring only
  damping: 30,     // spring only
}}
```

## Common Patterns

### 1. Basic Fade-In
```tsx
<motion.div
  initial={{ opacity: 0, y: 20, scale: 0.95 }}
  animate={{ opacity: 1, y: 0, scale: 1 }}
  transition={{ duration: 0.4, ease: "easeOut" }}
>
  Content
</motion.div>
```

### 2. Hover/Tap Interaction
```tsx
<motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
>
  Click me
</motion.button>
```

### 3. Variants (Staggered List)
```tsx
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.1 }
  }
}

const itemVariants = {
  hidden: { opacity: 0, y: 10 },
  visible: { opacity: 1, y: 0 }
}

<motion.ul variants={containerVariants} initial="hidden" animate="visible">
  <motion.li variants={itemVariants}>Item 1</motion.li>
  <motion.li variants={itemVariants}>Item 2</motion.li>
  <motion.li variants={itemVariants}>Item 3</motion.li>
</motion.ul>
```

### 4. Scroll-Triggered (whileInView)
```tsx
<motion.div
  initial={{ opacity: 0 }}
  whileInView={{ opacity: 1 }}
  viewport={{ once: true, margin: "-100px" }}
>
  Revealed on scroll
</motion.div>
```

### 5. Exit Animation (AnimatePresence)
```tsx
import { AnimatePresence } from "motion/react"

<AnimatePresence>
  {show && (
    <motion.div
      initial={{ opacity: 0, scale: 0.9 }}
      animate={{ opacity: 1, scale: 1 }}
      exit={{ opacity: 0, scale: 0.9 }}
    >
      Modal content
    </motion.div>
  )}
</AnimatePresence>
```

### 6. Layout Animations (layoutId)
```tsx
<motion.button layoutId="shared-element">
  Click me
</motion.button>

<motion.div layoutId="shared-element">
  Shared element
</motion.div>
```

### 7. Drag
```tsx
<motion.div
  drag
  dragConstraints={{ left: 0, right: 100, top: 0, bottom: 100 }}
  dragElastic={0.2}
>
  Draggable
</motion.div>
```

### 8. Scroll Progress
```tsx
const { scrollYProgress } = useScroll()
const scaleX = useTransform(scrollYProgress, [0, 1], [0.3, 1])

<motion.div style={{ scaleX }} />
```

## Hooks

| Hook | Purpose |
|------|---------|
| `useMotionValue(value)` | Create animated value |
| `useTransform()` | Transform motion values |
| `useSpring()` | Add spring physics |
| `useScroll()` | Track scroll position |
| `useAnimationControls()` | Programmatic control |
| `useAnimate()` | Sequence animations |
| `useInView()` | Detect visibility |
| `useReducedMotion()` | Respect OS setting |

### useReducedMotion (Accessibility)
```tsx
import { useReducedMotion } from "motion/react"

function MyComponent() {
  const shouldReduceMotion = useReducedMotion()
  
  return (
    <motion.div
      animate={shouldReduceMotion ? {} : { opacity: [0, 1] }}
    />
  )
}
```

## Next.js Integration

Add `"use client"` to files using Motion:

```tsx
"use client"

import { motion } from "motion/react"

export function MyComponent() {
  return (
    <motion.div animate={{ opacity: 1 }}>
      Animated content
    </motion.div>
  )
}
```

## Bundle Optimization

### Lazy Loading (important for large apps)
```tsx
import { LazyMotion, domAnimation } from "motion/react"

<LazyMotion features={domAnimation}>
  <motion.div animate={{ rotate: 360 }} />
</LazyMotion>
```

## Trigger Keywords

- "motion animation"
- "framer motion"
- "animate component"
- "fade in animation"
- "scroll animation"
- "layout animation"
- "exit animation"
- "while hover"
- "while tap"
- "staggered animation"
- "useMotionValue"
- "useTransform"

## Resources

- [Motion Docs](https://motion.dev/docs/react)
- [Motion Tutorials](https://motion.dev/tutorials/react)
- [API Overview](https://motion.dev/docs/api/overview)
- [Upgrade Guide](https://motion.dev/docs/react-upgrade-guide)