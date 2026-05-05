# Prompt Improver

Rule-based Chrome extension that adds a floating enhance button above chat inputs and rewrites prompts into a stronger structure.

## What it does

- Detects visible message boxes on chat-like pages
- Places a sparkle button just above the send area
- Opens a compact prompt tools panel above the chat box
- Enhances the current prompt in-place with quick prompt modes
- Inserts curated templates into the active chat box
- Uses a local rule engine only, with no LLM or API dependency
- Rewrites into this structure:

```md
Role:
Objective:
Context:
Instructions:
Output Format:
Constraints:
```

## Supported behavior

- Site-aware selector map for `chatgpt.com`, `chat.openai.com`, `gemini.google.com`, `claude.ai`, `perplexity.ai`, `copilot.microsoft.com`, `poe.com`, `grok.com`, `x.com`, and `notion.so`
- Multi-stage enhancement pipeline: raw prompt -> intent classification -> domain template -> AI-specific optimization -> final enhanced prompt
- Cross-sector prompt enhancement with sector detection for software, marketing, writing, research, design, business, data, education, career, and support
- Intent-aware templates for build, write, analyze, explain, brainstorm, improve, summarize, and plan requests
- Compact template selection with capped instructions and constraints to reduce verbosity and repetition
- Prompt modes: `Enhance`, `Shorter`, `Detailed`, `Professional`, `Creative`, and `Technical`
- Built-in template library for writing, coding, research, marketing, business, and learning use cases
- Output shaping based on cues like `table`, `email`, `json`, `code`, `steps`, and `bullets`
- Compact universal template designed to be scalable across domains and easy for LLMs to follow
- Simple post-action controls: `Undo` and `Copy`

## Load the extension

1. Open `chrome://extensions`
2. Enable `Developer mode`
3. Click `Load unpacked`
4. Select this folder: `/Users/hemkantsah/Extension/prompt improver`

## Notes

- The first version injects on all pages and only appears when a suitable large text input is visible.
- Detection now prefers a hostname-based selector map for major AI apps, then falls back to generic chat input detection.
- Prompt quality now depends on a rule-based template engine rather than only a single generic formatter.
- The latest version favors shorter, more specific prompt sections and explicit output format guidance.
- Templates are inserted locally and can use the current prompt as source context.
- This is a local-first MVP. No network calls are made.
- The rule engine is intentionally predictable and easy to extend.
