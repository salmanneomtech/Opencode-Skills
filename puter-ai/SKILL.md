# Puter.js - Free Unlimited Image & Video Generation

**100% FREE - No API key needed!**

## What is Puter.js?

A JavaScript library that provides free, unlimited access to image and video generation models. Users pay for their own usage (the "user-pays" model), so you don't need any API keys!

## Quick Start

Add this script to your HTML:
```html
<script src="https://js.puter.com/v2/"></script>
```

Then use it in your code:

## Image Generation (Completely Free!)

```javascript
// Generate an image
puter.ai.generateImage('a cute cat sitting on a sofa', {
    model: 'black-forest-labs/FLUX.1-schnell-Free'
}).then(result => {
    console.log(result.image_url);
});
```

## Video Generation (Completely Free!)

```javascript
// Generate a video
puter.ai.generateVideo('a futuristic city with flying cars', {
    model: 'wan-ai/wan2.2-t2v-a14b'
}).then(result => {
    console.log(result.video_url);
});
```

## Available Models

### Image Models (Free!)
| Model | Description |
|-------|-------------|
| `black-forest-labs/FLUX.1-schnell-Free` | Fast, high quality |
| `black-forest-labs/FLUX.1-schnell` | Best quality |
| `gpt-image-1` | OpenAI GPT Image |
| `dall-e-3` | DALL-E 3 |
| `gemini-2.5-flash-image-preview` | Google Gemini |
| `ByteDance-Seed/Seedream-4.0` | ByteDance |

### Video Models (Free!)
| Model | Description |
|-------|-------------|
| `wan-ai/wan2.2-t2v-a14b` | Wan 2.2 Text-to-Video |
| `wan-ai/wan2.2-i2v-a14b` | Wan 2.2 Image-to-Video |

## Complete HTML Example

```html
<!DOCTYPE html>
<html>
<head>
    <title>Free AI Generator</title>
    <script src="https://js.puter.com/v2/"></script>
</head>
<body>
    <h1>AI Image Generator</h1>
    <input type="text" id="prompt" placeholder="Enter your prompt..." value="a cute cat">
    <button onclick="generate()">Generate</button>
    <div id="result"></div>
    
    <script>
        async function generate() {
            const prompt = document.getElementById('prompt').value;
            const result = await puter.ai.generateImage(prompt, {
                model: 'black-forest-labs/FLUX.1-schnell-Free'
            });
            document.getElementById('result').innerHTML = 
                `<img src="${result.image_url}" width="512">`;
        }
    </script>
</body>
</html>
```

## Key Features

- ✅ **No API key needed**
- ✅ **No signup required**
- ✅ **Free unlimited generation**
- ✅ **No credit card**
- ✅ **Serverless** - runs in browser
- ✅ **Multiple models** - Flux, GPT Image, DALL-E, Gemini, Wan

## Trigger Phrases

- "puter", "puter.js"
- "free unlimited image"
- "free video generation"
- "no api key image generation"