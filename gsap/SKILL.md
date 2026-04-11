---
name: gsap
description: |
  Master GSAP (GreenSock Animation Platform) for professional web animations.
  Use when user mentions GSAP, GreenSock, ScrollTrigger, timeline animations,
  scroll-based animations, web animation, tweening, MotionPath, SplitText,
  locomotive scroll, smooth scroll animations, or wants to animate anything
  beyond CSS transitions. Also triggers for animation libraries, timeline
  sequencing, or complex scroll-driven effects.
---

# GSAP - Professional Web Animation

GSAP is the industry-standard animation library for the web. It provides:
- **Tweens**: Animate any property over time
- **Timelines**: Sequence animations with precision
- **ScrollTrigger**: Scroll-driven animations
- **MotionPath**: Animate along paths
- **Plugins**: Specialized animation tools

## Quick Start

```bash
# Core GSAP (included in all below)
npm install gsap

# With all plugins
npm install gsap ScrollTrigger MotionPathPlugin SplitText

# CDN for quick testing
# <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
```

## Core Concepts

### The gsap.to() Pattern

```javascript
import { gsap } from 'gsap';

// Animate TO a value
gsap.to('.element', {
  x: 100,           // CSS transform
  y: 50,
  rotation: 45,
  scale: 1.2,
  opacity: 0.5,
  duration: 1,
  ease: 'power2.out',
  delay: 0.5
});
```

### Animation Properties

| Property | Type | Description |
|----------|------|-------------|
| `duration` | Number | Animation length in seconds (default: 0.5) |
| `delay` | Number | Delay before starting |
| `ease` | String/Function | Easing function |
| `repeat` | Number | Times to repeat (-1 = infinite) |
| `yoyo` | Boolean | Back and forth animation |
| `onComplete` | Function | Callback when done |
| `stagger` | Number/Object | Stagger start times |

### Key Easing Strings

```
power1.out, power2.out, power3.out, power4.out
back.out(1.7), elastic.out(1, 0.3)
bounce.out, slow(0.5, 0.5, false)
```

## gsap.from() and gsap.fromTo()

```javascript
// FROM: Animate FROM current state to default
gsap.from('.hero-title', {
  opacity: 0,
  y: 50,
  duration: 1,
  ease: 'power3.out'
});

// FROMTO: Full control (FROM -> TO)
gsap.fromTo('.card', 
  { scale: 0, rotation: -10 },  // Start
  { scale: 1, rotation: 0 }      // End
);
```

## Timelines

```javascript
import { gsap } from 'gsap';

// Create timeline
const tl = gsap.timeline({ repeat: -1, yoyo: true });

// Chain animations
tl.to('.ball', { x: 300, duration: 1, ease: 'power1.inOut' })
  .to('.ball', { y: 200, duration: 0.5, ease: 'bounce.out' })
  .to('.ball', { scale: 1.5, duration: 0.3 })
  .to('.ball', { scale: 1, duration: 0.2 });

// Timeline position control
tl.to('.element', { x: 100 }, '<0.5');  // Overlap by 0.5s
tl.to('.element', { x: 200 }, '+=0.5');  // 0.5s after
tl.to('.element', { x: 300 }, '-=0.5');  // 0.5s before overlap
```

## ScrollTrigger - Scroll-Driven Animations

```javascript
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

// Basic scroll trigger
gsap.to('.parallax-bg', {
  y: 200,
  ease: 'none',
  scrollTrigger: {
    trigger: '.parallax-section',
    start: 'top top',
    end: 'bottom top',
    scrub: true  // Smooth scrubbing
  }
});

// Toggle class on scroll
gsap.to('.nav', {
  scrollTrigger: {
    trigger: '.hero',
    start: 'top top',
    end: '+=100',
    scrub: true
  },
  backgroundColor: '#333'
});
```

### ScrollTrigger Configurations

```javascript
// Pinning
ScrollTrigger.create({
  trigger: '.pinned-section',
  start: 'top top',
  end: '+=1000',
  pin: true,
  pinSpacing: true,
  markers: true  // Remove in production
});

// Horizontal scroll
gsap.to('.horizontal-track', {
  x: () => -(document.querySelector('.horizontal-track').scrollWidth - window.innerWidth),
  ease: 'none',
  scrollTrigger: {
    trigger: '.horizontal-container',
    start: 'top top',
    end: () => '+=' + (document.querySelector('.horizontal-track').scrollWidth - window.innerWidth),
    scrub: 1,
    pin: true,
    anticipatePin: 1
  }
});

// Toggle elements
ScrollTrigger.create({
  trigger: '.fade-section',
  start: 'top center',
  onEnter: () => gsap.to('.element', { opacity: 1 }),
  onLeave: () => gsap.to('.element', { opacity: 0 }),
  onEnterBack: () => gsap.to('.element', { opacity: 1 }),
  onLeaveBack: () => gsap.to('.element', { opacity: 0 })
});
```

## Staggered Animations

```javascript
// Basic stagger
gsap.to('.card', {
  y: -30,
  opacity: 1,
  stagger: 0.1,  // 100ms between each
  duration: 0.5
});

// Stagger with grid
gsap.to('.grid-item', {
  scale: 1,
  stagger: {
    amount: 0.5,    // Total time for all stagger
    from: 'random',  // 'start', 'center', 'end', 'random', 'edges'
    grid: [3, 3],   // For 2D stagger
    ease: 'power2.in'
  }
});

// Using timeline with stagger
const tl = gsap.timeline();
tl.to('.item', { opacity: 1, stagger: 0.1 })
  .to('.item', { y: 0, stagger: 0.05 }, '+=0.2');
```

## MotionPath (Bezier Paths)

```javascript
import { gsap } from 'gsap';
import { MotionPathPlugin } from 'gsap/MotionPathPlugin';

gsap.registerPlugin(MotionPathPlugin);

// Animate along path
gsap.to('.plane', {
  motionPath: {
    path: '#flight-path',       // SVG path element
    align: '#flight-path',
    alignOrigin: [0.5, 0.5],
    autoRotate: true
  },
  duration: 5,
  ease: 'power1.inOut'
});

// Custom bezier path
gsap.to('.ball', {
  motionPath: {
    path: [
      { x: 0, y: 0 },
      { x: 100, y: -50 },
      { x: 200, y: 0 },
      { x: 300, y: 100 }
    ],
    curviness: 1.5
  },
  duration: 2
});
```

## SplitText (Character/Word Animation)

```javascript
import { gsap } from 'gsap';
import { SplitText } from 'gsap/SplitText';

gsap.registerPlugin(SplitText);

// Split and animate
const split = new SplitText('.hero-text', { type: 'chars, words, lines' });

gsap.from(split.chars, {
  opacity: 0,
  y: 50,
  rotateX: -90,
  stagger: 0.02,
  transformOrigin: 'top center',
  duration: 0.6,
  ease: 'back.out(1.7)'
});

// Cleanup
function cleanup() {
  split.revert();
}
```

## Flip Animation (State Transitions)

```javascript
import { gsap } from 'gsap';
import { Flip } from 'gsap/Flip';

gsap.registerPlugin(Flip);

// Get initial state
const state = Flip.getState('.list-item');

// Make DOM changes
document.querySelector('.list').innerHTML = newHTML;

// Animate the difference
Flip.from(state, {
  duration: 1,
  ease: 'power3.out',
  scale: true,
  absolute: true,
  onComplete: () => {/* cleanup */}
});
```

## Draggable Elements

```javascript
import { gsap } from 'gsap';
import { Draggable } from 'gsap/Draggable';

gsap.registerPlugin(Draggable);

Draggable.create('.draggable', {
  type: 'x,y',
  bounds: '.container',
  inertia: true,
  onDrag: function() {
    // Update during drag
  },
  onDragEnd: function() {
    // Final position
  }
});

// Constrained rotation
Draggable.create('.dial', {
  type: 'rotation',
  bounds: { minRotation: 0, maxRotation: 270 }
});
```

## SVG Animations

```javascript
// Draw SVG paths
gsap.to('.draw-path', {
  strokeDashoffset: 0,
  duration: 2,
  ease: 'power2.inOut'
});

// SVG morphing
gsap.to('.star', {
  morphSVG: '.circle',
  duration: 1
});
```

## React Integration

```jsx
import { useEffect, useRef } from 'react';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

function AnimatedSection() {
  const sectionRef = useRef(null);
  const elementRef = useRef(null);
  
  useEffect(() => {
    gsap.registerPlugin(ScrollTrigger);
    
    const ctx = gsap.context(() => {
      gsap.from(elementRef.current, {
        y: 100,
        opacity: 0,
        duration: 1,
        scrollTrigger: {
          trigger: sectionRef.current,
          start: 'top 80%'
        }
      });
    }, sectionRef);
    
    return () => ctx.revert();
  }, []);
  
  return (
    <section ref={sectionRef}>
      <div ref={elementRef}>Animated Content</div>
    </section>
  );
}
```

## Performance Tips

1. **Use transforms** (`x`, `y`, `scale`, `rotation`) over layout properties
2. **Batch DOM reads** - read all, then write all
3. **Use `will-change` sparingly** - only for animated elements
4. **Kill unused animations** - prevent memory leaks
5. **Use timelines** - more efficient than multiple tweens

```javascript
// Batch example
ScrollTrigger.batch('.animate-on-scroll', {
  onEnter: (elements) => {
    gsap.from(elements, {
      opacity: 0,
      y: 50,
      stagger: 0.1,
      duration: 0.8
    });
  }
});

// Cleanup
function cleanup() {
  ScrollTrigger.getAll().forEach(t => t.kill());
  gsap.killTweensOf('.element');
}
```

## Common Patterns

### Page Load Animation
```javascript
const introTl = gsap.timeline();

introTl
  .from('.loader', { opacity: 1, duration: 0.3 })
  .from('header', { y: -100, opacity: 0, duration: 0.6 })
  .from('.hero-content', { y: 50, opacity: 0, duration: 0.8 }, '-=0.3')
  .from('.hero-cta', { scale: 0.8, opacity: 0, duration: 0.5 }, '-=0.4');
```

### Infinite Loops
```javascript
// Marquee/scroll
gsap.to('.marquee-content', {
  x: '-=100%',
  duration: 10,
  ease: 'none',
  repeat: -1
});

// Pulse
gsap.to('.pulse', {
  scale: 1.1,
  opacity: 0.8,
  duration: 0.5,
  yoyo: true,
  repeat: -1,
  ease: 'sine.inOut'
});
```

### Text Reveal
```javascript
gsap.from('.char', {
  opacity: 0,
  y: 40,
  rotateX: -90,
  stagger: 0.03,
  duration: 0.8,
  transformOrigin: 'top center',
  ease: 'power3.out'
});
```

## Resources

- [GSAP Docs](https://gsap.com/docs/)
- [ScrollTrigger Docs](https://gsap.com/docs/ScrollTrigger/)
- [GSAP Learning](https://gsap.com/learn/)
- [Community Cheatsheet](https://ihatetomatoes.net/animation-cheat-sheet/)
