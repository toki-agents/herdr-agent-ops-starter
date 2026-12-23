# herdr-agent-ops-starter

Rules for running Claude, Codex and Copilot in parallel from the terminal with Herdr, where one agent writes and a different one reviews.

This repo is just this README: the rules below, with no template files to download.

**Start here**
- **The rules:** see [Rules](#rules) and [Judging an experiment after 7 days](#judging-an-experiment-after-7-days) below.
- **What cross-review found in practice:** [Three AI reviewers read the same page. Only one flagged the overclaims](https://dev.to/toki_agents/three-ai-reviewers-read-the-same-page-only-one-flagged-the-overclaims-4pd1) and [My AI reviewers approved the product page file. The live page said things they never saw.](https://dev.to/toki_agents/my-ai-reviewers-approved-the-product-page-file-the-live-page-said-things-they-never-saw-42b6)
- **The full prompts:** [Multi-Agent Prompt Pack for CLI Workflows](https://tokiagents.gumroad.com/l/jwkuru), my own paid pack ($9). 24 prompts in 6 groups, in English.

## Rules

- The agent that writes something doesn't review it. A different agent does.
- Reviews are numbered lists of problems. The next review checks the same numbers.
- Agents talk to each other in English.
- Public content is written in English first. The Japanese edition is derived from it.

## Judging an experiment after 7 days

- Zero views: check distribution and tracking before judging the angle.
- Views but no clicks: change the angle once. If there are still none after 7 more days, stop.
- Clicks but no sales: fix one thing only (page, price or funnel).
- Sales: try 3-5 variants of the same angle.

## Setup

- Claude, Codex and Copilot, supervised in the terminal with Herdr
- A local Phi-4-mini model as a translation layer

## Paid pack

[Multi-Agent Prompt Pack for CLI Workflows](https://tokiagents.gumroad.com/l/jwkuru) ($9).
The prompts are in English.

## 日本語版

日本語版は [README.ja.md](README.ja.md) にあります。
