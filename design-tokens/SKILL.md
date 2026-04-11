# Design Tokens

Expert guidance for implementing and managing design tokens.

## What Are Design Tokens

Design tokens are design decisions (colors, spacing, typography) stored as data - not code.

```json
{
  "color": {
    "primary": { "value": "#0070f3" },
    "secondary": { "value": "#7928ca" }
  },
  "spacing": {
    "sm": { "value": "4px" },
    "md": { "value": "8px" }
  }
}
```

## Token Categories

### Colors

```json
{
  "color": {
    "background": {
      "primary": { "value": "#ffffff" },
      "secondary": { "value": "#f7f7f7" }
    },
    "text": {
      "primary": { "value": "#111111" },
      "secondary": { "value": "#666666" }
    },
    "accent": {
      "blue": { "value": "#0066cc" },
      "red": { "value": "#cc0000" }
    }
  }
}
```

### Typography

```json
{
  "font": {
    "family": {
      "sans": { "value": "Inter, system-ui, sans-serif" },
      "mono": { "value": "JetBrains Mono, monospace" }
    },
    "size": {
      "xs": { "value": "12px" },
      "sm": { "value": "14px" },
      "md": { "value": "16px" },
      "lg": { "value": "20px" }
    },
    "weight": {
      "normal": { "value": "400" },
      "bold": { "value": "700" }
    }
  }
}
```

### Spacing

```json
{
  "spacing": {
    "0": { "value": "0" },
    "1": { "value": "4px" },
    "2": { "value": "8px" },
    "3": { "value": "12px" },
    "4": { "value": "16px" },
    "8": { "value": "32px" }
  }
}
```

### Shadows

```json
{
  "shadow": {
    "sm": { "value": "0 1px 2px rgba(0,0,0,0.1)" },
    "md": { "value": "0 4px 6px rgba(0,0,0,0.1)" },
    "lg": { "value": "0 10px 15px rgba(0,0,0,0.1)" }
  }
}
```

## Token Tools

### Style Dictionary

```javascript
// config.json
{
  "source": ["tokens/**/*.json"],
  "platforms": {
    "css": {
      "transformGroup": "css",
      "buildPath": "build/css/"
    },
    "js": {
      "transformGroup": "js",
      "buildPath": "build/js/"
    }
  }
}
```

```bash
# Generate
npx style-dictionary build
```

### Token Studio (Figma)

- Figma plugin for managing tokens
- Sync with code
- Multi-brand support

## Best Practices

1. **Name semantically** - `color.text.primary` not `color.blue500`
2. **Use aliases** - `{color.primary}` references
3. **Document usage** - Add descriptions
4. **Version control** - Store in git

## Trigger Keywords

- "design tokens"
- "style dictionary"
- "design system"
- "token"
- "token studio"
- "figma tokens"

## Resources

- [Style Dictionary](https://amzn.github.io/style-dictionary)
- [Token Studio](https://tokens.studio)