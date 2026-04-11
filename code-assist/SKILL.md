# Code Assist Skills

Local code completion, code actions, and AI-powered development tools.

## Continue.dev - FREE, SELF-HOSTED

Open-source Continue protocol for code actions in VS Code/Cursor.

```javascript
// Continue.dev config in ~/.continue/config.json
{
  "models": [
    {
      "model": "claude-3.5-sonnet",
      "provider": "anthropic",
      "api_key": "sk-..."
    },
    {
      "model": "codestral",  
      "provider": "mistral",
      "api_key": "..."
    }
  ]
}
```

## OpenAI API - Code Generation

```javascript
// Code completion with GPT-4
const { OpenAI } = require('openai');
const client = new OpenAI({ apiKey: process.env.OPENAI_KEY });

async function completeCode(prefix, suffix) {
  const completion = await client.chat.completions.create({
    model: "gpt-4o",
    messages: [{
      role: "system", 
      content: "You are a code completion assistant. Given the prefix and suffix of code, output ONLY the missing middle code."
    }, {
      role: "user",
      content: `Complete this code:\n\nPrefix: ${prefix}\n...${suffix}`
    }],
    max_tokens: 500
  });
  return completion.choices[0].message.content;
}
```

## Anthropic API - claude-code (BETA)

```javascript
const Anthropic = require('@anthropic-ai/sdk');
const claude = new Anthropic({ apiKey: process.env.ANTHROPIC_KEY });

async function codeAction(code, instruction) {
  const message = await claude.messages.create({
    model: "claude-3-5-sonnet-20241022",
    max_tokens: 4096,
    messages: [{
      role: "user",
      content: [
        { type: "text", text: instruction },
        { type: "tool_use", id: "code", name: "Edit", input: { file_path: "file.py", code_string: code } }
      ]
    }]
  });
  return message;
}
```

## GitHub Copilot API - FREE FOR OSS

```javascript
// GitHub Copilot extension in VS Code
// Just add to VS Code settings:
// "github.copilot.enable": true
```

## Code Actions Examples

| Action | Prompt |
|--------|-------|
| Explain code | "What does this function do?" |
| Fix bug | "Find and fix the bug in this code" |
| Write test | "Write unit tests for this function" |
| Add docs | "Add JSDoc comments" |
| Refactor | "Make this more idiomatic" |

## Local LLM Options

### Ollama

```bash
# Install
curl -fsSL https://ollama.ai | sh

# Run
ollama run codellama
ollama run starcoder
```

### llama.cpp (GGUF models)

```javascript
const { Gguf } = require('llama.cpp');
const model = new Gguf('./codellama-7b.Q4_K_M.gguf');
await model.load();
const result = model.predict(prompt);
```

## VS Code Extensions

- **Continue** - https://continue.dev
- **GitHub Copilot** - Built-in
- **Codeium** - Free for individuals
- **Tabnine** - Free tier available

## Configuration

```json
// ~/.continue/config.json
{
  "allowAnonymousTelemetry": false,
  "maxTokens": 4096,
  "context": {
    "ignore": ["node_modules", "dist", "*.pyc"]
  }
}
```