# Exhibitors Scrapping Flow

## Overview

This automation is a **complete exhibitor-to-lead pipeline**. You provide a trade show URL, it scrapes all exhibitors using Firecrawl, uses AI (GPT-4o) to find each company's domain, enriches them through Apollo to apply ICP filters (B2B tech, 50+ employees, USA), scrapes decision-maker contacts via Apify, creates a dated Google Sheet with all contact data, verifies emails through Reoon, and updates the sheet with verification status.

## How It Works

```
Form (URL) -> Firecrawl Extract -> Parse Exhibitors -> AI Domain Lookup -> Apollo Org Enrich -> ICP Filter -> Apollo People Scrape -> Clean Data -> Google Sheets -> Email Verify -> Update Sheet
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form Input\nExhibitor URL"] --> B["Firecrawl\nExtract exhibitors"]
    B --> C["Parse Exhibitors"]
    C --> D["AI Agent - GPT-4o\nFind company domains"]
    D --> E["Apollo\nOrg Enrich"]
    E --> F["ICP Filter\nB2B tech, 50+ emp, USA"]
    F --> G["Apify\nApollo People Scrape"]
    G --> H["Clean Contact Data"]
    H --> I["Google Sheets\nCreate + populate"]
    I --> J["Reoon\nEmail Verification"]
    J --> K["Update Sheet\nWith email status"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style D fill:#3D5A80,color:#fff
    style E fill:#2C5F7C,color:#fff
    style F fill:#4A6D7C,color:#fff
    style G fill:#2C5F7C,color:#fff
    style I fill:#1B3A4B,color:#fff
    style K fill:#274C36,color:#fff
```

## Integrations

- **Firecrawl** - Trade show exhibitor extraction
- **OpenAI (GPT-4o)** - AI domain discovery
- **Apollo.io** - Organization enrichment and ICP filtering
- **Apify** - Apollo people data scraping
- **Reoon** - Email verification
- **Google Sheets** - Data storage

## Setup

1. Import `Exhibitors_Scrapping_Flow.json` into your n8n instance.
2. Update credentials for Firecrawl, OpenAI, Apollo, Apify, Reoon, and Google Sheets.
3. Activate the workflow and submit a trade show URL through the form.
