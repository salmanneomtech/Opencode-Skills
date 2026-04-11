---
name: web-components
description: Use when building Web Components, custom elements, shadow DOM, or working with Lit, Stencil, or other web component libraries.
license: MIT
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: frontend
  triggers: Web Components, Custom Elements, Shadow DOM, Lit, Stencil, HTMLElement, webcomponent, shadowRoot, customElements.define, template
  role: specialist
  scope: implementation
  output-format: code
  related-skills: react, vue-expert, javascript-pro
---

# Web Components Pro

Expert in native Web Components and web component libraries (Lit, Stencil, etc.).

## When to Use This Skill

- Building reusable custom elements
- Using shadow DOM for encapsulation
- Working with Lit (formerly LitElement)
- Using Stencil for compiler-optimized components
- Creating form-associated custom elements
- Building design systems with web components

## Core Workflow

1. **Define element** — Create class extending `HTMLElement` or use `@customElement` decorator
2. **Add shadow DOM** — Use `this.attachShadow({mode: 'open'})` for encapsulation
3. **Implement reactive properties** — Use `@property()` with change callbacks
4. **Style with CSS** — Use `css` tag for scoped styles
5. **Publish for use** — Define with `customElements.define()`

### End-to-End Example: Custom Element with Lit

```typescript
import { LitElement, html, css } from 'lit';
import { customElement, property } from 'lit/decorators.js';

@customElement('my-greeting')
export class MyGreeting extends LitElement {
  static styles = css`
    :host { display: block; padding: 16px; }
    .greeting { color: var(--greeting-color, #333); }
  `;

  @property({ type: String }) name = 'World';
  @property({ type: String }) color = '#333';

  render() {
    return html`
      <p class="greeting" style="color: ${this.color}">
        Hello, ${this.name}!
      </p>
    `;
  }
}
```

### Native Web Components (No Library)

```typescript
class MyElement extends HTMLElement {
  static get observedAttributes() { return ['name']; }

  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
  }

  connectedCallback() {
    this.render();
  }

  attributeChangedCallback(name, oldVal, newVal) {
    if (name === 'name') this.render();
  }

  render() {
    this.shadowRoot.innerHTML = `
      <style>:host { display: block; }</style>
      <p>Hello, ${this.getAttribute('name') || 'World'}!</p>
    `;
  }
}

customElements.define('my-element', MyElement);
```

## Common Patterns

### Form-Associated Custom Elements

```typescript
class MyInput extends HTMLElement implements DOMElement {
  static formAssociated = true;
  private _internals: ElementInternals;

  constructor() {
    super();
    this._internals = this.attachInternals();
  }

  _handleInput(value: string) {
    this._internals.setFormValue(value);
  }
}
```

### Shadow DOM Styling with Slots

```typescript
// In host component
render() {
  return html`
    <slot name="header"></slot>
    <div class="content"><slot></slot></div>
    <slot name="footer"></slot>
  `;
}

// Usage
<my-card>
  <span slot="header">Title</span>
  Content here
</my-card>
```

## Constraints

### MUST DO
- Use shadow DOM for style encapsulation
- Use `customElements.define()` to register elements
- Implement `observedAttributes()` for attribute reactivity
- Call `super.connectedCallback()` in lifecycle methods
- Use `requestUpdate()` for Lit reactive updates

### MUST NOT DO
- Use custom element names without dash (e.g., `myelement` invalid, `my-element` valid)
- Extend native elements incorrectly (use `is` attribute)
- Forget to call super lifecycle methods
- Pollute global scope with styles
- Break native element semantics without form association

## Output Templates

When implementing web components, provide:
1. Element class definition with proper TypeScript types
2. Shadow DOM template with slots
3. CSS with encapsulation
4. Usage examples
5. Form integration if applicable

## Knowledge Reference

Web Components API, Custom Elements v1, Shadow DOM v1, HTML Templates, Lit, Stencil, ElementInternals, Form-associated elements, CSS Scoping, Slots