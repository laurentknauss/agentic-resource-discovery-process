# Agentic Resource Discovery — Production Process

A battle-tested, end-to-end workflow for making any website **discoverable and consumable by AI agents** — from MCP server implementation to publication on the **official MCP Registry** (`registry.modelcontextprotocol.io`), following Google's **Agentic Resource Discovery (ARD)** specification (June 2026).

**Proven in production** on [BullionRadar](https://bullionradar.fr) (gold & silver coin price comparator, Next.js/Vercel) — published as `fr.bullionradar/bullionradar-mcp`, status `active`, on 2026-08-13.

```bash
curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=bullionradar"
```

## The pipeline (ARD infographic mapping)

```
PUBLISH (self-hosted catalog, no signup) → CRAWL/SEARCH (third-party registries)
→ VERIFY (domain proof + server card) → CONNECT (agents invoke the MCP)
```

1. **MCP server** — remote streamable-http, hand-rolled JSON-RPC 2.0 (no SDK), rate-limited, tools mirroring the site's flagship pages
2. **Discovery layer** — `/.well-known/ai-catalog.json` (ARD), MCP Server Card (SEP-1649), `/ai-instructions(.md)`, `llms.txt`, `Content-Signal` header, static `robots.txt` with `Agentmap`
3. **Validation** — MCP Inspector CLI against local dev *before* publishing
4. **Registry publication** — `server.json` + Ed25519 domain proof (HTTP method, no registrar needed) + `mcp-publisher`
5. **Distribution** — PulseMCP, Glama, GitHub MCP ingest automatically within 24-48h (*publish once, appear everywhere*)

## Real bugs this process caught (why validation matters)

- **JSON-RPC notifications** (`notifications/initialized`, no `id`) must return empty `202` — returning an error breaks strict clients (Claude, MCP Inspector). Detected via Inspector, invisible via curl.
- **Next.js App Router**: `route.ts` at `/api/mcp` does *not* match `/api/mcp/server-card` — dedicated route required (404 found in prod).
- **Next.js `MetadataRoute.Robots`** silently drops custom keys like `Agentmap` — a static `public/robots.txt` is required.
- **Registry validation**: `server.json` `description` must be ≤ 100 chars (422 otherwise); `version` is immutable once published.
- `protocolVersion` must be ≥ `2025-03-26` for streamable-http transport.

## Contents

- [`SKILL.md`](./SKILL.md) — the full process as a Claude Code / agent skill (FR), with copy-paste commands and a checklist for new projects

## Stack context

Next.js 16 (App Router) · Vercel · Supabase · TypeScript strict · validated with `@modelcontextprotocol/inspector` 1.x and `mcp-publisher` 1.8.1.

---

*Workflow conçu et validé le 13 août 2026 — documentation complète en français dans SKILL.md.*
