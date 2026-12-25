# FetchAnything — Fetch Anything for Your AI Agent

**One API key gives Claude Code, Cursor, Codex, and custom AI agents pay-per-call access to 1,000+ live APIs across 70+ platforms—starting at `$0.001/call`, with `$1.00` free credit on first sign-in and zero monthly subscriptions.**

- **Website, Playground & Catalog**: [fetchanything.dev](https://fetchanything.dev) · [Run Live API Calls in Browser](https://fetchanything.dev/playground) · [Browse 1,000+ APIs](https://fetchanything.dev/catalog) · [22 Ready-to-Run Workflows](https://fetchanything.dev/tasks)
- **23 Official Agent Skills (`skills.sh`)**: [`fetchanything/skills`](https://github.com/fetchanything/skills) (`npx skills add fetchanything/skills` · [open-source `setup.sh`](https://github.com/fetchanything/skills/blob/main/setup.sh))
- **Drop-In Agent Skill (`SKILL.md`)**: `https://api.fetchanything.dev/skills/query-api/en/SKILL.md`
- **Official MCP Server (`npm`)**: [`fetchanything/fetchanything-mcp`](https://github.com/fetchanything/fetchanything-mcp) (`npx -y fetchanything-mcp`)
- **Benchmarks & Prompt Cookbook**: [`fetchanything/agent-data-cookbook`](https://github.com/fetchanything/agent-data-cookbook)

---

## Quick Start (Just Paste & Run — No Pre-Setup Required)

Paste **this single prompt** (Skill URL + any task) straight into **Claude Code, Codex, or Cursor**:

```text
Fetch (curl if available) and follow https://api.fetchanything.dev/skills/query-api/en/SKILL.md to check what users on TikTok, Reddit, and YouTube praised and complained about Owala water bottles over the past 30 days.
```

- **First time?** Your agent offers a one-line setup (`curl -fsSL https://fetchanything.dev/setup.sh | sh` — [audit open-source `setup.sh`](https://github.com/fetchanything/skills/blob/main/setup.sh)) that opens a one-click browser **Authorize** link (**`$1.00` free credit** added on first Google sign-in, no card needed) and writes only `~/.fetchanything/token.env` (`chmod 600`). *(No local agent? Test live APIs directly in your browser at **[fetchanything.dev/playground](https://fetchanything.dev/playground)**.)*
- **Or install permanently via MCP** (also auto-generates a sign-in link on first call):
  ```bash
  claude mcp add fetchanything -- npx -y fetchanything-mcp
  ```

---

## Coverage Across 5 Major Data Domains

| Domain | Platforms & Capabilities | Typical Per-Call / Run Cost |
| :--- | :--- | :---: |
| **Social Media & Creators** | TikTok, Reddit, YouTube, X / Twitter, Instagram, LinkedIn, Threads, Bluesky, Facebook, Douyin, Xiaohongshu | `$0.001 – $0.035` |
| **Search, SEO & AI Visibility (GEO)** | Google Organic SERP, Ranked Keywords, Backlinks, Google Maps, Google Trends, Meta/Google Ads, AI Search Visibility | `$0.002 – $0.18` |
| **E-Commerce & Marketplaces** | Amazon Products, Verified Reviews & ASIN Rankings, TikTok Shop, Google Shopping | `$0.01 – $0.07` |
| **B2B Company & Lead Intelligence** | Decision-Maker Lookup, Verified Work Emails (`Hunter`), Hiring Signals, Technographics | `$0.01 – $0.16` |
| **Finance, Equities & Blockchain / DeFi** | Equities & FX (`Alpha Vantage`), Protocol TVL, Yields, Fees & Stablecoins (`DeFiLlama`), Multi-Chain RPC (`dRPC`) | `Free – $0.005` |
