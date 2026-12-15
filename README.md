# SyncRanker MCP Starter

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-webdesign30-syncranker-mcp-starter-f65e9a32/badge.svg)](https://www.tensorblock.co/mcp/servers/github-webdesign30-syncranker-mcp-starter-f65e9a32)

Official MCP configuration templates and **zero-credit WordPress SEO workflows** for **Claude Code**, **Claude Desktop**, **Cursor**, **Windsurf**, and **Antigravity IDE**.

Connect WordPress sites and live **Google Search Console (GSC)** data directly to your AI coding agent in 60 seconds — with **zero per-article SaaS token markups** in Bring-Your-Own-Agent (`byo_agent`) mode.

- **MCP Overview & Quickstart:** https://syncranker.com/mcp
- **Documentation & Prompt Recipes:** https://syncranker.com/docs
- **WordPress.org Plugin:** https://wordpress.org/plugins/syncranker-connector/
- **Dashboard & Free API Key:** https://app.syncranker.com/dashboard

---

## 60-Second Quickstart

1. **Install WordPress Connector:** Install **SyncRanker Connector** from [WordPress.org](https://wordpress.org/plugins/syncranker-connector/) (or download the latest ZIP inside your dashboard) and activate it on your WordPress site.
2. **Pair Site & Generate API Key:** Sign in at [app.syncranker.com](https://app.syncranker.com/dashboard), connect your WordPress domain (and optionally link Google Search Console), and copy your `sr_live_...` API token.
3. **Add MCP Config to Your IDE:** Drop the matching config from [`examples/`](./examples/) into your client and replace `sr_live_YOUR_API_KEY_HERE` with your key:

```json
{
  "mcpServers": {
    "syncranker": {
      "url": "https://syncranker-mcp-492605276520.us-central1.run.app/sse",
      "headers": {
        "Authorization": "Bearer sr_live_YOUR_API_KEY_HERE"
      }
    }
  }
}
```

### Included IDE Config Files
- [`examples/claude-code-mcp.json`](./examples/claude-code-mcp.json) — Claude Code (`~/.claude.json`) & Claude Desktop (`claude_desktop_config.json`)
- [`examples/cursor-mcp.json`](./examples/cursor-mcp.json) — Cursor (`.cursor/mcp.json`)
- [`examples/antigravity-mcp.json`](./examples/antigravity-mcp.json) — Antigravity IDE (`mcp_config.json`) & Windsurf (`~/.codeium/windsurf/mcp_config.json`)

---

## Free Forever Starter (`0` SaaS Credits in BYO-Agent Mode)

When your AI client supplies the reasoning and copy (`generation_mode: "byo_agent"` / `use_saas_ai: false`), SyncRanker executes bridge workflows cleanly with **zero SaaS AI credit deductions**:

- **Live GSC Telemetry:** `get_gsc_site_summary` and `get_gsc_striking_distance` identify positions `4–20` queries and declining pages without CSV exports.
- **Pre-Publish Cannibalization Gate:** `check_topic_uniqueness` scans `publish`, `draft`, and `future` posts across titles, slugs, and focus keyphrases before writing starts.
- **Zero-Cap Internal Linking & Orphan Rescue:** `find_orphan_pages` and `trigger_internal_linking` scan live WordPress inventories and inject safe, spaced contextual anchors.
- **Unified JSON-LD Schema & XML Sitemaps:** Compiles `Organization`, `Article`, `TechArticle`, `FAQPage`, and `VideoObject` schema on save alongside clean `/sync-sitemap.xml` routing.
- **Bulk 301 Redirect Hygiene:** `manage_redirects` normalizes source paths, prevents root redirect loops, and optionally moves consolidated legacy posts to Draft or Trash safely.
- **Topic-Matched YouTube Auto-Embeds:** `sync_writer_content` and `optimize_existing_article` support `video_embed_mode: "auto"` to embed relevant `youtube-nocookie.com` walkthroughs with `VideoObject` JSON-LD.
- **Virtual `/llms.txt` & Work-in-Public Changelogs:** `publish_work_log` formats redacted `TechArticle` execution logs on `/ai-seo-log/`, updates `/llms.txt`, and dispatches IndexNow pings (`ping_urls_for_indexing`).

---

## Available MCP Tools (17 Core SEO & Publishing Tools)

| Tool Name | Purpose |
| :--- | :--- |
| `test_connection` | Validate MCP bridge, cloud health, and target WordPress connectivity |
| `get_gsc_site_summary` | Inspect 28/90-day top & declining pages from Google Search Console |
| `get_gsc_striking_distance` | Mine position `4–20` Search Console ranking opportunities |
| `audit_site_seo` | Token-aware metadata audit, cannibalization clustering, body H1 & alt checks |
| `find_orphan_pages` | Discover published URLs with minimal or zero inbound contextual links |
| `check_topic_uniqueness` | Block duplicate keywords across `publish`, `draft`, and `future` WordPress posts |
| `check_content_uniqueness` | Evaluate similarity before updating or rewriting existing HTML drafts |
| `get_article_draft` | Inspect existing WordPress post HTML, headings, schema, and SEO meta |
| `get_taxonomies` | Fetch real WordPress category and tag IDs/slugs before publishing |
| `sync_writer_content` | Publish or update posts (`byo_agent` = `0` credits) with links, media & video embeds |
| `optimize_existing_article` | Update SEO titles, meta descriptions, internal links, and video embeds in place |
| `repair_article_seo` | Fix duplicate body `<h1>` tags, missing `alt` attributes, and intro/outro hooks |
| `trigger_internal_linking` | Run contextual LinkSync internal anchor passes across existing articles |
| `generate_schema_markup` | Build clean `Article`, `FAQPage`, `LocalBusiness`, or `HowTo` JSON-LD |
| `manage_redirects` | Bulk upsert 301/302/410 redirects with loop guard and optional safe post cleanup |
| `ping_urls_for_indexing` | Dispatch paced IndexNow & XML-RPC search engine notifications |
| `publish_work_log` | Publish redacted execution logs to `/ai-seo-log/` and refresh `/llms.txt` |

---

## Example Prompt Recipes

### 1. Rescue Positions 4–20 Striking-Distance Pages
```text
On https://yourdomain.com/:
1. Call get_gsc_striking_distance (days: 28, limit: 15) and audit_site_seo.
2. Pick the top 5 high-impression URLs stuck in positions 4–20.
3. Read each post with get_article_draft, craft non-cannibalizing seo_title & meta_description, and apply updates via optimize_existing_article with use_saas_ai: false.
```

### 2. Zero-Credit Article Publish With Video & IndexNow
```text
Check uniqueness via check_topic_uniqueness on https://yourdomain.com/.
If unique, publish my draft via sync_writer_content with generation_mode: "byo_agent", video_embed_mode: "auto", include_internal_links: true, auto_ping_indexing: true, and log the update with publish_work_log.
```

---

## Security Best Practices
- **Never commit real `sr_live_...` keys** into version control — keep tokens in local IDE config or gitignored `.env` files.
- **Always validate uniqueness first** using `check_topic_uniqueness` before publishing new articles.

## License
MIT License — Documentation & Starter Templates by [SyncRanker](https://syncranker.com/mcp).
