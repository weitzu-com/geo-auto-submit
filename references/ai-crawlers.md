# AI Crawler User-Agent Reference

## Tier 1: AI Search & Answer Engines (RAG-powered)

These build their answer indices via search API (Google/Bing) and direct crawling.

| User-Agent | Product | Crawl Frequency | robots.txt Group |
|------------|---------|-----------------|------------------|
| `OAI-SearchBot` | ChatGPT Search | Weekly+ | Own group |
| `ChatGPT-User` | ChatGPT Browse | On-demand | Own group |
| `PerplexityBot` | Perplexity AI | Weekly+ | Own group |
| `ClaudeBot` | Claude (Anthropic) | Weekly+ | Own group |
| `Claude-SearchBot` | Claude Search | Weekly+ | Own group |
| `Google-Extended` | Gemini / Bard | Weekly+ | Own group |
| `cohere-ai` | Cohere | Weekly | Own group |

## Tier 2: Major Platform Crawlers

| User-Agent | Platform | Purpose |
|------------|----------|---------|
| `Bytespider` | ByteDance (TikTok/DeepSeek) | AI training + search |
| `Amazonbot` | Amazon Alexa AI | AI training |
| `Applebot` | Apple (Siri/Spotlight) | Search + AI |
| `Applebot-Extended` | Apple Intelligence | AI training |
| `CCBot` | Common Crawl | AI training dataset |
| `FacebookBot` | Meta AI | AI training |

## Tier 3: Country-Specific AI Crawlers

| User-Agent | Country | Product |
|------------|---------|---------|
| `DeepSeekBot` | China | DeepSeek AI |
| `KimiBot` | China | Moonshot/Kimi |
| `YandexBot` | Russia | Yandex Search/AI |
| `SeekportBot` | Germany | Seekport Search |
| `DuckDuckBot` | USA | DuckDuckGo |

## robots.txt Template (All Allow)

```txt
# Tier 1: AI Search & Answer Engines
User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: Claude-SearchBot
Allow: /

User-agent: Claude-User
Allow: /

User-agent: Google-Extended
Allow: /

# Tier 2: Major Platform Crawlers
User-agent: Bytespider
Allow: /

User-agent: Amazonbot
Allow: /

User-agent: CCBot
Allow: /

User-agent: Applebot
Allow: /

# Tier 3: Country-Specific
User-agent: DeepSeekBot
Allow: /

# Tier 4: Traditional Search (for AI RAG pipeline)
User-agent: Googlebot
Allow: /

User-agent: Bingbot
Allow: /
```

## AI Crawler Verification

After deploying, verify crawler access:

```bash
# Check robots.txt
curl -s https://YOURDOMAIN/robots.txt | grep -c "Allow: /"

# Check if any AI crawlers are blocked
curl -s https://YOURDOMAIN/robots.txt | grep -i "disallow.*bot"
```
