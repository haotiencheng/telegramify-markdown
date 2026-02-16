# Markdown to Telegram Converter

**Convert standard Markdown into Telegram-compatible MarkdownV2 format** — a free, open-source API and web tool that handles all the painful escaping and formatting automatically.

> Try it live: **[md2tg.projectstain.dev](https://md2tg.projectstain.dev)**

## Why Use a Markdown to Telegram Converter?

Telegram's [MarkdownV2 parse mode](https://core.telegram.org/bots/api#markdownv2-style) requires escaping dozens of special characters (`_`, `*`, `[`, `]`, `(`, `)`, `~`, `` ` ``, `>`, `#`, `+`, `-`, `=`, `|`, `{`, `}`, `.`, `!`). Getting it wrong means broken formatting or API errors. This tool handles it for you.

**Common problems this solves:**

- Telegram bot messages breaking due to unescaped special characters
- `parse_mode: "MarkdownV2"` throwing errors on valid-looking Markdown
- LLM/ChatGPT output (bold, code blocks, links) not rendering in Telegram bots
- Manually escaping every `.`, `!`, `-` in Telegram messages
- Converting AI-generated Markdown responses for Telegram delivery

## Features

- **Automatic special character escaping** — no manual `\` escaping needed
- **Full MarkdownV2 support** — bold, italic, underline, strikethrough, spoiler, code blocks, inline code, links, blockquotes
- **Code block formatting** — syntax-highlighted code blocks convert cleanly
- **Nested formatting** — handles complex nested bold/italic/underline combinations
- **Link handling** — inline links, auto-links, and reference links all supported
- **List conversion** — ordered and unordered lists formatted for Telegram
- **Heading conversion** — Markdown headings adapted for Telegram display
- **Fast API** — hosted on Cloudflare Workers for global low-latency responses
- **CORS-enabled** — call directly from browser-based frontends

## Live Web Tool

Use the **[Markdown to Telegram Converter](https://md2tg.projectstain.dev)** web app to paste Markdown and instantly get Telegram-formatted text. No signup, no installation required.

## API Usage

Send a `POST` request with your Markdown content and receive Telegram MarkdownV2 text back.

### Endpoint

```
POST https://telegramify-markdown.<your-worker>.workers.dev
```

### Request

```bash
curl -X POST https://telegramify-markdown.<your-worker>.workers.dev \
  -H "Content-Type: application/json" \
  -d '{"markdown": "**Hello** _world_! Check out [this link](https://example.com)."}'
```

### Response

```json
{
  "success": true,
  "data": {
    "telegram_text": "*Hello* _world_\\! Check out [this link](https://example\\.com)\\."
  }
}
```

### Error Handling

| Status | Meaning |
|--------|---------|
| `200` | Conversion successful |
| `400` | Invalid JSON or missing `markdown` field |
| `405` | Method not allowed (use POST) |
| `403` | Origin not allowed (CORS) |

## Self-Hosting (Deploy Your Own)

This project runs on [Cloudflare Workers](https://workers.cloudflare.com/) — deploy your own instance in under a minute.

### Prerequisites

- Node.js 18+
- A [Cloudflare account](https://dash.cloudflare.com/sign-up) (free tier works)

### Setup

```bash
# Clone the repository
git clone https://github.com/haotiencheng/telegramify-markdown.git
cd telegramify-markdown

# Install dependencies
npm install

# Run locally
npm run dev

# Deploy to Cloudflare Workers
npm run deploy
```

### CORS Configuration

Edit `src/worker.js` to add your frontend domain to the allowed origins:

```javascript
const allowedOrigins = [
  'https://your-frontend.example.com',
  'http://localhost:3000',
];
```

## Use Cases

### Telegram Bot Development

Building a Telegram bot with [Telegraf](https://telegraf.js.org/), [grammY](https://grammy.dev/), or [node-telegram-bot-api](https://github.com/yagop/node-telegram-bot-api)? Send Markdown from any source and convert it to Telegram's MarkdownV2 format before passing it to `sendMessage` with `parse_mode: "MarkdownV2"`.

### LLM & ChatGPT Integration

Pipe AI-generated Markdown responses (from OpenAI, Anthropic, or any LLM) through this converter before sending them to Telegram. No more broken formatting when your AI bot replies with code blocks, bold text, or links.

### Content Management

Automate Telegram channel posts from Markdown content — blog posts, changelogs, documentation updates — with correct formatting every time.

### Markdown Preview for Telegram

Paste your Markdown into the [web tool](https://md2tg.projectstain.dev) to preview exactly how it will look in Telegram before sending it through your bot.

## How It Works

This project wraps the [`telegramify-markdown`](https://www.npmjs.com/package/telegramify-markdown) library (built on the [Unified](https://unifiedjs.com/) / [Remark](https://remark.js.org/) ecosystem) in a serverless Cloudflare Worker. The conversion pipeline:

1. **Parse** — Markdown is parsed into an AST (Abstract Syntax Tree) using Remark
2. **Transform** — The AST is transformed to handle Telegram-specific formatting rules
3. **Serialize** — The modified AST is serialized into Telegram MarkdownV2 text with proper escaping

## Comparison with Other Approaches

| Approach | Escaping | Code Blocks | Nested Formatting | Hosted API |
|----------|----------|-------------|-------------------|------------|
| **This tool** | Automatic | Yes | Yes | Yes |
| Manual escaping | DIY | Error-prone | Very difficult | No |
| Regex-based | Partial | Fragile | No | No |
| `telegram-format` | Builder-based | Yes | Limited | No |

## Tech Stack

- **Runtime:** [Cloudflare Workers](https://workers.cloudflare.com/)
- **Converter:** [`telegramify-markdown`](https://www.npmjs.com/package/telegramify-markdown)
- **Parser:** [Remark](https://remark.js.org/) (Unified ecosystem)
- **Language:** JavaScript (ES Modules)

## Related Keywords

Markdown to Telegram converter, Telegram MarkdownV2 formatter, escape special characters Telegram, Telegram Bot API formatting, convert Markdown to Telegram, Telegram message formatting tool, parse_mode MarkdownV2, Telegram bot Markdown parser, md2tg, telegramify, ChatGPT Telegram formatting, LLM Telegram bot, Telegram code block formatting, Telegram inline link converter, Telegram bold italic converter.

## License

MIT

## Links

- [Live Web Tool](https://md2tg.projectstain.dev)
- [Telegram Bot API — Formatting](https://core.telegram.org/bots/api#formatting-options)
- [telegramify-markdown on npm](https://www.npmjs.com/package/telegramify-markdown)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
