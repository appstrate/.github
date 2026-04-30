<h1 align="center">Appstrate</h1>

<p align="center">
  <strong>The open‑source agent runtime platform.</strong><br/>
  Agentic runtimes that are <em>sovereign</em>, <em>sandboxed</em>, and <em>multi-tenant</em>.
</p>

<p align="center">
  <a href="https://appstrate.com">Website</a> ·
  <a href="https://github.com/appstrate/appstrate">Platform</a> ·
  <a href="https://github.com/appstrate/afps-spec">AFPS Spec</a> ·
  <a href="https://discord.gg/5Js2CKWNnh">Discord</a>
</p>

<p align="center">
  <a href="https://github.com/appstrate/appstrate/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License: Apache-2.0"/></a>
  <a href="https://github.com/appstrate/appstrate"><img src="https://img.shields.io/github/stars/appstrate/appstrate?style=social" alt="GitHub stars"/></a>
  <a href="https://discord.gg/5Js2CKWNnh"><img src="https://img.shields.io/discord/1492939551495426169?logo=discord&logoColor=white&label=community&color=5865F2" alt="Discord"/></a>
</p>

---

## What is Appstrate?

Appstrate runs autonomous AI agents in isolated Docker containers. Connect external services (Gmail, ClickUp, Stripe…), declare an agent with a goal, and let it run to completion — on demand, on a cron, or via webhook. Credentials never reach the agent: a sidecar proxy injects them at call time.

```sh
curl -fsSL https://get.appstrate.dev | bash
```

Zero-install via Bun, scales up to PostgreSQL + Redis + S3 + Docker when you need it. Self-hosted or cloud.

## What you get

| | |
|---|---|
| **Headless API** | 258 OpenAPI 3.1 endpoints, RFC 9457 errors, dated versioning (`Appstrate-Version`), idempotency keys, SSE realtime — designed to be driven from coding agents and your own apps. |
| **Sandboxed execution** | Each run spawns a fresh Docker container. A sidecar proxy injects OAuth/API credentials at call time — the agent never sees raw secrets. |
| **Progressive infra** | Tier 0 (Bun + PGlite, runs on a Raspberry Pi) → Tier 3 (PostgreSQL + Redis + S3 + Docker). Same code path, same install, scales with you. |
| **Portable packages** | [AFPS](https://github.com/appstrate/afps-spec) — open spec for agents, skills, tools, and providers. Signed bundles (Ed25519), conformance levels L1–L4, semver + dist-tags. |
| **Pluggable auth** | OAuth2/PKCE, OAuth 1.0a, API key, basic, custom multi-field credentials. Built-in OIDC provider for embedding apps, multi-tenant orgs, applications, end-users, API keys. |
| **Run anywhere it runs** | Self-host with one curl, embed via [`@appstrate/cli`](https://github.com/appstrate/appstrate/tree/main/apps/cli), trigger from CI with the [GitHub Action](https://github.com/appstrate/github-action), schedule via cron (BullMQ), notify via Standard Webhooks. |

## Repositories

| Repo | What it is |
|---|---|
| [**appstrate**](https://github.com/appstrate/appstrate) | The platform — Hono API + React SPA, 258 OpenAPI endpoints, progressive infra (Tier 0–3) |
| [**afps-spec**](https://github.com/appstrate/afps-spec) | **AFPS** — open spec for portable agents, skills, tools, and providers (CC‑BY‑4.0) |
| [**skills**](https://github.com/appstrate/skills) | First-party Agent Skills + curated community hub |
| [**github-action**](https://github.com/appstrate/github-action) | Run Appstrate agents on GitHub PRs (annotations, check runs, comments) |

## Get involved

- **Use it** → [appstrate.com](https://appstrate.com) · [Self-hosting guide](https://github.com/appstrate/appstrate#self-hosting)
- **Contribute** → [Contributing guide](https://github.com/appstrate/appstrate/blob/main/CONTRIBUTING.md) · [Good first issues](https://github.com/appstrate/appstrate/issues?q=is%3Aopen+label%3A%22good+first+issue%22)
- **Discuss** → [Discord](https://discord.gg/5Js2CKWNnh)

<p align="center"><sub>🌱 Sovereign by design · Apache 2.0</sub></p>
