---
name: agentic-discoverability
description: "Pipeline complet pour rendre un site/projet découvrable et consommable par les agents IA : serveur MCP (streamable-http), catalogue ARD (.well-known/ai-catalog.json), MCP Server Card, ai-instructions, llms.txt, Content-Signal, robots Agentmap, validation MCP Inspector, puis publication au registry officiel modelcontextprotocol.io (server.json + preuve de domaine HTTP/DNS + mcp-publisher). Workflow validé en prod sur BullionRadar (2026-08-13). Use when user says « rendre mon site visible aux agents IA », « publier mon MCP au registry », « ARD », « ai-catalog », « agent discoverability », « MCP server card », « mcp-publisher »."
---

# Agentic Discoverability — Pipeline MCP + ARD + Registry officiel

> Workflow validé end-to-end sur BullionRadar (Vercel/Next.js, 13/08/2026) : `fr.bullionradar/bullionradar-mcp` actif sur registry.modelcontextprotocol.io. Référence complète : `/home/laurent/professionnel/bullion-radar/AGENTS.md` + `MCP-REGISTRY-PUBLISH.md` + `ARD-pipeline.md`.

## Vue d'ensemble (infographie ARD Google, juin 2026)

```
PUBLISH (catalog self-hosté, aucune inscription) → CRAWL/SEARCH (registry tiers)
→ VERIFY (preuve domaine + server card) → CONNECT (agents invoquent le MCP)
```

## Étape 1 — Serveur MCP remote (si pas déjà fait)

- Route Next.js `src/app/api/mcp/route.ts`, runtime nodejs, **JSON-RPC 2.0 manuel** (pas besoin du SDK).
- `initialize` / `tools/list` / `tools/call` ; rate limit (ex. 30 req/min/IP, in-memory) ; `export const runtime = "nodejs"`.
- **Piège protocole** : les notifications sans `id` (`notifications/initialized`) → **retourner 202 vide**, JAMAIS une erreur. Sans ça, les clients stricts (Claude, MCP Inspector) échouent à la connexion.
  ```ts
  if (id === undefined || id === null) return new NextResponse(null, { status: 202 });
  ```
- **Piège App Router** : `route.ts` à `/api/mcp` ne matche PAS `/api/mcp/server-card` → créer `src/app/api/mcp/server-card/route.ts` dédiée.
- `protocolVersion: "2025-06-18"` minimum pour streamable-http (pas 2024-11-05 = ère SSE).
- Exposer les données **exhaustivement** (le modèle de données local est toujours plus riche qu'on croit : specs, historique, highlights…). Le MCP est le miroir machine des pages phares du site (ex. tool `compare_coins` = miroir de la page `/comparer`, invisible aux agents car client-side).

## Étape 2 — Couche découvrabilité (publish layer, tout est statique/route simple)

| Fichier | Rôle |
|---|---|
| `public/.well-known/ai-catalog.json` | Catalogue ARD : entries (website, llms.txt, ai-instructions, skills, MCP avec `type: application/mcp-server+json`, capabilities, representativeQueries FR) |
| `public/.well-known/mcp/server-card.json` + route `/api/mcp/server-card` | Server Card (Content-Type `application/mcp-server-card+json`), miroirs à synchroniser |
| `/ai-instructions` (page HTML) + `/ai-instructions.md` (route text/markdown) | Instructions agents : identité, citation exacte, points d'entrée machine, faits à ne pas inventer |
| `public/llms.txt` | Ajouter section « Agents IA » listant les endpoints |
| `next.config.ts` headers | `Content-Signal: ai-train=yes, search=yes, ai-input=yes` sur `/:path*` |
| robots | **Piège Next.js** : `MetadataRoute.Robots` droppe silencieusement les clés custom (`Agentmap`) → utiliser `public/robots.txt` STATIQUE avec `Agentmap: <url ai-catalog>` + `Allow: /api/mcp/server-card` AVANT `Disallow: /api/` |
| Vérifier cohérence slugs web ↔ MCP et les documenter (ils peuvent différer) |

## Étape 3 — Validation AVANT publication (obligatoire)

```bash
export PATH="$HOME/.local/share/fnm/node-versions/v24.13.1/installation/bin:$PATH"
pnpm dev &   # tester le NOUVEAU code en local, pas la prod
npx -y @modelcontextprotocol/inspector --cli http://localhost:3000/api/mcp \
  --transport http --method tools/list
# puis tools/call pour chaque tool avec des exemples réels utilisateur
```
L'Inspector révèle les erreurs de protocole que curl ne voit pas (cf. bug notifications 202).

## Étape 4 — Publication au registry officiel (le saint graal)

**Publish once, appear everywhere** : PulseMCP, Glama, GitHub MCP ingèrent automatiquement sous 24-48 h. Smithery optionnel (modèle hosting managé).

1. `server.json` à la racine du repo — **⚠️ `description` ≤ 100 caractères** (validation registry, erreur 422 sinon) ; `version` **immutable** une fois publiée (bump semver pour toute modif) ; `name` doit matcher le namespace d'auth (`fr.bullionradar/*` = domaine inversé).
2. Preuve de domaine — **méthode HTTP préférée** (pas de registrar) :
   ```bash
   mkdir -p ~/.mcp-registry && chmod 700 ~/.mcp-registry
   openssl genpkey -algorithm Ed25519 -out ~/.mcp-registry/<projet>-key.pem && chmod 600 <fichier>
   PUBLIC_KEY="$(openssl pkey -in <clé> -pubout -outform DER | tail -c 32 | base64)"
   echo "v=MCPv1; k=ed25519; p=${PUBLIC_KEY}" > public/.well-known/mcp-registry-auth
   ```
   Commit + push → attendre que `https://<domaine>/.well-known/mcp-registry-auth` renvoie 200 (CI + déploiement : quelques minutes).
3. Publier :
   ```bash
   curl -sL "https://github.com/modelcontextprotocol/registry/releases/latest/download/mcp-publisher_linux_amd64.tar.gz" | tar xz -C /tmp && mv /tmp/mcp-publisher ~/.local/bin/
   PRIVATE_KEY="$(openssl pkey -in <clé> -noout -text | grep -A3 'priv:' | tail -n +2 | tr -d ' :\n')"
   mcp-publisher login http --domain <domaine> --private-key "${PRIVATE_KEY}"
   mcp-publisher publish
   ```
4. Vérifier : `curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=<nom>" | python3 -m json.tool` → `"status": "active"`.

**Clé privée** : JAMAIS dans le repo (`~/.mcp-registry/`, chmod 600). Si perdue → regénérer paire + maj `mcp-registry-auth` + re-login. Alternative DNS si HTTP impossible : TXT `v=MCPv1; k=ed25519; p=<pub>` puis `mcp-publisher login dns`.

## Étape 5 — Post-publication

- Test prod réel des tools enrichis (curl JSON-RPC).
- Sous 24-48 h : vérifier l'apparition sur pulsemcp.com / glama.ai.
- Monitoring usage : endpoint `GET /api/mcp?stats` (compteurs in-memory).

## Checklist copiable pour un nouveau projet

```
[ ] Route MCP + tools exhaustifs (données réelles du projet)
[ ] Fix notifications → 202
[ ] ai-catalog.json + server-card (+ route dédiée) + ai-instructions(.md) + llms.txt + Content-Signal
[ ] robots.txt statique avec Agentmap
[ ] MCP Inspector --cli vert en local sur chaque tool
[ ] server.json (description ≤100 car.) + clé Ed25519 + mcp-registry-auth déployé (200 en prod)
[ ] mcp-publisher login http + publish + vérif API registry (status active)
[ ] Test prod + surveillance PulseMCP/Glama J+2
```
