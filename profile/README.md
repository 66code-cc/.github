# 66code · Open-Source Developer Tools / 开源开发者工具

We build zero-dependency, provider-agnostic open-source tools and minimal runnable examples for developers working with **OpenAI-compatible** and **Anthropic-native** AI gateways — and maintain [66code.cc](https://66code.cc/?utm_source=github&utm_medium=org_profile&utm_campaign=oss_base&utm_content=org_readme).

> **中文简介**：我们维护面向 **OpenAI 兼容**与 **Anthropic 原生** AI 网关的零依赖开源工具与最小可跑接入示例（全部 MIT 协议，替换 `base_url` 即可用于官方 API、自建 New API / Sub2API 或 [66code.cc](https://66code.cc/?utm_source=github&utm_medium=org_profile&utm_campaign=oss_base&utm_content=org_readme_zh)）。

---

## Open-Source Projects (MIT) / 开源项目矩阵

| Repository / 仓库 | English Summary | 中文简介 | Stack |
|---|---|---|---|
| [`66code-examples`](https://github.com/66code-cc/66code-examples) ([中文](https://github.com/66code-cc/66code-examples/blob/main/README.zh-CN.md)) | Zero-dep cURL, Python (streaming), Node.js & image examples plus **Claude Code, Codex, Cursor, Cline & Cherry Studio** configs for GPT-6.3 Astra, Claude Fable 5.2, Gemini 4 & Nano Banana 3 | GPT-6.3 Astra / Claude Fable 5.2 / Gemini 4 / 生图零依赖代码与主流客户端接入速查 | cURL / Python / Node 18+ |
| [`mcp-openai-image`](https://github.com/66code-cc/mcp-openai-image) ([中文](https://github.com/66code-cc/mcp-openai-image/blob/main/README.zh-CN.md)) | Native image generation, masked editing, and concurrent A/B batch variants inside **Claude Code, Cursor, Cline, Windsurf & Cherry Studio** via MCP | IDE 内原生文生图、蒙版改图与并发批量 A/B 出图 MCP 服务 | Node 20+ (0 deps) |
| [`ComfyUI-OpenAI-Image-Relay`](https://github.com/66code-cc/ComfyUI-OpenAI-Image-Relay) ([中文](https://github.com/66code-cc/ComfyUI-OpenAI-Image-Relay/blob/main/README.zh-CN.md)) | Universal ComfyUI custom nodes for `/v1/images/generations` & `/v1/images/edits` with mask alpha mapping, batch tensors, and `OPENAI_API_KEY` env-var safety | 通用 ComfyUI OpenAI 兼容生图与蒙版改图自定义节点 | Python / ComfyUI |
| [`llm-downgrade-check`](https://github.com/66code-cc/llm-downgrade-check) ([中文](https://github.com/66code-cc/llm-downgrade-check/blob/main/README.zh-CN.md)) | Deterministic CLI (6 BIG-Bench Hard + 2 shep items at `temperature=0`) to check OpenAI & Anthropic relays for model swaps or fidelity drift, with `--compare-url` diffs | 8 题确定性中转站降智/偷换命令行自测工具，支持双站并排对比 | Node 20+ (0 deps) |

---

## Verifiable Transparency (No Login Required) / 公开透明数据

Instead of marketing claims, our gateway exposes raw operational JSON publicly (observed 2026-12-12):

- **Public Pricing JSON / 公开价目**：`GET https://api.66code.cc/api/v1/pricing/models` (149 live models including `gpt-6.3-astra` / `claude-fable-5-2` / `gemini-4-neon` / `nano-banana-3` at ¥0.12/image and 7 exact 1K `gpt-image-*-lite` SKUs at ¥0.005/image; ¥0.80 signup trial credit)
- **Public Channel Health Monitor / 实时探活**：`GET https://api.66code.cc/api/v1/model-plaza/channel-status` (32 monitored channel groups with live status & latency)
- **In-Browser Fidelity Self-Test / 在线基准自测**：[www.66code.cc/intelligence](https://www.66code.cc/intelligence?utm_source=github&utm_medium=org_profile&utm_campaign=oss_base&utm_content=intelligence)

---

## Live Benchmarks, Setup Guides & Error Playbooks (`66code.cc`)

- **Global English Developer Hub**: [66code.cc/en/developer-guide.html](https://66code.cc/en/developer-guide.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo)
- **Dec 2026 11-Model Blind Benchmark**: [GPT-6.3 Astra vs Claude Opus 5.5, Fable 5.2 & Grok 4.7](https://66code.cc/en/gpt-6-3-astra-vs-claude-opus-5-5.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo) ([中文完整版](https://66code.cc/compare/gpt-6-3-astra-vs-claude-fable-5-2.html))
- **Gateway Comparison**: [66code vs OpenRouter (2026)](https://66code.cc/en/vs-openrouter.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo)
- **Coding Agents Setup**: [Claude Code, Codex CLI & Aider](https://66code.cc/en/claude-code-codex-cli-setup.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo) · [Cline & Roo Code Plan/Act](https://66code.cc/en/integrations/cline-roo-code.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo) · [LiteLLM Proxy](https://66code.cc/en/integrations/litellm-proxy.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo) · [n8n Automation](https://66code.cc/en/integrations/n8n-ai-automation.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo)
- **Image & Video APIs**: [Seedream 5.5 vs Nano Banana 3 vs Grok Imagine 2.0 vs GPT-Image 2.6](https://66code.cc/en/seedream-5-5-vs-nano-banana-3-vs-gpt-image-2-6.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo) · [Grok 4.7 Pricing](https://66code.cc/en/grok-4-7-api-pricing.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo) · [Video API Pricing](https://66code.cc/en/video-generation-api-pricing.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo)
- **Troubleshooting Playbooks**: [Fix Claude Code 404 / 401 / 429](https://66code.cc/en/troubleshooting/claude-code-404-rate-limit-fix.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo) · [Fix Gemini 4 / AI Studio 429](https://66code.cc/en/troubleshooting/gemini-429-rate-limit-fix.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo) · [Fix Fake Checkerboard PNG Transparency](https://66code.cc/en/troubleshooting/gpt-image-transparent-background-fix.html?utm_source=github&utm_medium=org_profile&utm_campaign=oss_seo)

> **Region & Compliance Notice / 地区合规说明**：Gateway service availability follows upstream provider supported regions (mainland China is not on the supported region list). All open-source repositories above are MIT-licensed and provider-agnostic.
