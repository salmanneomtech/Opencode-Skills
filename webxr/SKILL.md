---
name: webxr
description: |
  Build immersive WebXR experiences for VR, AR, and mixed reality on the web. 
  Use when user mentions WebXR, WebVR, WebAR, virtual reality, augmented reality,
  XR experiences, immersive 3D, VR headset, Oculus, Quest, spatial computing,
  A-Frame, model-viewer AR, AR.js, WebXR Device API, immersive-vr, xr-session.
  Also triggers for building metaverse experiences, 3D web apps for headsets,
  or any VR/AR web development task.
---

# WebXR Skill

Build immersive virtual reality (VR), augmented reality (AR), and mixed reality experiences for the web using the WebXR Device API.

## WebXR Overview

WebXR is the modern standard for immersive web experiences, replacing the deprecated WebVR API. It supports:
- **VR**: Immersive headsets (Meta Quest, HTC Vive, Valve Index)
- **AR**: Mobile devices with camera passthrough
- **MR**: Devices supporting both (Meta Quest with passthrough)

## Core API Pattern

```javascript
// Check for WebXR support
if ('xr' in navigator) {
  const supported = await navigator.xr.isSessionSupported('immersive-vr');
}

// Request a session
const session = await navigator.xr.requestSession('immersive-vr', {
  requiredFeatures: ['local-floor'],
  optionalFeatures: ['hand-tracking', 'bounded-floor', 'spatial-audio']
});

// Attach to WebGL canvas
session.updateRenderState({
  baseLayer: new XRWebGLLayer(session, gl)
});
```

## Session Types

| Type | Use Case | Devices |
|------|----------|---------|
| `inline` | AR preview, 360° content | Mobile, Desktop |
| `immersive-vr` | Full VR experience | Headsets |
| `immersive-ar` | AR with passthrough | Mobile AR, Quest |

## Reference Space Types

```javascript
// Choose the right reference space for your use case
const spaces = {
  'viewer': 'Head-locked content, 360° photos',
  'local': 'Seated experience, origin at viewer',
  'local-floor': 'Standing experience, floor at Y=0',
  'bounded-floor': 'Room-scale with known boundaries',
  'unbounded': 'World-scale AR (GPS-based)'
};

// Request with fallbacks
let referenceSpace;
try {
  referenceSpace = await session.requestReferenceSpace('local-floor');
} catch {
  referenceSpace = await session.requestReferenceSpace('local');
}
```

## Three.js + WebXR Integration

```javascript
import * as THREE from 'three';
import { XRControllerModelFactory } from 'three/addons/webxr/XRControllerModelFactory.js';
import { VRButton } from 'three/addons/webxr/VRButton.js';

class WebXRScene {
  constructor() {
    this.renderer.xr.enabled = true;
    this.renderer.outputColorSpace = THREE.SRGBColorSpace;
    
    // Create VR button
    document.body.appendChild(VRButton.createButton(this.renderer));
  }
  
  setupControllers() {
    const controllerModelFactory = new XRControllerModelFactory();
    
    // Controller 0
    this.controller1 = this.renderer.xr.getController(0);
    this.controller1.addEventListener('selectstart', onSelectStart);
    this.controller1.addEventListener('selectend', onSelectEnd);
    this.scene.add(this.controller1);
    
    // Grip (with model)
    this.controllerGrip1 = this.renderer.xr.getControllerGrip(0);
    this.controllerGrip1.add(controllerModelFactory.createControllerModel(this.controllerGrip1));
    this.scene.add(this.controllerGrip1);
    
    // Controller 1
    this.controller2 = this.renderer.xr.getController(1);
    this.controller2.addEventListener('selectstart', onSelectStart);
    this.controller2.addEventListener('selectend', onSelectEnd);
    this.scene.add(this.controller2);
    
    this.controllerGrip2 = this.renderer.xr.getControllerGrip(1);
    this.controllerGrip2.add(controllerModelFactory.createControllerModel(this.controllerGrip2));
    this.scene.add(this.controllerGrip2);
  }
  
  setupRaycaster() {
    const geometry = new THREE.BufferGeometry().setFromPoints([
      new THREE.Vector3(0, 0, 0),
      new THREE.Vector3(0, 0, -1)
    ]);
    const line = new THREE.Line(geometry);
    line.name = 'line';
    line.scale.z = 5;
    
    this.controller1.add(line.clone());
    this.controller2.add(line.clone());
  }
}
```

## R3F (React Three Fiber) + WebXR

```jsx
import { Canvas } from '@react-three/fiber';
import { XR, createXRStore } from '@react-three/xr';

const store = createXRStore();

function VRScene() {
  return (
    <Canvas>
      <XR store={store}>
        <ambientLight />
        <box />
        {/* VR controllers auto-enabled */}
      </XR>
      {/* Button to enter VR */}
      <button onClick={() => store.enterVR()}>Enter VR</button>
    </Canvas>
  );
}

// Or with VRButton component
import { VRButton, Controllers, Hands } from '@react-three/xr';

function App() {
  return (
    <>
      <VRButton />
      <Canvas>
        <Controllers />
        <Hands />
        <Scene />
      </Canvas>
    </>
  );
}
```

## Hand Tracking (WebXR 1.0+)

```javascript
async function setupHandTracking(session) {
  const handTracking = await session.requestReferenceSpace('local');
  
  session.addEventListener('end', () => {
    console.log('Hand tracking session ended');
  });
}

function onSessionStarted(session) {
  session.addEventListener('selectstart', (event) => {
    const inputSource = event.inputSource;
    
    if (inputSource.hand) {
      // Hand tracking input
      const indexFinger = inputSource.hand.get('index-finger');
      const tip = indexFinger.get('tip');
      console.log('Index finger tip position:', tip.matrixWorld);
    }
  });
}

// R3F Hands component
import { Hands } from '@react-three/xr';

function Scene() {
  return (
    <>
      <Hands 
        modelLoader={undefined}  // Uses default hand model
        onHandPinched={(event) => console.log('Pinched:', event.index)}
        onHandStrummed={(event) => console.log('Strummed')}
      />
    </>
  );
}
```

## Teleportation & Locomotion

```javascript
// Basic teleportation
import { TeleportControls } from 'three/addons/webxr/TeleportControls.js';

function setupTeleportation(camera, renderer) {
  const teleportControls = new TeleportControls(camera, renderer.domElement);
  teleportControls.addEventListener('teleport', (event) => {
    // Move player to new position
    player.position.copy(event.target);
  });
}

// R3F teleport
import { Teleport } from '@react-three/xr';

function VRUI() {
  return (
    <>
      <Teleport to={hand}>
        <Button onClick={() => teleportPlayer()} />
      </Teleport>
    </>
  );
}
```

## DOM Overlay (AR Mode)

```javascript
// AR with DOM overlay - interactive elements on top of camera feed
const session = await navigator.xr.requestSession('immersive-ar', {
  requiredFeatures: ['dom-overlay'],
  domOverlay: { root: document.getElementById('overlay') }
});

// CSS for overlay
#overlay {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 999;
}
```

## Performance Best Practices

1. **Use instanced meshes** for repeated geometry
2. **Level of Detail (LOD)** for complex models
3. **Frustum culling** - enable on all objects
4. **Static lighting** - baked when possible
5. **Limit draw calls** - merge geometries
6. **Use compressed textures** (KTX2, Basis)
7. **Target 72-120 FPS** depending on device

## Browser Compatibility

| Browser | Desktop | Mobile | Notes |
|---------|---------|--------|-------|
| Chrome | ✅ | ✅ | Full support |
| Edge | ✅ | ✅ | Chromium-based |
| Firefox | ⚠️ | ❌ | No WebXR (via WebXR Viewer) |
| Safari | ⚠️ | ⚠️ | iOS 15+ limited |
| Samsung | ✅ | ✅ | Chromium-based |

## Feature Detection

```javascript
// Comprehensive feature check
async function checkXRFeatures() {
  if (!navigator.xr) {
    return { supported: false, reason: 'WebXR not available' };
  }
  
  const features = {
    immersiveVR: await navigator.xr.isSessionSupported('immersive-vr'),
    immersiveAR: await navigator.xr.isSessionSupported('immersive-ar'),
    handTracking: false,
    spatialAudio: false
  };
  
  // Check for optional features after getting session
  try {
    const session = await navigator.xr.requestSession('inline');
    features.handTracking = session.featuresSupported?.hand-tracking || false;
    session.end();
  } catch {}
  
  return features;
}
```

## Common Use Cases

| Use Case | Recommended Setup |
|----------|-------------------|
| 360° Viewer | Inline session, EquirectangularProjection |
| Product Viewer | local-floor, OrbitControls fallback |
| Social Space | unbounded, multi-user (WebSocket/WebRTC) |
| Training/Simulation | bounded-floor, physics |
| AR Try-On | immersive-ar, DOM overlay |
| Game | local-floor, teleportation, physics |

## A-Frame Quick Start (No Build Required)

```html
<script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/aframe-extras@7.2.0/dist/aframe-extras.min.js"></script>

<a-scene vr-mode-ui="enabled: true">
  <a-entity id="rig" movement-controls="fly: true; speed: 0.1">
    <a-entity camera look-controls></a-entity>
    <a-entity laser-controls="hand: left"></a-entity>
    <a-entity laser-controls="hand: right"></a-entity>
  </a-entity>
  
  <a-box position="0 1 -3" color="red"></a-box>
  <a-sky color="skyblue"></a-sky>
</a-scene>
```

## Resources

- [WebXR Spec](https://immersive-web.github.io/webxr/)
- [Three.js WebXR Guide](https://threejs.org/docs/#manual/en/vr/WebXR)
- [Meta Quest Development](https://developer.oculus.com/webxr/)
- [WebXR Samples](https://immersive-web.github.io/webxr-samples/)
