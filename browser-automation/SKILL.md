# Browser Automation Skills

AI-powered browser automation with Playwright, Selenium, and related tools.

## Playwright + AI

### With Anthropic Computer Use

```javascript
const { Anthropic } = require('@anthropic-ai/sdk');
const { chromium } = require('playwright');

const claude = new Anthropic({ apiKey: process.env.ANTHROPIC_KEY });

async function aiBrowserAction(prompt) {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  
  const result = await claude.messages.create({
    model: "claude-3-5-sonnet-20241022",
    tools: [{
      name: "computer",
      description: "Control a browser",
      input_schema: {
        type: "object",
        properties: {
          action: { type: "string", enum: ["click", "type", "goto", "screenshot"] },
          selector: { type: "string" },
          text: { type: "string" }
        }
      }
    }],
    messages: [{
      role: "user",
      content: prompt
    }]
  });
  
  await browser.close();
  return result;
}
```

### Playwright + GPT-4 Vision

```javascript
const { chromium } = require('playwright');
const { OpenAI } = require('openai');

const openai = new OpenAI();

async function aiClickByVision(goal) {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('https://target-site.com');
  
  const screenshot = await page.screenshot();
  
  const response = await openai.chat.completions.create({
    model: "gpt-4o",
    messages: [{
      role: "user",
      content: [{
        type: "text",
        text: `Given this screenshot, what CSS selector would click on the "${goal}"? Respond with ONLY a CSS selector.`
      }, {
        type: "image_url",
        image_url: { url: `data:image/png;base64,${screenshot.toString('base64')}` }
      }]
    }]
  });
  
  const selector = response.choices[0].message.content;
  await page.click(selector);
  await browser.close();
}
```

### Playwright MCP Server

```bash
# Install
npm install -g @playwright/mcp-server

# Config in opencode.json
{
  "mcpServers": {
    "playwright": {
      "command": "playwright-mcp-server",
      "args": []
    }
  }
}
```

## Selenium with AI

### WebdriverIO + AI

```javascript
const { chromium } = require('webdriverio');

async function aiSelenium(action) {
  const browser = await chromium.remote({
    capabilities: {
      "goog:chromeOptions": {
        args: ['--headless']
      }
    }
  });
  
  const { OpenAI } = require('openai');
  const ai = new OpenAI();
  
  const pageSource = await browser.getPageSource();
  const nextAction = await ai.chat.completions.create({
    model: "gpt-4o",
    messages: [{
      role: "user",
      content: `Current HTML: ${pageSource}. What action completes: "${action}"? Respond with JSON: {"action": "click|type|...", "target": "selector"}`
    }]
  });
  
  const { action: cmd, target } = JSON.parse(nextAction.choices[0].message.content);
  await browser[cmd](target);
  
  await browser.deleteSession();
}
```

## Browser Tools

### Apify (Free Tier)

```javascript
const { ApifyClient } = require('apify-client');
const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

async function apifyScrape(url) {
  const run = await client.actor("apify/cheerio-scraper").call({
    urls: [url],
    format: "json"
  });
  return dataset.items();
}
```

### ScraperAPI

```javascript
const SCRAPER_API_KEY = "YOUR_KEY";

async function smartFetch(url) {
  const response = await fetch(
    `http://api.scraperapi.com?api_key=${SCRAPER_API_KEY}&url=${encodeURIComponent(url)}`
  );
  return response.text();
}
```

## AI Actions Library

### playwright-ai (npm)

```javascript
const { AIAgent } = require('playwright-ai');

const agent = new AIAgent({
  browser: await chromium.launch(),
  aiProvider: 'anthropic'
});

await agent.goto('https://example.com');
await agent.do('Click the login button, then enter email "test@test.com" and click submit');
```

## Automation Recipes

| Task | Tool |
|------|------|
| Auto-fill forms | Playwright + AI |
| Visual testing | Percy + AI |
| E2E with AI | playwright-ai |
| Scraping | Apify, ScraperAPI |
| Screenshot testing | Playwright visual |

## Setup

```bash
# Install Playwright
npm init playwright@latest

# Install browsers
npx playwright install chromium

# AI dependencies
npm install openai @anthropic-ai/sdk playwright-ai
```

## Best Free Options

1. **Playwright** - Microsoft, free, active development
2. **Puppeteer** - Google, stable
3. **Apify** - 5GB/month free
4. **ScraperAPI** - 1000 requests/month free