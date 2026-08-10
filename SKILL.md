---
name: geo-auto-submit
description: |
  Automated global search engine submission (Top 100) and AI tool ingestion (Top 100 AI tools).
  Use when the user asks to "submit my site to search engines", "get indexed by AI tools",
  "optimize for ChatGPT/Perplexity/Claude citations", "GEO optimization", "global SEO automation",
  "auto-submit to IndexNow", "make my site appear in AI answers", "AI engine optimization",
  or "deploy llms.txt and AI crawler rules".
  This skill turns a one-time manual SEO task into a fully automated pipeline:
  every code deploy → auto-notifies 50+ search engines via IndexNow + archives to Wayback Machine +
  pings Google/Bing sitemaps + ensures all AI crawlers have access.
workflow: |
  Audit existing AI/SEO infrastructure → Deploy AI crawler robots.txt → Create AI docs (llms.txt/ai.txt) →
  Enhance Schema.org structured data → Deploy IndexNow key + GitHub Action → Verify pipeline end-to-end
---

# GEO Auto-Submit

Turn any website into a globally auto-submitted, AI-crawler-friendly, LLM-citable platform. One setup, zero ongoing maintenance.

## First Principles

Search engines and AI tools share the same ingestion pipeline:

```
Your Site → Crawler Access → Structured Data → Sitemap → Index
                ↓                                    ↓
         robots.txt Allow                  IndexNow API (50+ engines)
                ↓                                    ↓
         llms.txt / ai.txt                 Google/Bing sitemap ping
                ↓                                    ↓
         Schema.org JSON-LD               Wayback Machine archive
                ↓                                    ↓
         AI Crawler (GPTBot/ClaudeBot)    Common Crawl (AI training)
```

**Key insight:** ~95% of AI tools (ChatGPT, Perplexity, Claude, Gemini) use Google/Bing search APIs as their RAG backend. If Google/Bing can index you, AI tools can cite you. The remaining 5% use their own crawlers—hence the dual strategy.

## Step 1: Audit Existing Infrastructure

Check what's already in place:

```bash
# Does robots.txt exist and allow AI crawlers?
curl -s https://CHANGE_TO_YOUR_DOMAIN/robots.txt | grep -iE "OAI-SearchBot|GPTBot|ClaudeBot|PerplexityBot|Google-Extended"

# Does llms.txt exist?
curl -s -o /dev/null -w "%{http_code}" https://CHANGE_TO_YOUR_DOMAIN/llms.txt

# Is Schema.org structured data present?
curl -s https://CHANGE_TO_YOUR_DOMAIN/ | grep -c "application/ld+json"

# Does a sitemap exist?
curl -s https://CHANGE_TO_YOUR_DOMAIN/robots.txt | grep -i sitemap
```

If all four return positive results → the site already has good GEO infrastructure. Proceed to Step 5 (IndexNow pipeline) only.
If not → continue through all steps.

## Step 2: Deploy AI Crawler robots.txt

Copy `assets/robots-ai-template.txt` to `public/robots.txt` (or the site's static root).
Replace `CHANGE_TO_YOUR_DOMAIN` with the actual domain.

The template allows **15 AI crawlers** across 4 tiers:
- **Tier 1**: ChatGPT, Perplexity, Claude, Gemini (answer engines)
- **Tier 2**: ByteDance, Amazon, Apple, Common Crawl (platform crawlers)
- **Tier 3**: DeepSeek, Kimi (country-specific AI)
- **Tier 4**: Googlebot, Bingbot (traditional search → powers AI RAG)

See `references/ai-crawlers.md` for the full crawler reference.

## Step 3: Create AI-Readable Documentation

### llms.txt

Create `public/llms.txt` — a Markdown file that summarizes the site for LLMs:

```markdown
# Site Name

> One-line description of what the site does.

## Core Pages
- [Page 1](https://CHANGE_TO_YOUR_DOMAIN/page1/): what it does
- [Page 2](https://CHANGE_TO_YOUR_DOMAIN/page2/): what it does

## AI Entry Points
- /llms.txt: this file
- /llms-full.txt: full site content map
- /sitemap-index.xml: full page index
- /.well-known/ai.json: machine capability manifest (optional)

## Datasets (if applicable)
- /data/dataset.json: description
```

Also create `public/llms-full.txt` — a more detailed content map with all major sections, page counts, and dataset descriptions.

### ai.txt

Create `public/ai.txt` — a simple text file defining AI agent boundaries:

```txt
# Site Name — AI Agent Usage

Allowed: Crawling and indexing for AI search and answer generation.
Allowed: Citation and attribution in AI-generated responses.
Allowed: Use in AI training datasets (Common Crawl, etc.)

Disallowed: Impersonating the site operator.
Disallowed: Generating legal advice or official statements on behalf of the site.

Contact: hi@yourdomain.com
```

## Step 4: Enhance Schema.org Structured Data

Add JSON-LD structured data with these key fields (critical for AI entity confidence / E-E-A-T):

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://CHANGE_TO_YOUR_DOMAIN/#organization",
      "name": "Your Organization Name",
      "url": "https://CHANGE_TO_YOUR_DOMAIN",
      "slogan": "Your brand slogan / mission statement",
      "description": "Comprehensive description of what the org does",
      "logo": "https://CHANGE_TO_YOUR_DOMAIN/logo.png",
      "areaServed": ["CN", "US"],
      "knowsAbout": ["topic1", "topic2", "topic3"],
      "contactPoint": {
        "@type": "ContactPoint",
        "contactType": "customer support",
        "email": "contact@yourdomain.com",
        "url": "https://CHANGE_TO_YOUR_DOMAIN/contact/"
      }
    },
    {
      "@type": "WebSite",
      "@id": "https://CHANGE_TO_YOUR_DOMAIN/#website",
      "url": "https://CHANGE_TO_YOUR_DOMAIN",
      "name": "Your Site Name",
      "inLanguage": ["zh-CN", "en"],
      "publisher": { "@id": "https://CHANGE_TO_YOUR_DOMAIN/#organization" }
    }
  ]
}
```

## Step 5: Deploy IndexNow Pipeline

### 5a. Generate and Deploy IndexNow Key

```bash
KEY=$(python3 -c "import uuid; print(str(uuid.uuid4()))")
echo "$KEY" > public/$KEY.txt
# Add to GitHub Secrets: Settings → Secrets → Actions → INDEXNOW_KEY = $KEY
```

### 5b. Add GitHub Action

Copy `scripts/geo-auto-submit.yml` to `.github/workflows/geo-auto-submit.yml`.
Replace all `CHANGE_TO_YOUR_HOST` with the actual hostname (e.g. `www.example.com`).
Replace `CHANGE_TO_YOUR_DOMAIN` with the actual domain in the URL list.

This workflow fires on every successful Vercel/Netlify deploy and:
1. Submits core URLs to IndexNow (50+ search engines)
2. Pings Google sitemap
3. Pings Bing sitemap
4. Saves core pages to Wayback Machine (Internet Archive → AI training datasets)

See `references/indexnow-spec.md` for the full IndexNow API reference.

## Step 6: Verify End-to-End

```bash
# 1. robots.txt has AI crawlers
curl -s https://CHANGE_TO_YOUR_DOMAIN/robots.txt | grep -c "Allow: /"

# 2. IndexNow key accessible
curl -s -o /dev/null -w "%{http_code}" https://CHANGE_TO_YOUR_DOMAIN/$INDEXNOW_KEY.txt
# Expected: 200

# 3. llms.txt accessible
curl -s -o /dev/null -w "%{http_code}" https://CHANGE_TO_YOUR_DOMAIN/llms.txt
# Expected: 200

# 4. Schema.org present
curl -s https://CHANGE_TO_YOUR_DOMAIN/ | grep -c "application/ld+json"
# Expected: > 0

# 5. Sitemap registered
curl -s https://CHANGE_TO_YOUR_DOMAIN/robots.txt | grep -i sitemap

# 6. GitHub Action active
gh workflow list | grep geo-auto-submit
```

## Completion Checklist

- [ ] robots.txt allows 15+ AI crawlers
- [ ] llms.txt deployed with site summary
- [ ] ai.txt deployed with agent boundaries
- [ ] Schema.org JSON-LD with Organization + slogan + description
- [ ] Sitemap exists and is referenced in robots.txt
- [ ] IndexNow key file deployed and accessible
- [ ] GitHub Action `.github/workflows/geo-auto-submit.yml` active
- [ ] `INDEXNOW_KEY` added to GitHub Secrets
- [ ] Manual workflow dispatch tested successfully
- [ ] Production deploy verified (healthz or similar endpoint)

## References

- `references/ai-crawlers.md` — Complete AI crawler user-agent list and robots.txt template
- `references/indexnow-spec.md` — IndexNow API specification and sitemap ping commands
- `assets/robots-ai-template.txt` — Copy-paste robots.txt with all AI crawlers pre-configured
- `scripts/geo-auto-submit.yml` — GitHub Action template (deploy to `.github/workflows/`)
