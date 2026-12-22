# SyncRanker WordPress & GSC MCP Quickstart

Stateless Streamable HTTP Endpoint: `https://mcp.syncranker.com/mcp`  
Full Documentation & 18-Tool Reference: [https://syncranker.com/mcp](https://syncranker.com/mcp) · [https://syncranker.com/docs](https://syncranker.com/docs)

Connect **Antigravity IDE**, **Claude Desktop / Claude Code**, **Cursor**, or **Windsurf** directly to your WordPress websites and live Google Search Console analytics in under 60 seconds.

---

## Prerequisites

1. Install & activate **SyncRanker Connector** on WordPress: `https://app.syncranker.com/syncranker-connector.zip`
2. Sign in at `https://app.syncranker.com/dashboard/mcp`, pair your domain, and copy your `sr_live_...` API key.

---

## IDE Configurations (Streamable HTTP `/mcp`)

### 1. Antigravity IDE (`mcp_config.json`)

```json
{
  "mcpServers": {
    "syncranker": {
      "serverUrl": "https://mcp.syncranker.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SR_LIVE_API_KEY"
      }
    }
  }
}
```

### 2. Claude Desktop (`claude_desktop_config.json`) & Claude Code (`~/.claude.json`)

```json
{
  "mcpServers": {
    "syncranker": {
      "url": "https://mcp.syncranker.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SR_LIVE_API_KEY"
      }
    }
  }
}
```

### 3. Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "syncranker": {
      "url": "https://mcp.syncranker.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SR_LIVE_API_KEY"
      }
    }
  }
}
```

### 4. Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "syncranker": {
      "url": "https://mcp.syncranker.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SR_LIVE_API_KEY"
      }
    }
  }
}
```

---

## Starter 0-Credit Workflow Prompt

```text
Using syncranker MCP on https://YOURDOMAIN.com/:
1. Call get_gsc_striking_distance and audit_site_seo (only_weak: true, include_cannibalization: true).
2. Check find_orphan_pages for 0-inbound-link articles.
3. Inspect priority URLs via get_article_draft and optimize them using optimize_existing_article (use_saas_ai: false).
4. Submit updated URLs via ping_urls_for_indexing.
```
