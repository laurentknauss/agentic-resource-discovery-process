---
name: agentic-discoverability
description: "End-to-end pipeline to make a site/project discoverable and consumable by AI agents: MCP server (streamable-http), ARD catalog (.well-known/ai-catalog.json), MCP Server Card, ai-instructions, llms.txt, Content-Signal, robots Agentmap, MCP Inspector validation, then publication to the official modelcontextprotocol.io registry (server.json + HTTP/DNS domain proof + mcp-publisher). Production-validated on BullionRadar (2026-08-13). Use when: 'make my site visible to AI agents', 'publish my MCP to the registry', 'ARD', 'ai-catalog', 'agent discoverability', 'MCP server card', 'mcp-publisher'."
---

# Agentic Discoverability — MCP + ARD + Official Registry Pipeline

> Workflow validated end-to-end on BullionRadar (Vercel/Next.js, 2026-08-13): `fr.bullionradar/bullionradar-mcp` active on registry.modelcontextprotocol.io.

<br>

## Overview (Google ARD infographic, June 2026)

```
PUBLISH (self-hosted catalog, no signup) → CRAWL/SEARCH (third-party registries)
→ VERIFY (domain proof + server card) → CONNECT (agents invoke the MCP)
```

<br>

## Step 1 — Remote MCP server (if not already built)

- Next.js route `src/app/api/mcp/route.ts`, nodejs runtime, **hand-rolled JSON-RPC 2.0** (no SDK needed).
- `initialize` / `tools/list` / `tools/call`; rate limit (e.g. 30 req/min/IP, in-memory); `export const runtime = "nodejs"`.
- **Protocol pitfall**: notifications without `id` (`notifications/initialized`) → **return empty 202**, NEVER an error. Without this, strict clients (Claude, MCP Inspector) fail to connect:

  ```ts
  if (id === undefined || id === null) return new NextResponse(null, { status: 202 });
  ```

- **App Router pitfall**: `route.ts` at `/api/mcp` does NOT match `/api/mcp/server-card` → create a dedicated `src/app/api/mcp/server-card/route.ts`.
- `protocolVersion: "2025-06-18"` minimum for streamable-http (not 2024-11-05 — SSE era).
- Expose data **exhaustively** (the local data model is always richer than expected: specs, history, highlights…). The MCP is the machine mirror of the site's flagship pages (e.g. a `compare_coins` tool mirroring a client-side comparison page that agents cannot see).

<br>

## Step 2 — Discovery layer (publish layer — all static files / simple routes)

| File | Role |
|---|---|
| `public/.well-known/ai-catalog.json` | ARD catalog: entries (website, llms.txt, ai-instructions, skills, MCP with `type: application/mcp-server+json`, capabilities, representativeQueries) |
| `public/.well-known/mcp/server-card.json` + `/api/mcp/server-card` route | Server Card (Content-Type `application/mcp-server-card+json`) — keep mirrors in sync |
| `/ai-instructions` (HTML page) + `/ai-instructions.md` (text/markdown route) | Agent instructions: identity, exact citation rules, machine entry points, facts not to invent |
| `public/llms.txt` | Add an "AI Agents" section listing the endpoints |
| `next.config.ts` headers | `Content-Signal: ai-train=yes, search=yes, ai-input=yes` on `/:path*` |
| robots | **Next.js pitfall**: `MetadataRoute.Robots` silently drops custom keys (`Agentmap`) → use a STATIC `public/robots.txt` with `Agentmap: <ai-catalog url>` + `Allow: /api/mcp/server-card` BEFORE `Disallow: /api/` |

Also: verify web slugs ↔ MCP slugs consistency and document any differences.

<br>

## Step 3 — Validation BEFORE publishing (mandatory)

```bash
pnpm dev &   # test the NEW code locally, not prod
npx -y @modelcontextprotocol/inspector --cli http://localhost:3000/api/mcp \
  --transport http --method tools/list
# then tools/call for every tool with real user-style examples
```

The Inspector reveals protocol errors that curl cannot see (cf. the 202 notification bug).

<br>

## Step 4 — Publication to the official registry (the holy grail)

**Publish once, appear everywhere**: PulseMCP, Glama, GitHub MCP ingest automatically within 24–48h. Smithery optional (managed-hosting model).

1. `server.json` at repo root — **⚠️ `description` ≤ 100 chars** (registry validation, 422 otherwise); `version` is **immutable** once published (bump semver for any change); `name` must match the auth namespace (`fr.example/*` = reversed domain).

2. Domain proof — **HTTP method preferred** (no registrar trip):

   ```bash
   mkdir -p ~/.mcp-registry && chmod 700 ~/.mcp-registry
   openssl genpkey -algorithm Ed25519 -out ~/.mcp-registry/<project>-key.pem && chmod 600 <file>
   PUBLIC_KEY="$(openssl pkey -in <key> -pubout -outform DER | tail -c 32 | base64)"
   echo "v=MCPv1; k=ed25519; p=${PUBLIC_KEY}" > public/.well-known/mcp-registry-auth
   ```

   Commit + push → wait until `https://<domain>/.well-known/mcp-registry-auth` returns 200 (CI + deploy: a few minutes).

3. Publish:

   ```bash
   curl -sL "https://github.com/modelcontextprotocol/registry/releases/latest/download/mcp-publisher_linux_amd64.tar.gz" | tar xz -C /tmp && mv /tmp/mcp-publisher ~/.local/bin/
   PRIVATE_KEY="$(openssl pkey -in <key> -noout -text | grep -A3 'priv:' | tail -n +2 | tr -d ' :\n')"
   mcp-publisher login http --domain <domain> --private-key "${PRIVATE_KEY}"
   mcp-publisher publish
   ```

4. Verify:

   ```bash
   curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=<name>" | python3 -m json.tool
   # → "status": "active"
   ```

**Private key**: NEVER in the repo (`~/.mcp-registry/`, chmod 600). If lost → regenerate the pair, update `mcp-registry-auth`, re-login. DNS fallback if HTTP is impossible: TXT record `v=MCPv1; k=ed25519; p=<pub>` then `mcp-publisher login dns`.

<br>

## Step 5 — Post-publication

- Real prod test of the tools (curl JSON-RPC).
- Within 24–48h: check appearance on pulsemcp.com / glama.ai.
- Usage monitoring: `GET /api/mcp?stats` endpoint (in-memory counters).

<br>

## Copy-paste checklist for a new project

```
[ ] MCP route + exhaustive tools (real project data)
[ ] Notifications → 202 fix
[ ] ai-catalog.json + server-card (+ dedicated route) + ai-instructions(.md) + llms.txt + Content-Signal
[ ] Static robots.txt with Agentmap
[ ] MCP Inspector --cli green locally on every tool
[ ] server.json (description ≤100 chars) + Ed25519 key + mcp-registry-auth deployed (200 in prod)
[ ] mcp-publisher login http + publish + registry API check (status active)
[ ] Prod test + PulseMCP/Glama watch at D+2
```
