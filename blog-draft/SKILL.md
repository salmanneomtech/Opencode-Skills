---
name: blog-draft
description: Draft a blog post from ideas and resources. Use when users want to write a blog post, create content from research, or draft articles. Guides through research, brainstorming, outlining, and iterative drafting with version control.
license: MIT
allowed-tools: Read, Write, Glob, WebFetch, Bash
metadata:
  author: https://github.com/luongnv89
  version: "1.0.0"
  domain: content
  triggers: blog post, write article, draft content, create blog
  role: specialist
  scope: generation
  output-format: document
---

# Blog Draft Skill

Drafts a blog post from ideas and resources with structured workflow.

## User Input

User should provide:
- **Idea/Topic**: The main concept or theme
- **Resources**: URLs, files, or references (optional but recommended)
- **Target audience**: Who the blog post is for (optional)
- **Tone/Style**: Formal, casual, technical, etc. (optional)

## Workflow Steps

### Step 1: Research & Resource Collection

1. Create `resources/` subfolder in the blog post directory
2. For each provided resource:
   - **URLs**: Fetch and save key information
   - **Files**: Read and summarize
   - **Topics**: Use web search to gather information

### Step 2: Brainstorm & Clarify

Present:
- **Main themes** identified from research
- **Potential angles** for the blog post
- **Key points** that should be covered

Ask clarifying questions:
- What is the main takeaway you want readers to have?
- What's the target length? (short: 500-800, medium: 1000-1500, long: 2000+)

### Step 3: Propose Outline

Create a structured outline:

```markdown
# Blog Post Outline: [Title]

## Meta Information
- **Target Audience**: [who]
- **Tone**: [style]
- **Target Length**: [word count]
- **Main Takeaway**: [key message]

## Proposed Structure

### Hook/Introduction
- Opening hook idea
- Context setting
- Thesis statement

### Section 1: [Title]
- Key point A
- Key point B
- Supporting evidence

### Conclusion
- Summary of key points
- Call to action
```

### Step 4: Write Draft

Based on the approved outline:
- Engaging introduction with hook
- Clear section headers
- Supporting evidence from research
- Smooth transitions
- Strong conclusion with takeaway
- **Citations**: All factual claims MUST cite the original source

### Step 5: Iterate

**If user requests changes:**
- Note all modifications
- Increment version number (v0.2, v0.3, etc.)
- Incorporate all feedback

## Output Files Structure

```
blog-posts/
└── YYYY-MM-topic-name/
    ├── resources/
    │   └── source-1-name.md
    ├── OUTLINE.md
    ├── draft-v0.1.md
    └── draft-v0.2.md (if iterations)
```

## Tips for Quality

- **Hook**: Start with a question, surprising fact, or relatable scenario
- **Flow**: Each paragraph should connect to the next
- **Evidence**: Support claims with data from research
- **Citations**: ALWAYS cite sources for statistics and factual claims
- **Voice**: Maintain consistent tone throughout
- **CTA**: End with a clear call-to-action