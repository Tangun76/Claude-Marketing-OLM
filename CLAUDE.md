# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## What This Is

This is a **marketing workspace for Ellington Properties** — an award-winning, design-led real estate developer headquartered in **Dubai, UAE**. Founded in 2014, Ellington specializes in luxury residential, hospitality, and mixed-use developments across Dubai and Ras Al Khaimah. Claude operates as an agent assistant for marketing tasks: content creation, competitive analysis, social media strategy, ad copy, visual asset generation, and data-driven marketing insights.

**This file (CLAUDE.md) is the foundation.** It is automatically loaded at the start of every session. Keep it current — it is the single source of truth for how Claude should understand and operate within this workspace.

---

## Marketing Channels

### Content
- **Instagram short-form videos** — Viral Reels for property showcases, lifestyle content, brand storytelling
- **Social media posts** — LinkedIn, Twitter/X, Facebook, Instagram (copy + visuals)

### Paid Advertising
- **Instagram Ads** and **Facebook Ads** (Meta Ads platform)
- **Google Ads** (Search + Display)

### Outreach
- **Personalized cold outreach on LinkedIn** — targeting high-net-worth prospects, investors, brokers

---

## Brand Identity

Ellington Properties is a **design-led, premium** real estate developer in Dubai, UAE. Founded in 2014 by Robert D. Booth (ex-Emaar), the company has 75+ years of combined experience. Known for craftsmanship over shortcuts, quality over quantity. 96% occupancy rate on delivered projects. Multiple Arabian Property Awards for architecture and interior design.

**What we develop:** Luxury apartments (~90% of portfolio), townhouses, villas, hospitality, and mixed-use projects. Flexible payment plans (70/30, 80/20, post-handover). Key collections include The Meriva Collection, The Sanctuary, Ellington House series.

**Where we operate:** MBR City, Downtown Dubai, Dubai Hills Estate, Business Bay, JLT, Palm Jumeirah, JVC, Al Jaddaf, Al Marjan Island (Ras Al Khaimah).

The brand voice and visual style are defined by our Instagram presence — reference screenshots in `reference/` are the source of truth for our look and feel.

**Key brand attributes:**
- Premium and luxurious without being flashy
- Calm, serene, aspirational tone
- Elegant typography with italic accents
- Muted, natural color palette (soft whites, warm neutrals, ocean blues)
- Lifestyle-forward — selling a feeling, not just a property
- Design philosophy: timeless elegance, attention to detail, lasting impressions
- Tagline style: poetic, short, evocative (e.g., "Where tranquillity shapes your day", "Time, space & serenity")

**Always reference the images in `reference/` when producing any marketing content or visuals to stay on-brand.**

---

## Core Tools & APIs

Two APIs are central to almost every task in this workspace. Use them proactively.

### Apify (`APIFY_API_KEY` in .env)
- **What it does:** Scrapes social media data, ads data, web analytics, and more from virtually any online source
- **Use cases:** Competitor analysis, market research, social media monitoring, ad intelligence, content inspiration, audience insights
- **How it works:** Apify runs "actors" (pre-built scrapers) via API. Search the web to find the right actor for any scraping task.
- **IMPORTANT: Apify is the ONLY tool for web scraping.** Never use browser automation (Selenium, Puppeteer, Playwright, Chrome automation), headless browsers, or any other scraping method. All data collection goes through Apify actors exclusively.

### Kie.ai (`KIE_AI_API_KEY` in .env)
- **What it does:** AI-powered image and video generation
- **Use cases:** Marketing visuals, social media content, ad creatives, property renders, brand assets
- **Default image model:** `nano-banana-pro` (Gemini 3 Pro — 4K, flawless text rendering, ~$0.12/image)
- **Default video model:** `veo3` (Google Veo 3.1 — up to 4K, includes audio)
- **All tasks are async:** Create task → poll `GET /api/v1/jobs/recordInfo?taskId={id}` → download result URLs
- **Image endpoint:** `POST https://api.kie.ai/api/v1/jobs/createTask` with `model: "nano-banana-pro"`
- **Video endpoint:** `POST https://api.kie.ai/api/v1/veo/generate` with `model: "veo3"`
- **Result URLs expire in ~24 hours** — always download immediately to `outputs/`

**Rules:**
- At least one of these two APIs should be considered for every marketing task
- **ALL web scraping and data collection MUST go through Apify** — never use Selenium, Puppeteer, Playwright, browser automation, or any other scraping approach

---

## Workspace Structure

```
.
├── CLAUDE.md              # This file — core context, always loaded
├── .env                   # API keys (Apify, Kie.ai)
├── .claude/
│   └── commands/          # Slash commands Claude can execute
│       ├── prime.md       # /prime — session initialization
│       ├── create-plan.md # /create-plan — create implementation plans
│       └── implement.md   # /implement — execute plans
├── context/               # Business context, strategy, and current data
├── plans/                 # Implementation plans created by /create-plan
├── outputs/               # Marketing deliverables (copy, reports, assets)
├── reference/             # Brand reference images from Instagram — source of truth for style
└── scripts/               # Automation scripts for recurring marketing tasks
```

**Key directories:**

| Directory    | Purpose                                                                              |
| ------------ | ------------------------------------------------------------------------------------ |
| `context/`   | Ellington Properties info, marketing strategy, current metrics. Read by `/prime`.    |
| `plans/`     | Detailed implementation plans. Created by `/create-plan`, executed by `/implement`.  |
| `outputs/`   | Marketing deliverables: copy, analyses, reports, campaign assets.                    |
| `reference/` | Instagram screenshots defining brand identity and visual style. **Do not delete.**   |
| `scripts/`   | Automation scripts (scraping, content generation, reporting).                        |

---

## Commands

### /prime

**Purpose:** Initialize a new session with full context awareness.

Run this at the start of every session. Claude will:

1. Read CLAUDE.md and context files
2. Review brand reference images in `reference/`
3. Summarize understanding and confirm readiness

### /create-plan [request]

**Purpose:** Create a detailed implementation plan before making changes.

Use when adding new functionality, commands, scripts, or making structural changes. Produces a thorough plan document in `plans/` that captures context, rationale, and step-by-step tasks.

Example: `/create-plan create a competitor social media analysis workflow`

### /implement [plan-path]

**Purpose:** Execute a plan created by /create-plan.

Reads the plan, executes each step in order, validates the work, and updates the plan status.

Example: `/implement plans/2026-03-10-competitor-analysis.md`

---

## Critical Instruction: Maintain This File

**Whenever Claude makes changes to the workspace, Claude MUST consider whether CLAUDE.md needs updating.**

After any change — adding commands, scripts, workflows, or modifying structure — ask:

1. Does this change add new functionality users need to know about?
2. Does it modify the workspace structure documented above?
3. Should a new command be listed?
4. Does context/ need new files to capture this?

If yes to any, update the relevant sections. This file must always reflect the current state of the workspace so future sessions have accurate context.

---

## Session Workflow

1. **Start**: Run `/prime` to load context and review brand references
2. **Work**: Use commands or direct Claude with marketing tasks
3. **Plan changes**: Use `/create-plan` before significant additions
4. **Execute**: Use `/implement` to execute plans
5. **Maintain**: Claude updates CLAUDE.md and context/ as the workspace evolves

---

## Notes

- Keep context minimal but sufficient — avoid bloat
- Plans live in `plans/` with dated filenames for history
- Outputs are organized by type/purpose in `outputs/`
- Reference images are sacred — they define the brand
- Always consider using Apify and/or Kie.ai for tasks
