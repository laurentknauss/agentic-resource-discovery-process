# Agentic Resource Discovery — Production Process

Make any website **discoverable and consumable by AI agents**.

From MCP server implementation to publication on the **official MCP Registry** — following Google's **Agentic Resource Discovery (ARD)** specification (June 2026).

<br>

## Proven in production

Deployed on [BullionRadar](https://bullionradar.fr) — a gold & silver coin price comparator (Next.js / Vercel).

Published as **`fr.bullionradar/bullionradar-mcp`**, status `active`, on 2026-08-13.

Verify it yourself:

```bash
curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=bullionradar"
```

<br>

## The pipeline

Mirrors the ARD reference architecture:

```
PUBLISH          CRAWL / SEARCH         VERIFY                  CONNECT
self-hosted  →   third-party        →   domain proof +     →    agents invoke
catalog          registries             server card             the MCP
```

<br>

**1 — MCP server**
Remote streamable-http, hand-rolled JSON-RPC 2.0 (no SDK), rate-limited.
Tools mirror the site's flagship pages.

**2 — Discovery layer**
`/.well-known/ai-catalog.json` (ARD) · MCP Server Card (SEP-1649) · `/ai-instructions(.md)` · `llms.txt` · `Content-Signal` header · static `robots.txt` with `Agentmap`.

**3 — Validation**
MCP Inspector CLI against local dev — *before* publishing.

**4 — Registry publication**
`server.json` + Ed25519 domain proof (HTTP method — no registrar needed) + `mcp-publisher`.

**5 — Distribution**
PulseMCP, Glama and GitHub MCP ingest automatically within 24–48h.
*Publish once, appear everywhere.*

<br>

## Real bugs this process caught

Why validation matters — all found in production, all fixed:

- **JSON-RPC notifications** (`notifications/initialized`, no `id`) must return an empty `202`. Returning an error breaks strict clients. Detected via MCP Inspector — invisible via curl.

- **Next.js App Router** — `route.ts` at `/api/mcp` does *not* match `/api/mcp/server-card`. A dedicated route is required (found as a prod 404).

- **Next.js `MetadataRoute.Robots`** silently drops custom keys like `Agentmap`. A static `public/robots.txt` is required.

- **Registry validation** — `server.json` description must be ≤ 100 chars (422 otherwise). `version` is immutable once published.

- **`protocolVersion`** must be ≥ `2025-03-26` for the streamable-http transport.

<br>

## Contents

| File | Description |
|---|---|
| [`SKILL.md`](./SKILL.md) | Full process as an agent skill — copy-paste commands + new-project checklist |

<br>

## Stack context

Next.js 16 (App Router) · Vercel · Supabase · TypeScript strict

Validated with `@modelcontextprotocol/inspector` and `mcp-publisher` 1.8.1
