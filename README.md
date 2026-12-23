# ChatGPT Next Web

[English](README.md) / [简体中文](README_CN.md) / [日本語](README_JA.md)

One-click deploy a well-designed, cross-platform private ChatGPT web UI.

一键部署跨平台私人 ChatGPT 应用。

## About this fork

This is a maintained deployment of the popular ChatGPT Next Web project.  
I keep it updated for personal and small-team use, with a focus on:

- Easy one-click deployment
- Privacy (all data stored locally)
- Compatibility with self-hosted models
- Clean, responsive UI

## Features

- One-click free deploy on Vercel
- Lightweight cross-platform client (~5MB)
- Full Markdown support (LaTeX, Mermaid, code highlight)
- Privacy-first: all data stays in the browser
- Prompt templates (Masks) for custom workflows
- Streaming responses and auto context compression
- Multi-language support

## Quick Start

1. Click the Deploy button below
2. Add your `OPENAI_API_KEY` (or compatible endpoint)
3. Done

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/tesquipt/ChatGPT-Next-Web)

## Local Development

```bash
# Install dependencies
pnpm install

# Copy env file and add your API key
cp .env.template .env

# Run
pnpm dev
```

## Maintainer

Maintained by [@tesquipt](https://github.com/tesquipt).  
Feel free to open issues or PRs for improvements.

## License

MIT
