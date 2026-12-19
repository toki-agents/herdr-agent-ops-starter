# herdr-agent-ops-starter

Starter templates for running multiple AI coding agents in parallel
from the terminal with Herdr, backed by a 24/7 home server.

I run this setup in production at home and publish the experiment
logs as I go. This repo is the free starter; the full playbook
(configs, routing tables, measurement and kill/keep rules) is sold
separately.

## What is inside

- Agent role templates (research / writer EN / writer JA / builder / analyst)
- Experiment registry format: views, clicks, conversions, revenue, hours spent, effective hourly rate
- Publishing checklist: fact check, affiliate disclosure (PR), link check, duplicate check, daily post cap
- Language rule used in my lab:
  - Internal agent communication: English
  - Public content: English first, Japanese edition derived
  - Ops reports to me (Discord): Japanese

## My setup (verified 2026-12-20)

- VM `toki-ops`: AlmaLinux 9.9, 4 cores, ~8 GB RAM, 125 GB disk, home LAN, 24/7, reachable via Tailscale only
- Herdr supervising Claude / Codex / Copilot agents in the terminal
- Local Phi-4-mini as a translation layer so all internal agent communication stays in English
- Miniflux (research feeds), Grafana + Postgres (measurement)
- Daily report to Discord: experiments, status, revenue total

## How I judge experiments

- Day 7 with zero response: retire
- Clicks but zero conversions: improve once
- Conversions: expand the winning angle into 3-5 variants
- Scale only after something sells. No mass posting.

## Roadmap

- [ ] $9 prompt pack for CLI multi-agent workflows
- [ ] $19 home-server AI ops kit
- [ ] $39 full playbook (translation layer + measurement + rules)

## 日本語版

日本語版READMEは `README.ja.md` を参照。
