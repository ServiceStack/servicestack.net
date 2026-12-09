---
title: AI Chat - use your Claude Code, Codex and Antigravity subscriptions
url: https://docs.servicestack.net/releases/v10_06#servicestack.ai.chat-cli-subscription-providers
image: /img/posts/ai-chat-cli-providers/bg.webp
order: 2
---

**AI Chat** can now use the AI subscriptions you already pay for during local development. When the **Claude Code** (`claude`), **Codex** (`codex`) or **Google Antigravity** (`agy`) CLI is installed and signed in, requests run through it instead of a paid API key. On hosted servers without the CLI, the same providers fall back to their regular HTTP APIs using the same `llms.json`, so you don't need different configs for development and production.

Antigravity discovers the models available to your subscription, Claude Code sends images and documents natively, and Codex supports reasoning effort, `json_schema` structured output and reports token usage. You can also now switch between **ChatGPT subscriptions** and workspaces, and the new **Sarvam AI** provider adds Sarvam-105B, GLM-5.3, DeepSeek V4.1 Flash and Gemma 4 models with tool calling and reasoning.
