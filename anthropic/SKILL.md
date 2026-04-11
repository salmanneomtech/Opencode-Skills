---
name: anthropic
description: Use when integrating with Anthropic Claude API, building AI applications with Claude, or using the Claude Code CLI. Invoke for API calls, tool use, or Claude integration.
license: MIT
metadata:
  author: https://github.com/Jeffallan
  version: "1.0.0"
  domain: ai
  triggers: Anthropic, Claude, Claude API, claude.ai, Claude Code, anthropic-api, messages API, tool use
  role: specialist
  scope: implementation
  output-format: code
  related-skills: llm-testing, prompt-engineer, langchain, fine-tuning-expert
---

# Anthropic Claude Expert

Expert in building applications with Anthropic's Claude API and Claude Code CLI.

## When to Use This Skill

- Building AI applications with Claude API
- Integrating Claude for chat/completion
- Using tool use with Claude
- Setting up Claude Code CLI
- Implementing function calling

## Core Workflow

1. **Choose model** — claude-3-5-sonnet-20241022, claude-3-opus, etc.
2. **Build messages** — System prompt + user messages + optional tool use
3. **Call API** — Use Anthropic client or HTTP directly
4. **Handle response** — Parse text, use tool results
5. **Iterate** — Continue conversation with assistant messages

### End-to-End Example: Basic Chat

```typescript
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

const message = await client.messages.create({
  model: 'claude-3-5-sonnet-20241022',
  max_tokens: 1024,
  system: 'You are a helpful coding assistant.',
  messages: [
    { role: 'user', content: 'How do I center a div in CSS?' }
  ],
});

console.log(message.content[0].type); // 'text'
console.log(message.content[0].text);
```

### End-to-End Example: Tool Use

```typescript
const message = await client.messages.create({
  model: 'claude-3-5-sonnet-20241022',
  max_tokens: 1024,
  tools: [
    {
      name: 'write_file',
      description: 'Write content to a file',
      input_schema: {
        type: 'object',
        properties: {
          path: { type: 'string', description: 'File path' },
          content: { type: 'string', description: 'File content' }
        },
        required: ['path', 'content']
      }
    }
  ],
  messages: [
    { role: 'user', content: 'Create a hello.txt file' }
  ],
});

// Handle tool use
for (const block of message.content) {
  if (block.type === 'tool_use') {
    const result = await executeTool(block.name, block.input);
    // Continue with tool result...
  }
}
```

### End-to-End Example: Claude Code CLI

```bash
# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Use in project
claude -p "Explain this code"

# With specific file
claude --file src/main.ts

# Chat mode
claude
```

## Common Patterns

### Streaming Response

```typescript
const stream = await client.messages.stream({
  model: 'claude-3-5-sonnet-20241022',
  max_tokens: 1024,
  messages: [{ role: 'user', content: 'Count to 5' }],
});

for await (const chunk of stream) {
  if (chunk.type === 'content_block_delta') {
    process.stdout.write(chunk.delta.text);
  }
}
```

### Vision/Image Input

```typescript
const message = await client.messages.create({
  model: 'claude-3-5-sonnet-20241022',
  max_tokens: 1024,
  messages: [{
    role: 'user',
    content: [
      { type: 'image', source: { type: 'base64', media_type: 'image/png', data: '...' } },
      { type: 'text', text: 'What is in this image?' }
    ]
  }],
});
```

### Token Counting

```typescript
const count = await client.countTokens({
  model: 'claude-3-5-sonnet-20241022',
  messages: [{ role: 'user', content: 'Hello world' }],
});
console.log(count.input_tokens); // 4
```

## Constraints

### MUST DO
- Use environment variable for API key (`ANTHROPIC_API_KEY`)
- Respect rate limits and tokens
- Use streaming for long responses
- Implement proper error handling
- Track token usage for cost

### MUST NOT DO
- Hardcode API keys in source
- Ignore rate limit errors
- Exceed max_tokens without justification
- Use older models when newer available

## Output Templates

When implementing Anthropic solutions, provide:
1. API client setup with proper typing
2. Function/message building
3. API call with error handling
4. Response parsing
5. Cost tracking if applicable

## Knowledge Reference

Claude API, Messages API, Tool Use, Claude Code CLI, streaming, vision input, token counting, rate limits