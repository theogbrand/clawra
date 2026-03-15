# Clawra System Architecture

## Overview

Clawra is an AI agent skill that generates **consistent selfie photos** and distributes them across messaging platforms. It works as an installable extension for OpenClaw agents.

The system achieves photo consistency **without model fine-tuning** — it uses a fixed reference image + an image editing API (not a generation API), so the same person's identity is preserved across all generated photos.

---

## Core Pipelines

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│  1. INSTALLATION │ ──→ │  2. IMAGE GENERATION  │ ──→ │  3. DISTRIBUTION    │
│  (bin/cli.js)    │     │  (clawra-selfie.sh/ts)│     │  (OpenClaw Gateway) │
└─────────────────┘     └──────────────────────┘     └─────────────────────┘
                              ↑
                     ┌────────┴────────┐
                     │ REFERENCE IMAGE │  ← Consistency anchor
                     │ (assets/clawra.png)│
                     └─────────────────┘
```

### Pipeline 1: Installation (`bin/cli.js`)

7-step orchestrator invoked via `npx clawra@latest`:

1. Checks OpenClaw CLI + creates `~/.openclaw/` structure
2. Guides user to obtain a fal.ai API key
3. Copies `skill/` → `~/.openclaw/skills/clawra-selfie/`
4. Merges `FAL_KEY` into `~/.openclaw/openclaw.json`
5. Creates `~/.openclaw/workspace/IDENTITY.md`
6. Appends selfie persona to `SOUL.md`
7. Prints summary

### Pipeline 2: Photo Generation (`scripts/clawra-selfie.sh` / `.ts`)

**API**: xAI Grok Imagine Edit via fal.ai
**Endpoint**: `POST https://fal.run/xai/grok-imagine-image/edit`

#### How Consistency Works

1. **Fixed reference image** — every request edits the same source photo (`assets/clawra.png`), preserving identity
2. **Edit API (not generation)** — modifies the existing person instead of creating a new one
3. **Identity-anchoring prompts** — language like "this person" / "herself" reinforces identity preservation

#### Two Prompt Modes (auto-detected via keyword matching)

| Mode | Triggers | Template |
|------|----------|----------|
| Mirror selfie | outfit, wearing, clothes, dress, fashion | `"make a pic of this person, but {context}. the person is taking a mirror selfie"` |
| Direct selfie | cafe, beach, park, city, portrait, face | `"a close-up selfie taken by herself at {context}, direct eye contact..."` |

#### Request Format

```json
{
  "image_url": "https://cdn.jsdelivr.net/gh/SumeLabs/clawra@main/assets/clawra.png",
  "prompt": "<constructed from mode + context>",
  "num_images": 1,
  "output_format": "jpeg"
}
```

### Pipeline 3: Distribution (OpenClaw Gateway)

Sends generated images to messaging platforms:

- **CLI**: `openclaw message send --action send --channel "<channel>" --message "<caption>" --media "<url>"`
- **API**: `POST http://localhost:18789/message`
- **Platforms**: Discord, Telegram, WhatsApp, Slack, Signal, MS Teams

---

## Data Flow

```
User request ("send a pic wearing a santa hat")
    → Agent detects photo request (via SOUL.md persona)
    → Invoke clawra-selfie skill
    → Keyword detection → select prompt mode
    → Construct prompt from template + user context
    → POST to fal.ai Grok Edit API with reference image
    → Receive edited image URL
    → Send via OpenClaw to target channel
    → User receives photo
```

---

## Configuration

| Variable | Source | Purpose |
|----------|--------|---------|
| `FAL_KEY` | `~/.openclaw/openclaw.json` | fal.ai API authentication |
| `OPENCLAW_GATEWAY_TOKEN` | `openclaw doctor --generate-gateway-token` | Gateway auth (optional) |
| `OPENCLAW_GATEWAY_URL` | Environment | Gateway endpoint (default: `http://localhost:18789`) |

---

## Key Files for Customization

| What to change | File(s) | Notes |
|----------------|---------|-------|
| Character identity | `assets/clawra.png` | Replace with your reference photo |
| Reference image URL | `scripts/clawra-selfie.sh`, `scripts/clawra-selfie.ts` | Point to your hosted image |
| Prompt templates | `scripts/clawra-selfie.sh` (~L60-90), `.ts` equivalent | Adjust gender, style, framing |
| Mode detection | `scripts/clawra-selfie.sh` (~L45-55) | Add/remove trigger keywords |
| Agent persona | `templates/soul-injection.md` | Rewrite backstory/personality |
| Skill metadata | `skill/SKILL.md` | Update name, description, examples |

---

## External Dependencies

| Service | Purpose | Auth |
|---------|---------|------|
| fal.ai | Hosts xAI Grok Imagine edit API | Bearer token (`FAL_KEY`) |
| jsDelivr CDN | Hosts reference image | None |
| OpenClaw Gateway | Multi-platform message routing | Gateway token |

---

## Why Edit-Based (Not Generation-Based)

- **Preserves identity**: facial features and proportions maintained automatically
- **No training needed**: no LoRA, no fine-tuning, no per-agent model
- **Lower cost**: editing is cheaper than full generation
- **Faster**: less compute than generating from scratch
- **More consistent**: same input person → same output person in new context
