---
name: gltf-pipeline
description: |
  Optimize 3D assets for the web using GLTF/GLB pipelines, Draco compression, texture optimization,
  and model preparation. Use when user mentions glTF, GLB, Draco compression, 3D model optimization,
  texture compression (KTX2, Basis), model pipeline, asset optimization, GLTF loader, 3D model format,
  converting OBJ/FBX to glTF, mesh optimization, reduce poly count, texture atlas, or wants to prepare
  3D assets for web/Three.js/R3F/Babylon.js. Also triggers for any 3D asset pipeline, mesh processing,
  or preparing 3D models for production deployment.
---

# GLTF/GLB Pipeline Skill

Optimize, convert, and prepare 3D assets for web delivery using the glTF format and its ecosystem.

## Why glTF?

```
glTF = JPEG for 3D
- Binary-efficient (.glb)
- Web-native (JSON + binary)
- Industry standard
- Universal browser support
```

## Pipeline Overview

```
Source Model → Convert → Optimize → Compress → Deliver
   (FBX/OBJ)   (gltf)   (DRACO)    (KTX2)    (CDN)
```

## Tooling

```bash
# Core tools
npm install -g gltf-transform
npm install -g @gltf-transform/cli

# Draco encoder (for compression)
# Download from: https://github.com/google/draco/releases

# Texture compression
npm install @aspect-dev/texture-compressor
npm install @nicolo-ribaudo/glif-lzma

# Python tools
pip install pygltflib
pip install trimesh
```

## Basic Conversion

### FBX/OBJ → glTF

```bash
# Using Blender's CLI (requires Blender installed)
blender -b -P export_gltf.py -- input.fbx output.gltf

# Using FBX2glTF (cross-platform)
FBX2glTF -i input.fbx -o output.glb

# Using assimp (open 3D models library)
# Install: https://github.com/assimp/assimp
# Compile with: cmake -DASSIMP_BUILD_ASSIMP_TOOLS=ON ..
assimp export input.obj output.gltf
```

### glTF → GLB (binary)

```bash
# Using gltf-transform
gltf-transform copy input.gltf output.glb

# Using gltf-pipeline
gltf-pipeline -i input.gltf -o output.glb

# Using Blender
# Export as glTF Binary (.glb)
```

## Draco Compression

```bash
# Install Draco encoder
# 1. Download from: https://github.com/google/draco/releases
# 2. Extract to: /usr/local/bin/draco_encoder

# Compress with Draco
gltf-transform compress input.gltf output.glb \
  --texture-compressor webp \
  --texture-resize 1024 \
  --draco

# Custom Draco settings
gltf-transform draco input.gltf output.glb \
  --compress-meshes \
  --quantize-position-bits 14 \
  --quantize-normal-bits 10 \
  --quantize-texcoord-bits 12
```

### Loading Compressed Models

```javascript
// Three.js with Draco loader
import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const dracoLoader = new DRACOLoader();
dracoLoader.setDecoderPath('https://www.gstatic.com/draco/versioned/decoders/1.5.6/');

const gltfLoader = new GLTFLoader();
gltfLoader.setDRACOLoader(dracoLoader);

gltfLoader.load('model.glb', (gltf) => {
  scene.add(gltf.scene);
});
```

## Texture Optimization

### KTX2 with Basis Universal

```bash
# Install basisu compressor
# Download: https://github.com/binomiald/basis_supertux/releases

# Convert textures to KTX2
gltf-transform ktx2 input.gltf output.glb \
  --embed \
  --priority 1,0 \
  --slots "baseColor,normal,metallicRoughness"
```

### WebP Compression

```bash
# Convert PNG/JPG to WebP
gltf-transform convert input.gltf output.glb \
  --texture-compressor webp \
  --texture-resize 2048 \
  --texture-resize-limit none
```

### Texture Atlas Generation

```bash
# Create texture atlas from multiple textures
gltf-toolkit textureAtlas \
  --input model.gltf \
  --output model_atlas.glb \
  --padding 2 \
  --power-of-two
```

## Mesh Optimization

### Decimation (Reduce Poly Count)

```bash
# Reduce triangle count
gltf-transform decimated input.gltf output.glb \
  --ratio 0.5  # Keep 50% of triangles

# Target specific count
gltf-transform decimated input.gltf output.glb \
  --target 10000  # Target 10k triangles

# Weld vertices
gltf-transform weld input.gltf output.glb \
  --tolerance 0.001

# Remove doubles
gltf-transform dedup input.gltf output.glb
```

### Instancing

```bash
# Convert repeated meshes to instances
gltf-transform instance input.gltf output.glb
```

### Pruning

```bash
# Remove unused nodes/meshes
gltf-transform prune input.gltf output.glb

# Remove empty nodes
gltf-transform clean input.gltf output.glb

# Remove unused materials
gltf-transform material input.glbt output.glb \
  --keep-oem-pbr
```

## Advanced Pipeline

### Full Optimization Script

```javascript
// optimize-gltf.mjs
import { Document, NodeIO, GLTFResources } from '@gltf-transform/core';
import { dedup, draco, textureCompress, flatten, join, resample } from '@gltf-transform/extensions';
import { draco3d } from 'draco3dgltf';
import { EXT_meshopt_compression } from '@gltf-transform/extensions';

async function optimize(inputPath, outputPath, options = {}) {
  const io = new NodeIO().registerExtensions([...ALL_EXTENSIONS]);
  io.registerDependencies({
    'draco3d.decoder': await draco3d.createDecoderModule(),
    'draco3d.encoder': await draco3d.createEncoderModule(),
  });

  const doc = await io.read(inputPath);
  const extensions = doc.createExtension(EXT_meshopt_compression);
  
  // Optimization steps
  await doc.transform(
    resample(),                    // Normalize animations
    flatten(),                     // Flatten scene hierarchy
    dedup(),                       // Remove duplicate accessors
    draco({                         // Apply Draco compression
      method: 'edgebreaker',
      encodeSpeed: 5,
      decodeSpeed: 5,
    }),
    textureCompress({               // Compress textures
      encoder: 'webp',
      quality: 0.8,
    }),
    meshopt({                       // Mesh optimizer
      level: 'medium',
      target: 'size',
    })
  );

  await io.write(outputPath, doc);
  console.log(`Optimized: ${inputPath} → ${outputPath}`);
}

optimize('input.glb', 'output.glb');
```

### Batch Processing

```javascript
// batch-optimize.mjs
import { optimize } from './optimize-gltf.mjs';
import { readdir } from 'fs/promises';

const files = await readdir('./models');
const jobs = files
  .filter(f => f.endsWith('.glb') && !f.includes('.optimized'))
  .map(async (file) => {
    const input = `./models/${file}`;
    const output = `./models/${file.replace('.glb', '.optimized.glb')}`;
    try {
      await optimize(input, output);
      console.log(`✓ ${file}`);
    } catch (e) {
      console.error(`✗ ${file}:`, e.message);
    }
  });

await Promise.all(jobs);
```

## Three.js Loader Best Practices

```javascript
import { useGLTF, useTexture } from '@react-three/drei';
import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js';
import { KTX2Loader } from 'three/addons/loaders/KTX2Loader.js';

// With Draco + KTX2
function Model({ url }) {
  const { scene } = useGLTF(url);
  
  // Draco handled automatically if present in URL
  // KTX2 textures auto-detected
  
  return <primitive object={scene} />;
}

// Manual setup
useGLTF.preload('/model.glb', true, true, (loader) => {
  const dracoLoader = new DRACOLoader();
  dracoLoader.setDecoderPath('/draco/');
  
  const ktx2Loader = new KTX2Loader();
  ktx2Loader.setTranscoderPath('/basis/');
  
  loader.setDRACOLoader(dracoLoader);
  loader.setKTX2Loader(ktx2Loader);
  
  return loader;
});
```

## Size Targets

| Asset Type | Target Size | Notes |
|------------|-------------|-------|
| Mobile character | < 500 KB | Draco + low-poly |
| Desktop character | < 2 MB | Draco + PBR textures |
| Architecture | < 1 MB | Instanced geometry |
| Product showcase | < 3 MB | High-res textures, KTX2 |
| UI icon (3D) | < 10 KB | No textures |

## Quality vs Size

```
┌─────────────────────────────────────────────────────────┐
│  Quality    │  Triangles  │  Textures  │  Size      │
├─────────────────────────────────────────────────────────┤
│  Preview    │  < 10K       │  512px     │  < 100KB   │
│  Mobile     │  < 50K       │  1024px    │  < 500KB   │
│  Standard   │  < 150K      │  2048px    │  < 2MB     │
│  Ultra      │  < 500K      │  4096px    │  < 10MB    │
└─────────────────────────────────────────────────────────┘
```

## Debugging

```bash
# View model info
gltf-transform inspect input.glb

# Validate
gltf-transform validate input.glb

# Show texture sizes
gltf-transform inspect input.glb --textures

# Compare sizes
gltf-transform inspect input.glb output.glb
```

## Blender Export Settings

When exporting from Blender:

```python
# Best settings for glTF export
bpy.ops.export_scene.gltf(
    filepath=path,
    export_format='GLB',
    export_materials='EXPORT',
    export_draco_meshopt_compression=True,  # Enable Draco + meshopt
    export_draco_compression_level=6,        # Compression level
    export_texture_compression='WEBP',       # Texture format
    export_embed_textures=True,              # Embed textures
    export_normals=True,
    export_tangents=True,
    export_attributes=True,
    export_animations=True,
    export_frame_range=True,
    export_morph=True,
    export_lights=False,                     # Usually not needed
    export_cameras=False,
)
```

## Resources

- [glTF Spec](https://www.khronos.org/registry/glTF/)
- [glTF Transform](https://gltf-transform.github.io/)
- [Google Draco](https://github.com/google/draco)
- [Meshoptimizer](https://github.com/zeux/meshoptimizer)
- [Khronos Texture Format](https://www.khronos.org/ktx/)
