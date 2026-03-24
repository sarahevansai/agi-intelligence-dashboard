# AGI Intelligence Dashboard

A production-ready, zero-dependency intelligence dashboard for monitoring real-time news, tracking source amplification, and scoring credibility across any topic. Built for Zen Media, open-sourced for the community.

**Use it for:** AGI tracking, fintech news, healthcare AI, startup funding, or any fast-moving domain where you need to understand what's being said, who's saying it, and why they matter.

## Features

✅ **Real-time news ticker** — sticky header with scrolling headlines  
✅ **Amplification tracking** — see which outlets and voices are amplifying each story  
✅ **Credibility scoring** — rank voices by historical prediction accuracy  
✅ **5-layer architecture** — modular, customizable, production-grade  
✅ **Zero dependencies** — runs in any browser, no build step  
✅ **Demo mode** — works immediately out-of-the-box with sample data  
✅ **n8n automation** — import-ready workflow for daily data pulls  
✅ **Free deployment** — Vercel, GitHub Pages, or self-hosted  

## Quick Start (5 minutes)

### 1. View the Dashboard
```bash
# Open the sample dashboard in your browser
open references/sample-dashboard-index.html
```

You'll see a fully functional dashboard with demo data. No setup needed.

### 2. Customize for Your Topic
Edit the `CONFIG` object at the top of `sample-dashboard-index.html`:
```javascript
const CONFIG = {
  topic: "Fintech AI",  // Change this
  title: "Fintech Intelligence Dashboard",  // And this
  primaryColor: "#ff6b6b",  // And your brand color
  dataUrl: "articles.json"  // Points to your data source
};
```

### 3. Deploy
**Option A: Vercel (recommended)**
```bash
vercel deploy
```

**Option B: GitHub Pages**
Push to GitHub, enable Pages, point to `/references/` folder.

**Option C: Self-hosted**
Serve the HTML file with any web server (Python, Node, Nginx, etc.)

## Architecture

The dashboard is built on a 5-layer system:

### Layer 1: Source Discovery
Define 50-100+ outlets with credibility ratings, categories, and access methods.
- **File:** `references/agi-outlet-list.json`
- **Your job:** Add/remove outlets, set bias ratings, categorize

### Layer 2: Data Collection
Daily cron job pulls from RSS feeds and APIs, deduplicates stories, stores raw data.
- **File:** `references/n8n-agi-monitoring-COMPLETE.json` (n8n workflow)
- **Your job:** Update RSS URLs, API keys, schedule

### Layer 3: Amplification Tracking
Track which voices (Twitter, LinkedIn, etc.) are amplifying each story.
- **Input:** Story URLs from Layer 2
- **Output:** Amplification counts, weighted reach, engagement metrics

### Layer 4: Accuracy Tracking
Score voice credibility based on historical prediction accuracy.
- **Input:** Past predictions, actual outcomes
- **Output:** Credibility rating (0-1 scale)

### Layer 5: Dashboard Integration
Render everything in a beautiful, real-time dashboard.
- **File:** `sample-dashboard-index.html`
- **Your job:** Customize colors, layout, branding

## Full Documentation

For complete implementation guide, customization templates, and deployment instructions, see **SKILL.md**.

## Data Schema

The dashboard expects articles in this format:
```json
{
  "id": "story-001",
  "headline": "Company X Raises $1B in Series C",
  "summary": "Company X announced...",
  "url": "https://example.com/story",
  "publishedAt": "2026-03-24T12:00:00Z",
  "sources": [
    {
      "outlet": "TechCrunch",
      "tier": 1,
      "url": "https://techcrunch.com/...",
      "publishedAt": "2026-03-24T12:00:00Z"
    }
  ],
  "amplification": {
    "totalMentions": 245,
    "topVoices": [
      {
        "name": "Key Voice",
        "followers": 500000,
        "engagement": 0.08,
        "credibility": 0.85
      }
    ]
  },
  "tags": ["funding", "startup"]
}
```

Full schema: See `references/agi-monitoring-data-schema.json`

## n8n Automation

Import `references/n8n-agi-monitoring-COMPLETE.json` into n8n to automate:
- ✅ Daily RSS feed polling
- ✅ Story deduplication
- ✅ Amplification tracking
- ✅ GitHub/disk updates
- ✅ Telegram alerts

**Setup (3 steps):**
1. Create n8n account (free tier works)
2. Create → Import from JSON → paste the workflow
3. Set environment variables (GitHub token, etc.)
4. Activate & deploy

## Customization Examples

### Change Topic to "Healthcare AI"
```javascript
const CONFIG = {
  topic: "Healthcare AI",
  title: "Healthcare Intelligence Dashboard",
  primaryColor: "#10b981",
  outlets: [...] // Update outlet list
};
```

### Change Brand Colors
```css
:root {
  --primary: #ff6b6b;  /* Your brand color */
  --accent: #ffd93d;   /* Accent color */
  --dark-bg: #1a1a2e;  /* Dark background */
}
```

### Add Custom Data Source
```javascript
fetch('your-api-endpoint.com/articles')
  .then(r => r.json())
  .then(data => renderDashboard(data));
```

## Deployment Options

| Platform | Cost | Setup Time | Recommendation |
|----------|------|-----------|-----------------|
| **Vercel** | Free | 5 min | Best for beginners |
| **GitHub Pages** | Free | 10 min | Best for open-source |
| **Railway** | $5-50/mo | 15 min | Best for n8n workflow |
| **Self-hosted** | 0 | 20 min | Best for control |

## Support & Docs

- **Full documentation:** See `SKILL.md`
- **Questions:** Open an issue on GitHub
- **Want to contribute?** Submit a PR

## License

MIT — Use this for anything. Credit is appreciated but not required.

## Credits

Built by [Sarah Evans](https://linkedin.com/in/prsarahevans) & Zen Media. Open-sourced March 2026.

---

**Ready to build your dashboard? Start with the 5-minute quick start above, or dive into SKILL.md for the full implementation guide.**
