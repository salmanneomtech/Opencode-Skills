# Text-to-Speech Skills

Free text-to-speech, voice cloning, and audio generation APIs.

## Coqui AI - FREE, OPEN SOURCE

Running locally or via hosted API (free tier available).

```javascript
// Local (Docker)
const { SST } = require('coqui-stt');
const model = await SST.loadModel('en');
const result = await model.transcribe(audioBuffer);

// Or use Coqui API
async function coquiTTS(text, voiceId) {
  const response = await fetch("https://api.coqui.ai/v2/tts", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": "Bearer YOUR_COQUI_KEY"
    },
    body: JSON.stringify({
      text,
      voice_id: voiceId,
      model: " XTTSv2"
    })
  });
  const audio = await response.arrayBuffer();
  return Buffer.from(audio);
}
```

## Bark (Hugging Face) - FREE

Text-to-speech and more.

```javascript
// Bark via Hugging Face
async function barkTTS(text) {
  const response = await fetch(
    "https://api-inference.huggingface.co/models/suno/bark",
    {
      headers: { Authorization: "Bearer YOUR_HF_TOKEN" },
      method: "POST",
      body: JSON.stringify({
        inputs: text,
        options: { wait_for_model: true }
      })
    }
  );
  return Buffer.from(await response.arrayBuffer());
}
```

## PlayHT - FREE TIER

Natural voices with free tier.

```javascript
async function playhtTTS(text, voice = "larry") {
  const response = await fetch("https://api.play.ht/v1/tts", {
    method: "POST",
    headers: {
      "Authorization": "Bearer YOUR_PLAYHT_KEY",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      text,
      voice,
      format: "mp3"
    })
  });
  return response.json().then(r => r.audio_url);
}
```

## ElevenLabs - FREE TIER

High-quality voices (1000 chars/month free).

```javascript
async function elevenTTS(text, voiceId = "pNInz6obmvDvR3e") {
  const response = await fetch(
    `https://api.elevenlabs.io/v1/text-to-speech/${voiceId}`,
    {
      method: "POST",
      headers: {
        "xi-api-key": "YOUR_ELEVEN_KEY",
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        text,
        model_id: "eleven_monolingual_v1"
      })
    }
  );
  return Buffer.from(await response.arrayBuffer());
}
```

## Comparison

| Service | Free Tier | Quality | Voice Cloning |
|---------|----------|--------|-----------|
| Coqui | Unlimited | Good | Yes |
| PlayHT | 5000 chars | Great | Yes |
| ElevenLabs | 1000 chars | Excellent | Yes |
| Bark | Limited | Good | Yes |

## API Keys

- **Hugging Face**: https://huggingface.co/settings/tokens
- **Coqui**: https://app.coqui.ai
- **PlayHT**: https://play.ht
- **ElevenLabs**: https://elevenlabs.io