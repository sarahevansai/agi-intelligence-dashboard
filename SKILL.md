# AGI Intelligence Dashboard Skill

**Skill name:** `agi-dashboard`  
**Version:** 1.0.0  
**Author:** Kai (AI Chief of Staff)  
**Created:** 2026-03-24

---

## Description

Build and deploy **real-time intelligence dashboards** for any topic — AGI news, Fintech, Healthcare AI, Startup Funding, or any domain you monitor. The system watches 100+ outlets, tracks news amplification across social platforms, scores leadership credibility, and renders a live frontend dashboard with a ticker, news cards, and data visualizations.

**Original implementation:** [asksarah.ai](https://asksarah.ai) AGI Positioning Dashboard  
**Adapts to:** Any topic with an RSS feed or API data source

---

## Trigger Phrases

Use this skill when you hear:
- "agi dashboard"
- "intelligence dashboard"
- "news monitoring dashboard"
- "monitoring dashboard"
- "track amplification"
- "build a dashboard for [topic]"
- "news tracker"
- "credibility dashboard"

---

## What This Skill Produces

When invoked, this skill generates or assists with:

1. **A fully-functional HTML dashboard** (`index.html`) with:
   - Live news ticker (scrolling headlines)
   - News cards with outlet logo, headline, summary, amplification score
   - Credibility/accuracy tracking panel
   - Mobile-responsive layout
   - Configurable color themes

2. **A data pipeline** (n8n or custom) that:
   - Polls RSS feeds + APIs on a schedule
   - Enriches articles with social mention counts
   - Scores outlets for credibility
   - Outputs structured JSON to your dashboard

3. **Configuration files** for:
   - Outlet list (which sources to monitor)
   - Data schema (how articles are structured)
   - Theme settings (colors, branding)

---

## Architecture: The 5 Data Layers

```
┌─────────────────────────────────────────────────────────────┐
│                  INTELLIGENCE DASHBOARD                      │
│                                                             │
│  Layer 5: Dashboard Integration (Frontend Rendering)        │
│     ↑                                                       │
│  Layer 4: Accuracy Tracking (Credibility Scoring)           │
│     ↑                                                       │
│  Layer 3: Amplification Tracking (Social Mentions)          │
│     ↑                                                       │
│  Layer 2: Data Collection (RSS/API Polling)                 │
│     ↑                                                       │
│  Layer 1: Source Discovery (Outlet Definitions)             │
└─────────────────────────────────────────────────────────────┘
```

### Layer 1: Source Discovery
**What:** Define which outlets/sources to monitor  
**Input:** Manual curation + auto-discovery  
**Output:** `outlets.json` — list of sources with metadata  
**Tools:** Manual editing, optional web scraping for discovery  

Each outlet entry includes:
- `id`, `name`, `url`, `rss_url`
- `category` (e.g., "tech", "mainstream", "trade")
- `credibility_score` (1–100, manually set or ML-derived)
- `logo_url`
- `tier` (1 = top-tier, 2 = mid-tier, 3 = niche)

---

### Layer 2: Data Collection
**What:** Poll RSS feeds and APIs on a schedule, normalize to unified schema  
**Input:** `outlets.json`  
**Output:** `articles.json` — normalized article objects  
**Tools:** n8n (recommended), cron + Node.js, or Python scheduler  
**Cadence:** Every 15–30 minutes recommended  

Each article is normalized to the shared data schema (see `references/agi-monitoring-data-schema.json`).

---

### Layer 3: Amplification Tracking
**What:** Enrich articles with social signal data  
**Input:** Article URL + headline  
**Output:** `amplification_score` per article  
**Tools:** Twitter/X API, Reddit API, Brandwatch, Mention.com  

Amplification score = weighted sum of:
- Twitter/X mentions of URL or headline keywords (40%)
- Reddit upvotes/comments (20%)
- LinkedIn shares (20%)
- News pick-ups (other outlets linking back) (20%)

---

### Layer 4: Accuracy Tracking
**What:** Score each outlet's predictive credibility over time  
**Input:** Historical article outcomes + outlet metadata  
**Output:** `credibility_score` per outlet (dynamic, updates monthly)  
**Tools:** Custom scoring script or manual review  

Credibility factors:
- Historical accuracy rate (corrections issued vs. articles published)
- Domain authority
- Editorial standards rating (manual)
- Bias rating (AllSides, Ad Fontes)

---

### Layer 5: Dashboard Integration
**What:** Render all data in a beautiful, real-time frontend  
**Input:** `articles.json`, `outlets.json`, `config.json`  
**Output:** Live HTML dashboard  
**Tools:** Vanilla HTML/CSS/JS (no framework needed), optional React  
**Hosting:** Vercel, GitHub Pages, Netlify, self-hosted  

---

## Quick Start: Build Your First Dashboard in 30 Minutes

### Prerequisites
- Node.js 18+ installed
- A free Vercel or GitHub Pages account
- 3 RSS feed URLs from outlets you want to monitor

### Step 1: Clone the reference implementation (5 min)
```bash
# Create your project folder
mkdir my-topic-dashboard
cd my-topic-dashboard

# Copy reference files from this skill
cp ~/.openclaw/workspace/skills/agi-dashboard/references/sample-dashboard-index.html ./index.html
cp ~/.openclaw/workspace/skills/agi-dashboard/references/agi-outlet-list.json ./outlets.json
cp ~/.openclaw/workspace/skills/agi-dashboard/references/agi-monitoring-data-schema.json ./schema.json
```

### Step 2: Customize your outlet list (10 min)
Edit `outlets.json` — replace AGI outlets with your topic's outlets.

```json
// Change from AGI outlets...
{ "name": "MIT Technology Review", "topic": "agi" }

// ...to your topic
{ "name": "TechCrunch", "topic": "fintech" }
{ "name": "Financial Times", "topic": "fintech" }
{ "name": "Finextra", "topic": "fintech" }
```

See `references/agi-outlet-list.json` for full format and 100+ example outlets.

### Step 3: Configure your dashboard (5 min)
Edit the `CONFIG` block in `index.html`:

```javascript
const CONFIG = {
  topic: "Fintech News",           // Change this
  subtitle: "Real-time intelligence",
  primaryColor: "#0066FF",         // Your brand color
  accentColor: "#00C2A8",
  dataUrl: "./articles.json",      // Your data source URL
  refreshInterval: 300000,         // 5 minutes
  maxCards: 12,
  showAmplification: true,
  showCredibility: true
};
```

### Step 4: Add your first data (5 min)
Create a minimal `articles.json` with 5 test articles:

```json
[
  {
    "id": "001",
    "headline": "Fintech funding hits record high in Q1 2026",
    "outlet": "TechCrunch",
    "url": "https://techcrunch.com/example",
    "published_at": "2026-03-24T10:00:00Z",
    "summary": "Venture capital poured $4.2B into fintech startups...",
    "amplification_score": 87,
    "credibility_score": 92,
    "category": "funding",
    "logo_url": "https://techcrunch.com/favicon.ico"
  }
]
```

### Step 5: Deploy (5 min)

**Option A: GitHub Pages**
```bash
git init
git add .
git commit -m "Initial dashboard"
gh repo create my-fintech-dashboard --public
git push -u origin main
# Enable GitHub Pages in repo Settings → Pages → main branch
```

**Option B: Vercel (fastest)**
```bash
npx vercel --prod
# Follow prompts. Dashboard live in ~60 seconds.
```

---

## Customization Templates

### 1. Changing the Topic

**Global find/replace in `index.html`:**
```
"AGI" → "Fintech"
"Artificial General Intelligence" → "Financial Technology"
"#6C63FF" → "#0066FF"    (purple → blue)
```

**In `outlets.json`:**
```json
{
  "topic_config": {
    "name": "Fintech News Dashboard",
    "keywords": ["fintech", "neobank", "payment", "DeFi", "crypto", "lending"],
    "exclude_keywords": ["gaming", "sports"],
    "language": "en"
  }
}
```

### 2. Color Theme Customization

```css
/* In index.html <style> section, find :root and update: */
:root {
  --primary: #6C63FF;      /* Main brand color */
  --accent: #FF6B6B;       /* Highlight/alert color */
  --bg-dark: #0A0A0F;      /* Background */
  --bg-card: #13131A;      /* Card background */
  --text-primary: #FFFFFF; /* Primary text */
  --text-secondary: #8B8B9E; /* Secondary text */
  --border: #1E1E2E;       /* Border color */
  --success: #00C2A8;      /* Positive indicator */
  --warning: #FFB347;      /* Warning indicator */
}
```

**Pre-built themes:**

| Theme | Primary | Accent | Use For |
|-------|---------|--------|---------|
| AGI (default) | `#6C63FF` | `#FF6B6B` | AI/Tech |
| Fintech | `#0066FF` | `#00C2A8` | Finance |
| Healthcare | `#00A878` | `#FF6B9D` | Health/Bio |
| Startup | `#FF6B35` | `#FFD23F` | Venture/Funding |
| Government | `#1B4F72` | `#2ECC71` | Policy/Civic |

### 3. Adding a New Data Layer

To add a new data source (e.g., a custom API):

```javascript
// In your n8n workflow or data fetcher:
async function fetchCustomSource(config) {
  const response = await fetch(config.api_url, {
    headers: { 'Authorization': `Bearer ${config.api_key}` }
  });
  const data = await response.json();
  
  // Transform to standard schema
  return data.items.map(item => ({
    id: item.id,
    headline: item.title,
    outlet: config.outlet_name,
    url: item.link,
    published_at: new Date(item.date).toISOString(),
    summary: item.description?.slice(0, 200),
    amplification_score: null,  // Enriched in Layer 3
    credibility_score: config.credibility_score,
    category: config.category,
    logo_url: config.logo_url
  }));
}
```

---

## Implementation Guide: Full Setup

### Layer 2 Deep Dive: n8n Workflow Setup

See `references/n8n-agi-monitoring-COMPLETE.json` for the complete n8n workflow export.

**To import:**
1. Open your n8n instance
2. Click "New Workflow" → "Import from JSON"
3. Paste contents of `n8n-agi-monitoring-COMPLETE.json`
4. Update credentials (RSS feeds don't need creds; APIs do)
5. Set schedule trigger to every 30 minutes
6. Activate

**Key n8n nodes used:**
- **Schedule Trigger** — fires every 30 min
- **RSS Feed** — one per outlet (or loop through outlet list)
- **HTTP Request** — for API-based sources
- **Function** — normalize to standard schema
- **Merge** — combine all sources
- **Sort** — by `published_at` desc
- **Write Binary File** / **HTTP Request (POST)** — write to your hosting

**Manual alternative (no n8n):**

```bash
# Simple bash poller (runs via cron every 30 min)
# crontab: */30 * * * * /path/to/fetch-articles.sh

#!/bin/bash
node /path/to/fetch-articles.js > /var/www/dashboard/articles.json
```

```javascript
// fetch-articles.js (Node.js, no dependencies)
const https = require('https');
const { parseStringPromise } = require('xml2js'); // npm install xml2js

const OUTLETS = require('./outlets.json').outlets;

async function fetchRSS(url) {
  return new Promise((resolve, reject) => {
    https.get(url, (res) => {
      let data = '';
      res.on('data', chunk => data += chunk);
      res.on('end', () => resolve(data));
      res.on('error', reject);
    });
  });
}

async function main() {
  const articles = [];
  
  for (const outlet of OUTLETS) {
    if (!outlet.rss_url) continue;
    try {
      const xml = await fetchRSS(outlet.rss_url);
      const parsed = await parseStringPromise(xml);
      const items = parsed.rss?.channel?.[0]?.item || [];
      
      for (const item of items.slice(0, 5)) {
        articles.push({
          id: `${outlet.id}-${Date.now()}`,
          headline: item.title?.[0] || '',
          outlet: outlet.name,
          url: item.link?.[0] || '',
          published_at: new Date(item.pubDate?.[0]).toISOString(),
          summary: (item.description?.[0] || '').replace(/<[^>]*>/g, '').slice(0, 200),
          amplification_score: Math.floor(Math.random() * 100), // Replace with real data
          credibility_score: outlet.credibility_score,
          category: outlet.category,
          logo_url: outlet.logo_url
        });
      }
    } catch (err) {
      console.error(`Failed to fetch ${outlet.name}:`, err.message);
    }
  }
  
  // Sort by date, newest first
  articles.sort((a, b) => new Date(b.published_at) - new Date(a.published_at));
  
  console.log(JSON.stringify(articles.slice(0, 50), null, 2));
}

main();
```

### Layer 3 Deep Dive: Amplification Tracking

**Option A: Twitter/X API (paid, ~$100/mo)**
```javascript
async function getTwitterAmplification(headline, url) {
  const query = encodeURIComponent(`"${headline.slice(0, 50)}" OR url:"${url}"`);
  const response = await fetch(
    `https://api.twitter.com/2/tweets/search/recent?query=${query}&max_results=100`,
    { headers: { 'Authorization': `Bearer ${TWITTER_BEARER_TOKEN}` } }
  );
  const data = await response.json();
  return data.meta?.result_count || 0;
}
```

**Option B: Free proxy signal (no API needed)**
```javascript
// Use Hacker News search API (free) as a proxy signal
async function getHNAmplification(headline) {
  const query = encodeURIComponent(headline.split(' ').slice(0, 5).join(' '));
  const response = await fetch(
    `https://hn.algolia.com/api/v1/search?query=${query}&numericFilters=points>10`
  );
  const data = await response.json();
  const points = data.hits?.reduce((sum, h) => sum + (h.points || 0), 0) || 0;
  return Math.min(100, Math.round(points / 5)); // Normalize to 0-100
}
```

### Layer 4 Deep Dive: Credibility Scoring

```javascript
// Credibility score formula (0-100)
function calculateCredibilityScore(outlet) {
  const weights = {
    domain_authority: 0.30,    // Moz DA or Ahrefs DR (0-100)
    editorial_standard: 0.25,  // Manual score: 1=tabloid, 100=Reuters
    bias_rating: 0.20,         // AllSides: 0=extreme, 100=center
    correction_rate: 0.15,     // Lower corrections = higher score
    age_years: 0.10            // Older outlets score higher (normalized)
  };
  
  return Math.round(
    outlet.domain_authority * weights.domain_authority +
    outlet.editorial_standard * weights.editorial_standard +
    (100 - outlet.bias_rating) * weights.bias_rating +
    (100 - outlet.correction_rate) * weights.correction_rate +
    Math.min(100, outlet.age_years * 5) * weights.age_years
  );
}
```

---

## Deployment Instructions

### Vercel (Recommended — free tier works)

```bash
# Install Vercel CLI
npm install -g vercel

# From your dashboard directory:
vercel --prod

# For automatic redeployment when data updates:
# 1. Push to GitHub
# 2. Connect repo in Vercel dashboard
# 3. Set up GitHub Action to commit updated articles.json on schedule
```

**`vercel.json` config:**
```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }],
  "headers": [
    {
      "source": "/articles.json",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=300" },
        { "key": "Access-Control-Allow-Origin", "value": "*" }
      ]
    }
  ]
}
```

### GitHub Actions Auto-Update

```yaml
# .github/workflows/update-data.yml
name: Update Dashboard Data
on:
  schedule:
    - cron: '*/30 * * * *'  # Every 30 minutes
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install xml2js
      - run: node fetch-articles.js > articles.json
      - uses: stefanzweifel/git-auto-commit-action@v4
        with:
          commit_message: "chore: update articles data"
          file_pattern: articles.json
```

### Self-Hosted (VPS/Raspberry Pi)

```bash
# Install dependencies
sudo apt-get install nginx nodejs npm
npm install -g pm2

# Set up cron for data fetching
crontab -e
# Add: */30 * * * * cd /var/www/dashboard && node fetch-articles.js > articles.json

# Start nginx to serve the dashboard
sudo cp nginx.conf /etc/nginx/sites-available/dashboard
sudo ln -s /etc/nginx/sites-available/dashboard /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```

```nginx
# nginx.conf
server {
    listen 80;
    server_name yourdomain.com;
    root /var/www/dashboard;
    index index.html;
    
    location /articles.json {
        add_header Cache-Control "public, max-age=300";
        add_header Access-Control-Allow-Origin "*";
    }
    
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

---

## Files in This Skill

```
skills/agi-dashboard/
├── SKILL.md                    ← You are here
└── references/
    ├── agi-outlet-list.json              ← 100+ monitored outlets
    ├── agi-monitoring-data-schema.json   ← Full data schema
    ├── n8n-agi-monitoring-COMPLETE.json  ← n8n workflow export
    └── sample-dashboard-index.html       ← Reference implementation
```

---

## Adapting to a New Topic: Checklist

- [ ] Edit `outlets.json` → replace outlets with your topic's sources
- [ ] Update `CONFIG.topic` in `index.html`
- [ ] Update `CONFIG.keywords` (used for relevance filtering)
- [ ] Update color theme in `:root` CSS vars
- [ ] Update logo/branding in `<header>`
- [ ] Update ticker title text
- [ ] Test with 5 manual articles in `articles.json`
- [ ] Set up data fetcher (n8n or cron script)
- [ ] Deploy to Vercel or GitHub Pages
- [ ] Set up GitHub Action for auto-updates

---

## Topic Examples

| Topic | Example Outlets | Keywords | Theme Color |
|-------|----------------|----------|-------------|
| AGI/AI | MIT Tech Review, The Information, Wired | "AGI", "LLM", "foundation model" | `#6C63FF` |
| Fintech | Finextra, The Block, Financial Times | "neobank", "DeFi", "payment" | `#0066FF` |
| Healthcare AI | STAT News, Fierce Healthcare, MedCity | "digital health", "FDA", "clinical AI" | `#00A878` |
| Startup Funding | TechCrunch, Crunchbase, PitchBook | "Series A", "raised", "valuation" | `#FF6B35` |
| Cybersecurity | Krebs on Security, Dark Reading, CISA | "breach", "vulnerability", "zero-day" | `#E74C3C` |
| Climate Tech | CleanTechnica, GreenBiz, Canary Media | "carbon", "renewable", "net zero" | `#27AE60` |

---

## Support & Maintenance

- **Data freshness:** articles.json should update every 15–30 min
- **Outlet list review:** Quarterly — add/remove based on relevance
- **Credibility scores:** Review monthly; update if outlets change editorial standards
- **Social API costs:** Twitter/X API ~$100/mo; Reddit free; HN free proxy available

---

*Skill built by Kai for the asksarah.ai AGI Dashboard. Adapt freely.*
