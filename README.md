# HireScout MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.flintiva%2Fhirescout-0f766e?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=hirescout)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-flintiva%2Fcareer--site--jobs--api-1d4ed8?style=flat-square)](https://apify.com/flintiva/career-site-jobs-api)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-334155?style=flat-square)](https://flintiva--career-site-jobs-api.apify.actor/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](./LICENSE)

Live-verified career-site job search, hiring-company discovery, and resume matching for AI agents across **2M+ open roles and 30K+ hiring companies on 50K+ official employer career sites**.

HireScout connects Claude, Cursor, VS Code, ChatGPT, and custom MCP clients to real-time employer career portal verification on [Apify](https://apify.com/flintiva/career-site-jobs-api) spanning Tech, Finance, Healthcare, Sales, Retail, Engineering, and Operations. Every candidate role is verified live before delivery, so closed 404 postings, `$0.00` pool previews, and zero-new-job scheduled runs cost `$0.00`.

## What HireScout Searches

- **50K+ Direct Employer Career Sites Across 38+ ATS Platforms:** Indexes official employer portals across Workday, Greenhouse, Oracle Recruiting Cloud, iCIMS, Ashby, Lever, UKG Pro, Dayforce, Taleo, Eightfold AI, SAP SuccessFactors, ADP, Paylocity, SmartRecruiters, Personio, Softgarden, Teamtailor, Workable, Recruitee, Rippling, BambooHR, Amazon, Apple, Google, and custom corporate career pages, excluding third-party job-board reposts, staffing agencies, and Open Application noise by default.
- **Normalized Annual USD Salaries:** Reads native Greenhouse pay-transparency ranges and Ashby compensation tiers, normalizing 30 currencies into annualized USD with hourly and monthly magnitude guards while dropping `$0` placeholders.
- **190+ Cross-Industry Skills & Certifications:** Detects software, AI, and cloud stacks (`Python`, `Kubernetes`, `TypeScript`, `PyTorch`) alongside Finance (`CPA`, `CFA`, `GAAP`, `NetSuite`, `FP&A`), Healthcare (`RN`, `NP`, `BSN`, `Epic EMR`, `BLS`, `HIPAA`), Sales & Marketing (`Salesforce`, `MEDDIC`, `Google Ads`), Operations (`PMP`, `AutoCAD`, `OSHA`, `SAP ERP`), and 16 standardized departments.
- **1h–90d Freshness & Zero-Duplicate Tracking:** Filter strictly by real post timestamps (`1h`, `6h`, `12h`, `24h`, `3d`, `7d`, `14d`, `30d`, `90d`, `postedWithinHours`, `postedAfter`/`postedBefore`) and run recurring monitors with high-water `onlyNewJobs: true` so repeat runs never double-bill old backlog.
- **MX/DMARC Verified Company Emails & EU Impressum Directors:** Enrich hiring companies with 7d/30d hiring velocity, newly hiring departments, live DNS MX and DMARC verified corporate emails, LinkedIn company URLs, and European registered managing directors (`Geschäftsführer`), commercial register IDs, and VAT numbers.
- **Zero-LLM-Cost Resume Matching:** Score any Tech or Non-Tech candidate resume `0 to 100` against 2M+ live career-site roles with `matched_skills`, `missing_skills`, `why_it_fits`, and direct first-party apply URLs.

## Hosted Endpoints

- **Hosted Apify MCP Gateway (OAuth 2.1 or Apify API Token, recommended):**
  `https://mcp.apify.com?tools=flintiva/career-site-jobs-api`
- **Direct Standby Streamable HTTP Endpoint (Bearer Apify API Token):**
  `https://flintiva--career-site-jobs-api.apify.actor/mcp`

## Quick Setup

### Claude Desktop / Claude.ai

Open **Settings -> Connectors -> Add Custom Connector** and enter:

- **Name:** `HireScout`
- **URL:** `https://mcp.apify.com?tools=flintiva/career-site-jobs-api`

For Streamable HTTP MCP clients supporting JSON config headers:

```json
{
  "mcpServers": {
    "hirescout": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=flintiva/career-site-jobs-api",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Cursor

Add to `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "hirescout": {
      "url": "https://mcp.apify.com?tools=flintiva/career-site-jobs-api"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json` or your VS Code user settings:

```json
{
  "servers": {
    "hirescout": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=flintiva/career-site-jobs-api"
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add --transport http hirescout "https://mcp.apify.com?tools=flintiva/career-site-jobs-api"
```

### Direct Standby Streamable HTTP Config

If your client connects directly to the Actor Standby server with a Bearer Apify API token:

```json
{
  "mcpServers": {
    "hirescout-direct": {
      "type": "http",
      "url": "https://flintiva--career-site-jobs-api.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Available MCP Tools

| Tool | Purpose | Key Parameters | Pricing |
| :--- | :--- | :--- | :--- |
| `preview_job_market_count` | Free (`$0.00`) | Preview matching direct-employer job and company counts across 38+ ATS systems before pulling paid rows |
| `search_career_site_jobs` | Search 2M+ live-verified open jobs straight from 50K+ employer career sites across all industries | `keywords`, `plainEnglishQuery`, `countries`, `locations`, `radiusKm`, `workplaceTypes`, `onlyWithSalary`, `minSalaryUsd`, `mustHaveSkills`, `departments`, `atsPlatforms`, `timeRange`, `postedWithinHours`, `onlyNewJobs`, `countOnly`, `maxResults` | `$0.00` for `countOnly: true` previews & zero-new-job runs; `$0.0029–$0.0045` per live-verified job |
| `find_hiring_companies` | Discover fast-hiring companies across 30K+ employers with 7d/30d hiring velocity, newly hiring departments, verified emails & EU directors | `keywords`, `mustHaveSkills`, `excludeSkills`, `countries`, `companies`, `seedCompany`, `enrichCompanyContacts`, `requireVerifiedEmail`, `outputSchemaPreset`, `maxResults` | `$0.0029–$0.0045` per deduplicated company + `$0.0010–$0.0015` contact & leadership enrichment |
| `match_resume_to_jobs` | Score any Tech or Non-Tech candidate resume `0 to 100` against 2M+ live employer career-site jobs with skill gaps and direct apply URLs | `resumeText`, `countries`, `locations`, `workplaceTypes`, `onlyWithSalary`, `minSalaryUsd`, `hideGhostJobs`, `excludeSecurityClearance`, `maxResults` | `$0.0029–$0.0045` per live-verified matched job (zero LLM token cost) |

## Transparent Pay-Per-Event Pricing

Platform compute, memory, and live verification are included in every event price with **zero Actor start fee** and **no artificial Free-plan row block**:

- **`countOnly: true` pool previews, closed 404 drops, and zero-new-job scheduled runs:** `$0.00`
- **Live-verified direct-employer jobs (`verified-job-posting`):** `$2.90–$4.50` per 1,000 verified jobs depending on Apify plan tier
- **Optional company contact & leadership enrichment (`company-contact-enrichment`):** `+$1.00–$1.50` per 1,000 enriched records (live MX/DMARC verified emails, LinkedIn URLs, and EU Impressum directors)
- **Free monthly allowance:** Apify's free `$5/month` credit covers **~1,100 live-verified jobs per month** at zero out-of-pocket cost.

## Pre-Configured Live Example Feeds

Explore ready-to-run public examples covering Tech, Healthcare, Finance, Sales, Operations, and Resume Matching:

- [Remote US Software Engineer Jobs & Salaries (Workday, Ashby)](https://apify.com/flintiva/career-site-jobs-api/examples/remote-software-engineer-jobs-with-salary-usa)
- [B2B Hiring Companies & Verified Emails for Clay & Outbound](https://apify.com/flintiva/career-site-jobs-api/examples/b2b-hiring-companies-leads-verified-emails-clay)
- [Direct US Hospital Registered Nurse Jobs (RN, NP, Epic EMR)](https://apify.com/flintiva/career-site-jobs-api/examples/direct-hospital-registered-nurse-healthcare-jobs-usa)
- [Finance, CPA & Fractional CFO Hiring Leads (NetSuite, GAAP)](https://apify.com/flintiva/career-site-jobs-api/examples/finance-accounting-cpa-controller-jobs-and-leads)
- [Europe & German Career Site Jobs & Directors (Personio, EU)](https://apify.com/flintiva/career-site-jobs-api/examples/europe-german-career-site-jobs-personio-impressum)
- [Fortune 500 & Big Tech Jobs (Workday, Oracle, iCIMS, Apple)](https://apify.com/flintiva/career-site-jobs-api/examples/fortune-500-workday-oracle-icims-enterprise-jobs-feed)
- [Fresh Direct-Employer Jobs Posted in Last 24 Hours (Daily)](https://apify.com/flintiva/career-site-jobs-api/examples/fresh-jobs-posted-last-24-hours-daily-feed)
- [Match Any Candidate Resume to 2M+ Live Career Site Jobs](https://apify.com/flintiva/career-site-jobs-api/examples/match-candidate-resume-to-live-career-sites)

## Related B2B Data & MCP Tools by Flintiva

Combine all four live-verified Flintiva Actors and remote MCP servers for full-funnel prospecting, enrichment, and compliance:

* **[ShopRadar: Shopify Store Leads Scraper](https://apify.com/flintiva/shopify-store-leads-pixels):** Find live-verified Shopify stores across 3M+ domains by installed apps, 32 ad pixels (Meta, TikTok, Google, CTV), AOV, and MX-verified emails. Pair with StackRadar to cover non-Shopify e-commerce and B2B SaaS domains.
* **[HireScout: Career Site & ATS Jobs API](https://apify.com/flintiva/career-site-jobs-api):** Search 2M+ direct-employer open jobs and 30K+ hiring companies across 50K+ career sites (Workday, Greenhouse, Oracle, iCIMS, Ashby, Lever) with USD salaries, 190+ skills, and verified contacts. Pair with StackRadar to target fast-hiring teams missing your software category.
* **[EntityScout: Secretary of State Business Search](https://apify.com/flintiva/secretary-of-state-business-search):** Verify 13.6M+ US Secretary of State filings, UK Companies House, GLEIF LEI parent trees, SEC Form D startups, UCC liens, officers, and OFAC sanctions. Pair with ShopRadar or HireScout to verify legal entities and officers before enterprise outreach.
* **[StackRadar: Website Tech Stack Scraper](https://apify.com/flintiva/website-tech-stack-leads-scraper):** Discover B2B website leads across 1M+ ranked domains by tech stack and missing-tool whitespace, or scan URLs for 3K+ web & DNS SaaS tools, verified emails, phones, and DMARC health. Pair with EntityScout to enrich newly funded companies with live tech-stack signals.

## Support & License

- **Apify Store Page:** https://apify.com/flintiva/career-site-jobs-api
- **Official MCP Registry:** `com.flintiva/hirescout`
- **Support:** Contact **Flintiva** at support@flintiva.com
- **License:** [MIT License](./LICENSE)
