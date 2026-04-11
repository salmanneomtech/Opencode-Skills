# Image Tools Skills

Upscaling, inpainting, background removal, and image enhancement APIs.

## Real-ESRGAN API - FREE

Image upscaling via free APIs.

```javascript
// Real-ESRGAN via Hugging Face
async function upscaleESRGAN(imageUrl, scale = 4) {
  const response = await fetch(
    "https://api-inference.huggingface.co/models/caexar/Real-ESRGAN-x4",
    {
      headers: { Authorization: "Bearer YOUR_HF_TOKEN" },
      method: "POST",
      body: JSON.stringify({ inputs: imageUrl })
    }
  );
  const buffer = await response.arrayBuffer();
  return Buffer.from(buffer);
}
```

## Remove.bg - FREE TIER

Background removal (free API for first 50 calls).

```javascript
const REMOVE_BG_KEY = "YOUR_REMOVE_BG_KEY";

async function removeBackground(imageUrl) {
  const FormData = require('form-data');
  const form = new FormData();
  form.append('image_url', imageUrl);
  form.append('size', 'auto');
  
  const response = await fetch("https://api.remove.bg/v1/remove", {
    method: "POST",
    headers: { "X-Api-Key": REMOVE_BG_KEY },
    body: form
  });
  
  return Buffer.from(await response.arrayBuffer());
}
```

## Cleanup.pictures - FREE API

Image cleanup and inpainting.

```javascript
const CLEANUP_KEY = "YOUR_CLEANUP_KEY";

async function cleanupImage(imageUrl, prompt) {
  const response = await fetch("https://api.cleanup.pictures/v1/enhance/remove", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${CLEANUP_KEY}`,
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      image_url: imageUrl,
      mask_type: "auto"
    })
  });
  return response.json();
}
```

## Clipdrop API - FREE TIER

Background removal, relighting, re-imagine.

```javascript
const CLIPDROP_KEY = "YOUR_CLIPDROP_KEY";

async function clipRemoveBg(imageUrl) {
  const response = await fetch(
    "https://api.clipdrop.co/remove-background/v1",
    {
      method: "POST",
      headers: {
        "x-api-key": CLIPDROP_KEY,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({ image_file: imageUrl })
    }
  );
  return Buffer.from(await response.arrayBuffer());
}

// Image re-imagine
async function clipReimagine(imageUrl, prompt) {
  const response = await fetch(
    "https://api.clipdrop.co/reimagine/v1",
    {
      method: "POST",
      headers: { "x-api-key": CLIPDROP_KEY },
      body: JSON.stringify({
        image_file: imageUrl,
        prompt: prompt
      })
    }
  );
  return response.json().then(r => r.generated_images[0]);
}
```

## Stability AI - FREE CREDITS

Inpainting, image generation, upscaling.

```javascript
const STABILITY_KEY = "YOUR_STABILITY_KEY";

async function inpaintImage(imageUrl, maskUrl, prompt) {
  const response = await fetch(
    "https://api.stability.ai/v2beta/image-inpainting",
    {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${STABILITY_KEY}`,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        image: imageUrl,
        mask: maskUrl,
        text_prompt: prompt,
        cfg_scale: 7,
        samples: 1
      })
    }
  );
  return response.json();
}
```

## Comparison

| Service | Function | Free Tier |
|---------|----------|----------|
| Remove.bg | BG Remove | 50/month |
| Clipdrop | BG Remove, Reimagine | 100/month |
| Cleanup.pictures | Cleanup | 100/month |
| Real-ESRGAN | Upscale | Unlimited |
| Stability AI | Inpaint | 100 credits |

## API Keys

- **Hugging Face**: https://huggingface.co/settings/tokens
- **Remove.bg**: https://www.remove.bg/api
- **Clipdrop**: https://clipdrop.co/apis
- **Cleanup.pictures**: https://cleanup.pictures
- **Stability AI**: https://platform.stability.ai

## Quick Start

```javascript
// Universal wrapper
const services = {
  removeBg: (url) => removeBackground(url, REMOVE_BG_KEY),
  upscale: (url) => upscaleESRGAN(url, HF_TOKEN),
  cleanup: (url, prompt) => cleanupImage(url, prompt)
};

// Usage
const result = await services.removeBg("https://example.com/photo.jpg");
```