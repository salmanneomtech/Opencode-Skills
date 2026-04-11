# 3D Generation Skills

Generate 3D models from images, text, or point clouds using free APIs.

## Shap-E (Hugging Face) - FREE

Text-to-3D and image-to-3D generation via Hugging Face Inference API.

```javascript
// Node.js - Shap-E 3D generation
async function generate3DModel(prompt) {
  const response = await fetch(
    "https://api-inference.huggingface.co/models/open-sh/Shap-E",
    {
      headers: { Authorization: "Bearer YOUR_HF_TOKEN" },
      method: "POST",
      body: JSON.stringify({ inputs: prompt })
    }
  );
  const buffer = await response.arrayBuffer();
  return Buffer.from(buffer);
}
```

**API Key**: Get free token at https://huggingface.co/settings/tokens

## TripoSR (Vaibhavs API) - FREE TIER

High-quality 3D from image.

```javascript
// Node.js - TripoSR via Vaibhavs API
async function tripoSR(imageUrl) {
  const response = await fetch("https://api.vaibhavs.in/v1/triposr", {
    method: "POST",
    headers: { 
      "Content-Type": "application/json",
      "Authorization": "Bearer YOUR_API_KEY" 
    },
    body: JSON.stringify({ image_url: imageUrl })
  });
  return response.json();
}
```

## Meshy API - FREE CREDITS

Image-to-3D with free tier.

```javascript
// Node.js - Meshy API
const MESHY_API = "https://api.meshy.xyz/v2/image-to-3d";
const MESHY_KEY = "YOUR_MESHY_KEY";

async function imageTo3D(imageUrl) {
  const response = await fetch(MESHY_API, {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${MESHY_KEY}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      image_url: imageUrl,
      enable_pbr: true
    })
  });
  const data = await response.json();
  
  // Poll for result
  return pollTask(data.result);
}
```

**Sign up**: https://meshy.ai (free credits on signup)

## Usage Examples

| Use Case | Best Option |
|---------|-----------|
| Quick prototyping | Shap-E |
| High quality output | Meshy |
| Image-to-3D | TripoSR |

## Download & View

```bash
# Download and view .glb file
curl -L "URL_TO_FILE" -o model.glb
# View in browser: https://modelviewer.dev/
```