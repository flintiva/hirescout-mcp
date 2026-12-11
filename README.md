# HireScout MCP Server (`com.flintiva/hirescout`)

Remote Streamable HTTP Model Context Protocol (MCP) server for **HireScout: Career Site & ATS Jobs API** by **Flintiva**.

Search **2,000,000+ live open roles** and **30,000+ hiring companies** across **50,000+ official employer career sites** (Workday, Greenhouse, Lever, Ashby, Oracle Recruiting Cloud, iCIMS, UKG Pro, Dayforce, Personio, Softgarden, Teamtailor, SmartRecruiters, Amazon, Apple, Google & custom Schema.org portals) with normalized annual USD salaries, 190+ cross-industry skill/certification filters, live MX/DMARC verified company contacts, European registered directors, and 0-100 resume matching.

## Exposed MCP Tools

1. `search_career_site_jobs` — Search live-verified direct-employer jobs by role keywords, 190+ skills/certifications, country/city/radius, workplace scope, verified USD salary, and 1h-90d recency.
2. `find_hiring_companies` — Discover fast-hiring B2B companies with 7d/30d hiring velocity, newly hiring departments, tech stack, verified MX/DMARC corporate emails, and European registered directors.
3. `match_resume_to_jobs` — Score any candidate resume 0 to 100 against live employer career portals with matched/missing skills and direct first-party apply URLs.

## Quick Setup (Claude Desktop, Cursor, ChatGPT & n8n)

- **Remote Streamable HTTP URL:** `https://flintiva--career-site-jobs-api.apify.actor/mcp`
- **Apify Store Page:** https://apify.com/flintiva/career-site-jobs-api

```json
{
  "mcpServers": {
    "hirescout": {
      "url": "https://flintiva--career-site-jobs-api.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Support

Contact **Flintiva** at support@flintiva.com.
