# YouTube Viral Scout Proxy (apify/youtube-scraper) — v0.2

Esta versão inclui:
- Polling do estado da run (SUCCEEDED/FAILED) com timeout configurável
- Try/catch global e OUTPUT de erro amigável
- Paginação simples de dataset (limit até `maxDatasetItems`)

## INPUT exemplo
```json
{
  "forwardInput": { "searchQuery": "microgreens", "maxResults": 25 },
  "lastHours": 24, "topN": 5, "minViews": 0
}
```
