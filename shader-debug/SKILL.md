---
name: shader-debug
description: |
  Debug WebGL and WebGPU shaders for visual defects, rendering issues, and performance problems.
  Use when user mentions shader debugging, WebGL debug, fragment shader error, vertex shader bug,
  GLSL syntax, shader compilation error, WebGPU shader debug, WGSL debugging, rendering artifact,
  visual glitch, z-fighting, shadow acne, texture seam, aliasing, shader performance,
  GPU profiler, or needs to debug any 3D graphics rendering issue in the browser.
---

# Shader Debugging Skill

Debug rendering issues, shader errors, and visual artifacts in WebGL and WebGPU applications.

## Debug Strategy Overview

```
1. Identify the symptom → What does it look like?
2. Isolate the cause → Which shader/material/technique?
3. Narrow down → Add diagnostic output
4. Fix and verify → Test across browsers/devices
```

## Common Shader Issues

### Compilation Errors

```javascript
// Check for shader compilation errors
function checkShaderError(gl, shader, source) {
  if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
    const log = gl.getShaderInfoLog(shader);
    console.error('Shader compile error:', log);
    console.log('Source:\n', source);
    return false;
  }
  return true;
}

// WebGPU shader validation
const module = device.createShaderModule({ code: wgslCode });
const compilationInfo = await module.getCompilationInfo();
if (compilationInfo.messages.length > 0) {
  compilationInfo.messages.forEach(msg => {
    console.error(`${msg.type}: ${msg.message} (line ${msg.lineNum})`);
  });
}
```

### Runtime Errors

```javascript
// Check for GL errors
function checkGLErrors(gl, operation = 'operation') {
  const error = gl.getError();
  if (error !== gl.NO_ERROR) {
    const errorMap = {
      0x0500: 'INVALID_ENUM',
      0x0501: 'INVALID_VALUE',
      0x0502: 'INVALID_OPERATION',
      0x0505: 'OUT_OF_MEMORY',
      0x0506: 'INVALID_FRAMEBUFFER_OPERATION'
    };
    console.error(`GL Error after ${operation}: ${errorMap[error] || error}`);
  }
}
```

## Diagnostic Techniques

### Color-Based Debugging

```glsl
// Add diagnostic color output to pinpoint issues
vec3 debugValue(float value) {
  // Red: negative, Green: zero, Blue: positive
  if (value < 0.0) return vec3(-value, 0.0, 0.0);
  if (value == 0.0) return vec3(0.0, 1.0, 0.0);
  return vec3(0.0, 0.0, value);
}

// Interpolated position as color (see where fragment is)
void main() {
  vColor = debugValue(position.z * 10.0);
  gl_FragColor = vec4(vColor, 1.0);
}

// Normal-based coloring (see normals clearly)
void main() {
  vec3 normal = normalize(vNormal);
  gl_FragColor = vec4(normal * 0.5 + 0.5, 1.0);
}

// UV-based coloring (see texture mapping)
void main() {
  gl_FragColor = vec4(vUv, 0.0, 1.0);  // R=X, G=Y, B=0
}
```

### Step-by-Step Variable Inspection

```glsl
// Progressive reveal - change multiplier to reveal steps
float debugStep = 0.0; // Increment to see each step

vec3 finalColor = lighting;
debugStep++; if (debugStep < target) return vec3(0.0, debugStep, 0.0);

finalColor += ambient;
debugStep++; if (debugStep < target) return vec3(0.0, debugStep, 0.0);

finalColor += diffuse;
debugStep++; if (debugStep < target) return vec3(0.0, debugStep, 0.0);

finalColor += specular;
debugStep++; if (debugStep < target) return vec3(0.0, debugStep, 0.0);

gl_FragColor = vec4(finalColor, 1.0);
```

## Common Visual Artifacts

### Z-Fighting / Flickering

**Symptom**: Surfaces flickering or showing through each other

**Causes**: 
- Two surfaces at exactly the same depth
- Very close depth values
- Limited depth buffer precision at distance

**Solutions**:

```javascript
// Solution 1: Offset geometry slightly
mesh1.position.z += 0.001;
mesh2.position.z -= 0.001;

// Solution 2: Use exponential depth buffer for large scenes
// In WebGL 2.0:
gl.drawingBufferDepthSize; // Check size
// For WebGL 1.0 fallback, use logarithmic depth buffer

// Solution 3: Adjust near/far planes
camera.near = 0.1;
camera.far = 1000;
```

### Shadow Acne

**Symptom**: Small dots/stripes on shadowed surfaces

**Solutions**:

```glsl
// In shadow shader
float bias = 0.005 * tan(acos(NdotL));
bias = clamp(bias, 0.0, 0.01);
shadowCoord.z -= bias;

// Or use PCF soft shadows
float shadow = 0.0;
float texelSize = 1.0 / shadowMapSize;
for (int x = -1; x <= 1; ++x) {
  for (int y = -1; y <= 1; ++y) {
    float pcfDepth = texture(shadowMap, shadowCoord.xy + vec2(x, y) * texelSize).r;
    shadow += currentDepth - bias > pcfDepth ? 1.0 : 0.0;
  }
}
shadow /= 9.0;
```

### Texture Seams

**Symptom**: Visible lines or artifacts at UV boundaries

**Solutions**:

```glsl
// Use clamp-to-edge or repeat with padding
// In JavaScript:
texture.wrapS = gl.CLAMP_TO_EDGE;
texture.wrapT = gl.CLAMP_TO_EDGE;

// For procedural textures, mirror at edges
vec2 uv = vUv * 10.0;
float seam = abs(fract(uv.x) - 0.5);
vec3 color = texture2D(uTexture, uv).rgb;
if (seam > 0.4) color *= 0.0; // Fade at seam
```

### Mipmap Artifacts

**Symptom**: Lines or shimmer at certain distances

**Solutions**:

```javascript
// Generate proper mipmaps
gl.generateMipmap(gl.TEXTURE_2D);

// Set mipmap LOD bias to reduce blurring
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_LOD_BIAS, -0.5);

// Or disable mipmaps for UI elements
gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
```

### Normal Artifacts

**Symptom**: Strange lighting, faceted appearance

**Debug**:

```glsl
// Check if normals are normalized
vec3 normal = normalize(vNormal);

// Check for tangent space issues
vec3 bitangent = cross(normal, tangent);
mat3 TBN = mat3(tangent, bitangent, normal);

// Output raw normals to verify
gl_FragColor = vec4(vNormal * 0.5 + 0.5, 1.0);
```

## Performance Debugging

### Shader Complexity

```javascript
// Check GPU frame time in browser dev tools
// Or programmatically:

// WebGL
const ext = gl.getExtension('EXT_disjoint_timer_query');
if (ext) {
  const query = gl.createQuery();
  gl.beginQuery(ext.GPU_DISJOINT_EXT, query);
  // ... draw calls ...
  gl.endQuery(ext.GPU_DISJOINT_EXT);
  
  // Check later
  const available = gl.getQueryParameter(query, gl.QUERY_RESULT_AVAILABLE);
  if (available) {
    const time = gl.getQueryParameter(query, gl.QUERY_RESULT);
    console.log('GPU time:', time / 1000000, 'ms');
  }
}
```

### Texture Size Analysis

```javascript
function analyzeTextureBudget(gl) {
  const maxSize = gl.getParameter(gl.MAX_TEXTURE_SIZE);
  const maxUnits = gl.getParameter(gl.MAX_TEXTURE_IMAGE_UNITS);
  const maxCombined = gl.getParameter(gl.MAX_COMBINED_TEXTURE_IMAGE_UNITS);
  
  console.log({
    maxTextureSize: maxSize,
    maxTextureUnits: maxUnits,
    maxCombinedUnits: maxCombined,
    viewportSize: [gl.drawingBufferWidth, gl.drawingBufferHeight]
  });
}
```

### Fragment Overdraw

```javascript
// Enable occlusion culling in Three.js
renderer.info.autoReset = false;
console.log(renderer.info.render);

const stats = {
  triangles: renderer.info.render.triangles,
  points: renderer.info.render.points,
  lines: renderer.info.render.lines,
  calls: renderer.info.render.calls
};
```

## Browser DevTools Debugging

### Chrome WebGL Inspector

1. Open DevTools → More → More Tools → WebGL Inspector
2. Capture frame to see draw calls
3. Click draw call to see shader source
4. Modify shaders in real-time (Ctrl+Shift+E)

### WebGPU Debug

1. Enable WebGPU developer features in chrome://flags
2. Use `navigator.gpu` for direct access
3. Shader error messages include line numbers

```javascript
// Enable WebGPU debug
const adapter = await navigator.gpu.requestAdapter({
  powerPreference: 'high-performance',
  featureLevel: 'undefined'
});

const device = await adapter.requestDevice({
  requiredLimits: {}
});

// Validation layers (when available)
device.pushErrorScope('validation');
// ... draw calls ...
const error = await device.popErrorScope();
if (error) console.error(error.message);
```

## Shader Linting

```javascript
// GLSL linting functions
function validateGLSL(gl, type, source) {
  const shader = gl.createShader(type);
  gl.shaderSource(shader, source);
  gl.compileShader(shader);
  
  if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
    const log = gl.getShaderInfoLog(shader);
    const lines = source.split('\n');
    
    // Parse common errors
    const matches = log.match(/ERROR:\s*\d+:(\d+):\s*(.*)/gi);
    if (matches) {
      matches.forEach(match => {
        const [, lineNum, message] = match.match(/ERROR:\s*(\d+):(\d+):\s*(.*)/i);
        console.error(`Line ${lineNum}: ${message}`);
        console.log(`> ${lines[lineNum - 1]}`);
      });
    }
    
    gl.deleteShader(shader);
    return false;
  }
  
  gl.deleteShader(shader);
  return true;
}
```

## Quick Debug Checklist

```
□ Shader compilation successful?
□ All uniforms bound correctly?
□ Texture units assigned?
□ Depth test enabled/disabled appropriately?
□ Blend mode correct?
□ Face culling correct?
□ View/projection matrices correct?
□ Near/far planes reasonable?
□ UVs in [0,1] range?
□ Normals normalized?
□ Positions in clip space?
□ Textures power-of-2 (if needed)?
□ Mipmaps generated?
```

## Three.js Specific Debug

```javascript
// Enable error checking
THREE.WebGLRenderer.debug = {
  checkShapes: true,
  checkTextures: true
};

// Custom material to inspect uniforms
const debugMaterial = new THREE.ShaderMaterial({
  uniforms: {
    uColor: { value: new THREE.Color(1, 0, 0) },
    uValue: { value: 0 }
  },
  vertexShader: `
    varying vec3 vNormal;
    void main() {
      vNormal = normalize(normalMatrix * normal);
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    uniform vec3 uColor;
    uniform float uValue;
    varying vec3 vNormal;
    void main() {
      vec3 normal = normalize(vNormal);
      // Add your debug output here
      gl_FragColor = vec4(normal * 0.5 + 0.5, 1.0);
    }
  `
});

// Use this material to debug any mesh
debugMesh.material = debugMaterial;

// Inspector
console.log('Uniforms:', debugMaterial.uniforms);
```

## Common GLSL Syntax Errors

```glsl
// Missing semicolons
gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);

// Wrong type assignments
float x = 1;      // Should be float x = 1.0;
int y = 1.5;       // Should be float y = 1.5;

// Missing components
vec3 v = vec3(1.0);  // Missing y, z
vec3 v = vec3(1.0, 0.0);  // Missing z

// Wrong vector swizzling
vec4 v = vec4(1.0);
vec2 u = v.xz;      // OK
vec2 u = v.xyy;     // OK
vec3 u = v.xzw;     // ERROR - w doesn't exist

// Missing function declarations
float myFunc() { return 1.0; }
float result = myFunc();  // myFunc must be declared before use
```

## Resources

- [WebGL Spec](https://registry.khronos.org/webgl/specs/latest/)
- [WebGPU Spec](https://www.w3.org/TR/webgpu/)
- [Khronos Shader Validator](https://www.khronos.org/developers凝视/)
- [Shader Playground](http://shader-playground.timjones.io/)
- [GLSL Reference](https://www.khronos.org/opengl/wiki/Core_Language_(GLSL))
