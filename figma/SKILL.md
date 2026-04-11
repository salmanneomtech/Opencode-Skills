# Figma

Expert guidance for Figma design workflow and API integration.

## Key Concepts

- **Frames** - Artboards for designs
- **Components** - Reusable design elements
- **Variants** - Different states of a component
- **Auto Layout** - CSS-like flexbox layouts
- **Properties** - Design tokens in Figma

## Figma API

### Getting Started

```bash
# Install Figma CLI
npm install -g figma-cli
```

### Authentication

1. Generate personal access token in Figma:
   - Settings → Account → Personal access tokens
2. Use token in requests

### REST API Examples

```bash
# Get file
curl -H "X-Figma-Token: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/files/FILE_KEY"

# Get nodes
curl -H "X-Figma-Token: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/files/FILE_KEY/nodes?ids=NODE_ID"

# Get images
curl -H "X-Figma-Token: $FIGMA_TOKEN" \
  "https://api.figma.com/v1/images/FILE_KEY?ids=NODE_ID&format=svg"
```

### Node Properties

```javascript
// Get frame dimensions
const frame = nodes[0];
const width = frame.absoluteBoundingBox.width;
const height = frame.absoluteBoundingBox.height;

// Get fill colors
const fills = frame.fills;
const color = fills[0].color; // { r, g, b }
```

## Design Workflow

1. **Create design** - Frames, components, variants
2. **Use Auto Layout** - Responsive containers
3. **Define styles** - Text, effects, fills
4. **Create components** - Reusable elements
5. **Document** - Add descriptions

## Figma to Code

### Converting Colors

```javascript
function figmaColorToCSS(color) {
  return `rgb(${color.r * 255}, ${color.g * 255}, ${color.b * 255})`;
}
```

### Exporting Assets

```javascript
// Via Figma API
const response = await fetch(
  `https://api.figma.com/v1/images/${fileKey}?ids=${nodeId}&format=svg`,
  { headers: { "X-Figma-Token": token } }
);
```

## Plugin Development

```javascript
// manifest.json
{
  "name": "My Plugin",
  "id": "123456",
  "api": "1.0.0",
  "main": "code.js",
  "editorType": ["figma"]
}

// code.js
figma.showUI(__html__);

figma.ui.onmessage = msg => {
  if (msg.type === 'create-rect') {
    const rect = figma.createRectangle();
    rect.x = figma.viewport.center.x;
    rect.fills = [{ type: 'SOLID', color: { r: 1, g: 0.5, b: 0 } }];
    figma.currentPage.appendChild(rect);
    figma.viewport.scrollAndZoomIntoView([rect]);
  }
  figma.closePlugin();
};
```

## Trigger Keywords

- "figma"
- "design tool"
- "ui design"
- "figma api"
- "figma plugin"
- "design system"
- "component"

## Resources

- [Figma API Docs](https://www.figma.com/developers/api)
- [Figma Plugins](https://www.figma.com/plugins)