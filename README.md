# ATS Jobs & Hiring Signal Tracker — Remote MCP Server

[![ATS Jobs & Hiring Signal Tracker MCP connector](https://glama.ai/mcp/connectors/io.github.zedexes/ats-hiring-signal-tracker/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.zedexes/ats-hiring-signal-tracker)

Remote **Streamable HTTP Model Context Protocol (MCP)** server for querying **live open jobs, normalized salary bands, 7-day / 30-day hiring velocity, and 140+ B2B software & tech-stack buying signals** directly across **7 major Applicant Tracking Systems (ATS)**:

- **Greenhouse** (US & EU boards)
- **Ashby** (including structured compensation tiers)
- **Lever** (US & EU boards)
- **SmartRecruiters**
- **Workable**
- **Recruitee**
- **Personio**

Hosted on **Apify Standby** (`https://zedexes--ats-hiring-signal-tracker.apify.actor/mcp`) with zero local installation, automatic company-domain ATS discovery, OAuth 2.0 / Bearer authentication, and zero-empty-run Pay-Per-Event billing ([Apify Store Page](https://apify.com/zedexes/ats-hiring-signal-tracker)).

---

## Quick Connect (Claude Desktop, Cursor, Windsurf, VS Code, Custom Agents)

### Option A: OAuth Sign-In (Claude / Cursor / VS Code)
Add the remote Streamable HTTP URL directly and complete the 1-click **Sign in with Apify** prompt:

```json
{
  "mcpServers": {
    "ats-hiring-signals": {
      "type": "http",
      "url": "https://zedexes--ats-hiring-signal-tracker.apify.actor/mcp"
    }
  }
}
```

### Option B: Bearer API Token (Headless Agents, n8n, CI, Custom Clients)
Use your own Apify API token from [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations):

```json
{
  "mcpServers": {
    "ats-hiring-signals": {
      "type": "http",
      "url": "https://zedexes--ats-hiring-signal-tracker.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

---

## Available MCP Tools

| Tool | Safety | Description |
| :--- | :--- | :--- |
| `detect_company_ats` | Read-only | Resolves a company domain (e.g. `linear.app`), career URL, or slug to its active ATS platform, board URL, and live open job count. |
| `get_company_hiring_signals` | Read-only | Generates CRM-ready company hiring-intent & software tech-stack profiles (open job count, 7d/30d hiring velocity, department mix, 140+ detected SaaS/CRM/Cloud/AI tools, and salary ranges) for 1–10 companies. |
| `search_ats_jobs` | Read-only | Searches and filters live open jobs across target companies by role keywords, software/tech-stack mentions, location, remote status, and posting recency. |

---

## Example Prompts

- *"Check which ATS career platform `linear.app` and `cloudflare.com` use and how many open roles each has."*
- *"Summarize Ramp and Anthropic's 7-day hiring velocity, department breakdown, and CRM/data software stack."*
- *"Find remote Engineering or RevOps jobs posted in the last 14 days at `ashby:ramp` and `ashby:linear` that mention Python or HubSpot."*

---

## Links

- **Remote MCP Endpoint:** `https://zedexes--ats-hiring-signal-tracker.apify.actor/mcp`
- **Apify Store & Batch Actor:** https://apify.com/zedexes/ats-hiring-signal-tracker
