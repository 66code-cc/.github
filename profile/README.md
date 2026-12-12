# 66code · Open-Source Developer Tools

We build zero-dependency, provider-agnostic open-source tools and minimal runnable examples for developers working with **OpenAI-compatible** and **Anthropic-native** AI gateways — and maintain [66code.cc](https://66code.cc/?utm_source=github&utm_medium=org_profile&utm_campaign=oss_base&utm_content=org_readme).

Every tool below works with official OpenAI/Anthropic endpoints, self-hosted New API / Sub2API, or any compatible gateway by swapping `base_url`.

---

## Open-Source Projects (MIT)

| Repository | What it does | Stack |
|---|---|---|
| [`66code-examples`](https://github.com/66code-cc/66code-examples) | Minimal zero-dep cURL, Python (including SSE streaming), Node.js & image generation examples plus **Claude Code, Codex, Cursor, Cline & Cherry Studio** configs for GPT-6.3 Astra, Claude Fable 5.2, Gemini 4 & Nano Banana 3 | cURL / Python / Node 18+ |
| [`mcp-openai-image`](https://github.com/66code-cc/mcp-openai-image) | Native image generation, masked editing, and concurrent A/B batch variants inside **Claude Code, Cursor, Cline, Windsurf & Cherry Studio** via MCP | Node 20+ (0 deps) |
| [`ComfyUI-OpenAI-Image-Relay`](https://github.com/66code-cc/ComfyUI-OpenAI-Image-Relay) | Universal ComfyUI custom nodes for `/v1/images/generations` & `/v1/images/edits` with mask alpha mapping, batch tensors, and `OPENAI_API_KEY` env-var safety | Python / ComfyUI |
| [`llm-downgrade-check`](https://github.com/66code-cc/llm-downgrade-check) | Deterministic CLI (6 BIG-Bench Hard + 2 shep items at `temperature=0`) to check OpenAI & Anthropic relays for model swaps or fidelity drift, with side-by-side `--compare-url` diffs | Node 20+ (0 deps) |

---

## Verifiable Transparency (No Login Required)

Instead of marketing claims, our gateway exposes raw operational JSON publicly (observed 2026-12-12):

- **Public Pricing JSON**: `GET https://api.66code.cc/api/v1/pricing/models` (149 live models including `gpt-6.3-astra` / `claude-fable-5-2` / `gemini-4-neon` / `nano-banana-3` at ¥0.12/image and 7 exact 1K `gpt-image-*-lite` SKUs at ¥0.005/image; ¥0.80 signup trial credit)
- **Public Channel Health Monitor**: `GET https://api.66code.cc/api/v1/model-plaza/channel-status` (32 monitored channel groups with live status & latency)
- **In-Browser Fidelity Self-Test**: [www.66code.cc/intelligence](https://www.66code.cc/intelligence?utm_source=github&utm_medium=org_profile&utm_campaign=oss_base&utm_content=intelligence)

> **Region & Compliance Notice**: Gateway service availability follows upstream provider supported regions (mainland China is not on the supported region list). All open-source repositories above are MIT-licensed and provider-agnostic.
