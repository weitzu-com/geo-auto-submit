# IndexNow Protocol Reference

## What is IndexNow?

An open protocol jointly supported by Microsoft Bing, Yandex, Naver, Seznam, and others.
**One API call notifies 50+ search engines simultaneously.**

Official site: https://www.indexnow.org/

## Supported Search Engines

| Engine | Market Share | Region |
|--------|-------------|--------|
| Bing | ~8% global, ~35% US+UK | Global |
| Yandex | ~45% Russia | Russia/CIS |
| Naver | ~25% South Korea | Korea |
| Seznam | ~15% Czech Republic | Czech |
| DuckDuckGo | ~2% global | Global (uses Bing index) |
| Yahoo | ~3% Japan/global | Global (uses Bing index) |
| Ecosia | ~0.3% global | EU (uses Bing index) |

## API Endpoint

```
POST https://api.indexnow.org/indexnow
Content-Type: application/json; charset=utf-8
```

## Request Format

```json
{
  "host": "www.example.com",
  "key": "your-indexnow-key-uuid",
  "keyLocation": "https://www.example.com/your-indexnow-key-uuid.txt",
  "urlList": [
    "https://www.example.com/",
    "https://www.example.com/page1",
    "https://www.example.com/page2"
  ]
}
```

## Key Generation & Deployment

1. Generate a unique key (UUID4 recommended):
```bash
python3 -c "import uuid; print(str(uuid.uuid4()))"
```

2. Deploy the key file at the root of your domain:
```bash
echo "your-key-uuid" > public/your-key-uuid.txt
# Verify: curl -I https://www.example.com/your-key-uuid.txt → 200
```

3. Submit URLs:
```bash
curl -X POST "https://api.indexnow.org/indexnow" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{
    "host": "www.example.com",
    "key": "your-key-uuid",
    "keyLocation": "https://www.example.com/your-key-uuid.txt",
    "urlList": ["https://www.example.com/", "https://www.example.com/sitemap.xml"]
  }'
```

## Limits

- **URLs per call**: Up to 10,000
- **Rate limit**: No strict limit documented; recommended ~100 URLs per batch for reliability
- **Key file**: Must be a plain text file containing only the key string

## Response Codes

| HTTP | Meaning |
|------|---------|
| 200 | Accepted (not necessarily indexed yet) |
| 400 | Invalid request (check key/file) |
| 403 | Key file not found or key mismatch |

## Complementary: Sitemap Pings

IndexNow notifies partners, but direct sitemap pings reach more crawlers:

```bash
# Google
curl -s "https://www.google.com/ping?sitemap=https://www.example.com/sitemap-index.xml"

# Bing
curl -s "https://www.bing.com/ping?sitemap=https://www.example.com/sitemap-index.xml"
```

## Wayback Machine (Internet Archive)

AI training datasets often source from Common Crawl and Internet Archive.
Save core pages to archive on each deploy:

```bash
curl -s -o /dev/null -w "%{http_code}" "https://web.archive.org/save/https://www.example.com/"
```
