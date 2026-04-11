# Image Generation API

Unified access to image generation APIs.

## Your API Keys

| Service | Key | Endpoint |
|---------|-----|----------|
| **Pixazo** | `ffe0dfd64c1e42619866b7ca9fbaedc9` | `https://api.pixazo.ai/v1/` |
| **PixVerse** | `sk-a259d07bf789c5469a32f0f0074c4abf` | `https://api.useapi.net/v2/pixverse/` |

---

# Video Generation (NEW!)

Your Pixazo API key works for videos too!

## Video Generation (Pixazo)

### Generate Video from Text
```bash
curl -X POST "https://api.pixazo.ai/v1/text-to-video" \
  -H "Authorization: Bearer ffe0dfd64c1e42619866b7ca9fbaedc9" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "a futuristic city at sunset with flying cars",
    "duration": 5,
    "aspect_ratio": "16:9",
    "resolution": "720p"
  }'
```

### Available Video Models
- **P Video** - Fast text-to-video, image-to-video
- **LTX-2** - Extended duration, audio+video
- **Sora** - OpenAI video
- **Veo** - Google video
- **Runway** - Hollywood quality
- **Kling** - Professional video
- **Luma Dream Machine** - Cinematic
- **PixVerse** - Social content optimized
- **Seedance** - ByteDance

### Response (poll for completion)
```json
{
  "status": "processing",
  "job_id": "vid_abc123",
  "estimated_time": 85
}
```

### Check Job Status
```bash
curl "https://api.pixazo.ai/v1/text-to-video/JOB_ID" \
  -H "Authorization: Bearer ffe0dfd64c1e42619866b7ca9fbaedc9"
```

---

## Quick Commands (Run in Terminal)

### Option 1: PixVerse / useapi.net (Your API Key)
- **Your Key**: `sk-a259d07bf789c5469a32f0f0074c4abf`
- **Endpoint**: https://api.useapi.net/v2/pixverse/
- **Models**: qwen-image, nano-banana, nano-banana-2, nano-banana-pro, seedream-4.0, seedream-4.5, seedream-5.0-lite

### Option 1: Pixazo API (YOUR NEW KEY)

#### Generate Image
```bash
curl -X POST "https://api.pixazo.ai/v1/generate" \
  -H "Authorization: Bearer ffe0dfd64c1e42619866b7ca9fbaedc9" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "a futuristic city at sunset",
    "model": "flux-schnell"
  }'
```

#### Available Models (Pixazo)
- Flux Schnell (fast)
- SDXL
- DALL-E
- Ideogram
- Qwen Image
- Stable Diffusion
- And 600+ more models

### Option 2: PixVerse API

#### Create Image
```bash
curl -X POST "https://api.useapi.net/v2/pixverse/images/create" \
  -H "Authorization: Bearer sk-a259d07bf789c5469a32f0f0074c4abf" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "a futuristic city at sunset",
    "model": "nano-banana-pro",
    "quality": "1080p"
  }'
```

### Option 3: Banana 2 API
- **Site**: https://banana2api.com/
- **Free**: Yes - free credits, no CC
- **Speed**: ~10 seconds

### Option 4: FluxImageGen
- **Site**: https://fluximagegen.com/
- **Free**: 5 requests/day
- **Speed**: 10-30 seconds

## Model Comparison (PixVerse)

| Model | Quality | Speed | Cost |
|-------|---------|-------|------|
| qwen-image | 720p-1080p | ~3s | Low |
| nano-banana | 1080p | Medium | Medium |
| nano-banana-2 | 1080p-1440p | Medium | Medium |
| nano-banana-pro | 1080p-2160p | Slower | High |
| seedream-4.0 | 1080p-1440p | Medium | Medium |
| seedream-4.5 | 1080p-1440p | Medium | Medium |

## Function Code (Run with Node.js)

### Option A: Pixazo API (NEW KEY)
```javascript
const https = require('https');
const PIXAZO_KEY = 'ffe0dfd64c1e42619866b7ca9fbaedc9';

async function generatePixazo(prompt, model = 'flux-schnell') {
  return new Promise((resolve, reject) => {
    const data = JSON.stringify({ prompt, model });
    const req = https.request({
      hostname: 'api.pixazo.ai',
      path: '/v1/generate',
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${PIXAZO_KEY}`,
        'Content-Type': 'application/json',
        'Content-Length': Buffer.byteLength(data)
      }
    }, res => {
      let body = '';
      res.on('data', chunk => body += chunk);
      res.on('end', () => resolve(JSON.parse(body)));
    });
    req.on('error', reject);
    req.write(data);
    req.end();
  });
}

// Usage: generatePixazo("a cat").then(console.log)
```

### Video Generation (Pixazo)
```javascript
const PIXAZO_KEY = 'ffe0dfd64c1e42619866b7ca9fbaedc9';

async function generateVideo(prompt, options = {}) {
  const { duration = 5, aspect_ratio = '16:9', resolution = '720p', model = 'p-video' } = options;
  const data = JSON.stringify({ prompt, duration, aspect_ratio, resolution, model });
  
  return new Promise((resolve, reject) => {
    const req = https.request({
      hostname: 'api.pixazo.ai',
      path: '/v1/text-to-video',
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${PIXAZO_KEY}`,
        'Content-Type': 'application/json',
        'Content-Length': Buffer.byteLength(data)
      }
    }, res => {
      let body = '';
      res.on('data', chunk => body += chunk);
      res.on('end', () => resolve(JSON.parse(body)));
    });
    req.on('error', reject);
    req.write(data);
    req.end();
  });
}

async function checkVideoJob(jobId) {
  return new Promise((resolve, reject) => {
    const req = https.request({
      hostname: 'api.pixazo.ai',
      path: `/v1/text-to-video/${jobId}`,
      method: 'GET',
      headers: { 'Authorization': `Bearer ${PIXAZO_KEY}` }
    }, res => {
      let body = '';
      res.on('data', chunk => body += chunk);
      res.on('end', () => resolve(JSON.parse(body)));
    });
    req.on('error', reject);
    req.end();
  });
}

// Usage: generateVideo("a flying car").then(console.log)
```

### Option B: PixVerse API
```javascript
const PIXVERSE_KEY = 'sk-a259d07bf789c5469a32f0f0074c4abf';
// ... same structure with hostname 'api.useapi.net', path '/v2/pixverse/images/create'
```

## Quick Command (Copy & Paste)

Generate an image:
```bash
curl -X POST "https://api.useapi.net/v2/pixverse/images/create" -H "Authorization: Bearer sk-a259d07bf789c5469a32f0f0074c4abf" -H "Content-Type: application/json" -d "{\"prompt\": \"YOUR PROMPT HERE\", \"model\": \"nano-banana-pro\", \"quality\": \"1080p\"}"
```

## Trigger Phrases

- "generate image", "create image"
- "generate video", "create video"
- "text to image", "AI image", "text to video"
- "pixverse", "nano-banana", "seedream"