# Market Pulse Agent — Product Requirements Document

**Version:** 1.0  
**Date:** April 24, 2026  
**Team:** SankarSubbayya + Team  
**Hackathon:** Ship to Production 2026

---

## Executive Summary

**Market Pulse Agent** is an autonomous AI agent that continuously monitors competitor websites, job postings, press releases, and market signals to generate real-time competitive intelligence briefs. It synthesizes raw web data into structured, cited insights and delivers them via voice, API, and published markdown reports.

**Primary Value:** Founders, PMs, and investors get hourly competitive intelligence without manual research.

**Time to Ship:** 1 day (MVP)  
**Target Users:** SaaS founders, product managers, investors, competitive intelligence teams

---

## Problem Statement

### Current State
- Competitive intelligence requires **manual research** across 10+ sources (websites, job boards, news, social)
- Research is **repetitive, time-consuming**, and hard to track changes over time
- Insights are **anecdotal**, not systematic or cited
- **No real-time alerts** when competitors make major moves (hiring, pricing changes, funding)
- Intelligence is **siloed** — hard to share across teams or integrate into workflows

### Consequences
- Founders miss market signals until competitors are weeks ahead
- PMs can't react quickly to competitive pricing moves
- Sales teams make calls without current competitor context
- No audit trail of when/why competitive changes happened

---

## Solution Overview

**Market Pulse Agent** automates competitive intelligence by:

1. **Continuously crawls** 3+ competitor websites, job boards, press releases (via Tinyfish)
2. **Transforms & normalizes** raw data into structured signals (via Nexla)
3. **Caches signals** to detect changes (via Redis)
4. **Stores historical snapshots** to track trends (via Ghost/TigerData)
5. **Federates all data** into one GraphQL schema (via WunderGraph Cosmo)
6. **Synthesizes insights** using Claude AI to analyze patterns
7. **Publishes intelligence briefs** as cited markdown + JSON
8. **Delivers voice summaries** via automated calls (Vapi)
9. **Orchestrates workflows** with scheduled crawls (via Insforge)
10. **Exposes API** for dashboard, integrations, webhooks (Insforge backend)

---

## Product Features

### Core Features (MVP)

#### 1. Competitor Crawler
- **Crawls 3 competitor websites** every 6 hours (configurable)
- **Extracts signals:**
  - Pricing pages (products, tiers, annual discounts)
  - Job postings (headcount growth, hiring spree signals)
  - Blog/news (product launches, announcements)
  - Social media mentions (sentiment, engagement)
- **Uses Tinyfish** for autonomous web agent crawling
- **Stores raw data** in Ghost/TigerData with timestamps

#### 2. Data Normalization Pipeline
- **Nexla transforms** competitor data into structured format:
  ```json
  {
    "competitor": "CompanyX",
    "signal_type": "hiring",
    "data": {
      "open_roles": 23,
      "departments": ["engineering", "sales", "product"],
      "trend": "up"
    },
    "timestamp": "2026-04-24T14:30:00Z",
    "source": "linkedin.com/jobs"
  }
  ```
- **Deduplication** via Redis to avoid duplicate alerts

#### 3. Competitive Intelligence Brief
- **Generates `cited.md`** report with:
  - 🔥 Top 3 competitor moves this week
  - 👥 Hiring trends (net new roles, growth rate)
  - 💰 Pricing changes (price drops, new tiers)
  - 📰 Press mentions (funding, partnerships, product launches)
  - 📊 Market signals (market share shifts, competitive positioning)
  - **Each fact is cited** with source URL
- **Example:**
  ```markdown
  # Market Intelligence — Week of Apr 22, 2026
  
  ## 🔥 Top Moves
  
  **CompanyX raised Series C ($50M)** — [source](https://techcrunch.com/...)
  - Signals: 3x funding velocity, entering upmarket
  
  **CompanyY dropped prices 30%** — [source](https://companyx.com/pricing)
  - Signals: Defensive move, margin pressure
  
  **CompanyZ hiring 12 engineers** — [source](https://linkedin.com/jobs)
  - Signals: Building new product vertical, R&D investment
  ```

#### 4. Voice Intelligence Summary
- **Vapi generates voice call** summarizing weekly brief
- **Automated call** to CEO/PM (optional)
- **Transcript** stored for reference
- **Example:** *"Market Pulse: CompanyX raised Series C, suggesting aggressive expansion. CompanyY dropped prices 30%, signaling margin pressure. You're hiring 2x faster than both. Recommend emphasizing value differentiation."*

#### 5. Data Federation via WunderGraph
- **WunderGraph Cosmo federates:**
  - Ghost/TigerData historical snapshots
  - Redis cached signals
  - Nexla-transformed competitor data
  - Your company API (optionally)
  - Market data APIs (Crunchbase, news APIs)
- **Single GraphQL schema** for agent to query
- **Smart routing:** Only fetch data agent needs
- **Analytics dashboard:** Show which signals queried most often
- **Distributed tracing:** Debug slow queries

#### 6. Agent Orchestration via Insforge
- **Insforge manages agent lifecycle:**
  - Schedules crawls every 6 hours
  - Monitors agent health + retries on failure
  - Stores agent state + reasoning
- **Insforge workflows:**
  - Trigger crawl → transform → analyze → publish
  - Manual trigger endpoint for urgent checks
- **Insforge API:**
  - Store/retrieve intelligence briefs
  - Query competitor signals
  - Webhook triggers

#### 7. API & Integration
- **REST API endpoints:**
  - `GET /briefs` — List all intelligence briefs
  - `GET /briefs/{id}` — Get single brief
  - `GET /competitors/{name}/signals` — Current signals for competitor
  - `POST /crawl` — Trigger manual crawl
  - `GET /health` — Agent health status
- **GraphQL endpoint** (via WunderGraph)
- **Webhook support** — Send brief to Slack/email on publish
- **Markdown export** — Download brief as PDF

#### 8. Dashboard
- **Real-time intelligence view**
  - Current competitor signals
  - Weekly brief (auto-generated)
  - Historical trends (price, headcount over time)
- **Alert settings**
  - Voice call on major moves
  - Slack notification
  - Email digest
- **Competitor comparison**
  - Side-by-side feature/pricing comparison
  - Headcount growth rate (linear vs exponential)
  - Job posting velocity

---

## User Stories

### User 1: Founder (CEO)
> "As a founder, I want to know when competitors raise funding or make major moves, so I can adjust my strategy in real-time."

**Acceptance Criteria:**
- [ ] Crawl detects competitor funding announcement within 1 hour
- [ ] Voice call alerts me (optional)
- [ ] Brief includes context (Series round, amount, implications)

### User 2: Product Manager
> "As a PM, I want to see competitor pricing changes and feature launches so I can prioritize my roadmap."

**Acceptance Criteria:**
- [ ] Pricing changes detected within 6 hours
- [ ] Dashboard shows before/after comparison
- [ ] Brief recommends counter-moves

### User 3: Sales Leader
> "As a sales leader, I want to give my reps the latest competitive positioning before calls, so they close faster."

**Acceptance Criteria:**
- [ ] Slack bot shares brief at start of day
- [ ] API returns competitor data for sales play-by-play
- [ ] Talking points generated from brief

### User 4: Investor
> "As an investor, I want to track market dynamics to find emerging competitors and understand portfolio company positioning."

**Acceptance Criteria:**
- [ ] See competitor hiring/funding trends
- [ ] Export brief as PDF for LP meetings
- [ ] Compare multiple companies in one view

---

## Success Metrics

### Launch Metrics (Day 1)
- [ ] Agent successfully crawls 3 competitors
- [ ] Generates first `cited.md` brief
- [ ] Voice summary delivered via Vapi
- [ ] API responds in <1sec
- [ ] Dashboard loads in <2sec

### MVP Metrics (Week 1)
- [ ] Detect pricing changes (100% accuracy)
- [ ] Detect job posting changes (95%+ accuracy)
- [ ] Generate brief in <30 seconds
- [ ] 0 false positive alerts
- [ ] SLA: 99% uptime for crawls

### Production Metrics (Future)
- [ ] Support 50+ competitors per customer
- [ ] Real-time crawling (sub-1-hour detection)
- [ ] Sentiment analysis on competitor mentions
- [ ] Predictive alerts (ML model predicts next moves)

---

## Technical Architecture

### Data Flow
```
┌──────────────────────────────────────────────────────────┐
│ Insforge Workflow Scheduler (every 6 hours)              │
└──────────────────┬───────────────────────────────────────┘
                   ↓
┌──────────────────────────────────────────────────────────┐
│ Market Pulse Agent (Claude-powered, via Insforge)        │
├──────────────────────────────────────────────────────────┤
│ 1. Tinyfish crawls competitors                           │
│ 2. Stores raw data → Ghost/TigerData                    │
│ 3. Nexla transforms & normalizes                        │
│ 4. Redis caches signals (dedupe)                        │
│ 5. Queries WunderGraph (federated schema)               │
│ 6. Claude analyzes patterns                              │
└──────────────────┬───────────────────────────────────────┘
                   ↓
        ┌──────────┴──────────┐
        ↓                     ↓
    Publish Brief        Voice Summary
    (cited.md)           (Vapi call)
        ↓                     ↓
   Insforge API         Phone transcript
                        (stored)
        ↓
   Dashboard / Integrations
```

### Technology Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| **Orchestration** | Insforge | Schedule crawls, manage agent state |
| **Web Crawling** | Tinyfish | Autonomous web agent for competitors |
| **Data Transform** | Nexla | Normalize competitor data |
| **Caching** | Redis | Dedupe, cache signals |
| **Historical Storage** | Ghost/TigerData | Snapshots + trend tracking |
| **API Federation** | WunderGraph Cosmo | GraphQL schema composition |
| **AI Synthesis** | Claude API (Opus) | Intelligence generation |
| **Voice** | Vapi | Text-to-speech briefs |
| **Backend** | Insforge API | Brief storage, webhooks |
| **Frontend** | React | Dashboard UI |

### Data Model

```typescript
// Brief
{
  id: string
  timestamp: Date
  competitors: CompetitorSignal[]
  topMoves: Move[]
  insights: string[]
  cited: Citation[]
  markdownUrl: string
}

// CompetitorSignal
{
  company: string
  signalType: "hiring" | "pricing" | "funding" | "press" | "social"
  value: any
  trend: "up" | "down" | "neutral"
  timestamp: Date
  source: string
}

// Move
{
  company: string
  description: string
  impact: "high" | "medium" | "low"
  category: "product" | "pricing" | "go-to-market" | "funding"
  cited: Citation
}

// Citation
{
  source: string
  url: string
  timestamp: Date
  confidence: number // 0-1
}
```

---

## User Flows

### Flow 1: Automated Daily Intelligence
```
6:00 AM → Insforge triggers crawl
  ↓
Agent crawls 3 competitors (Tinyfish)
  ↓
Transforms data (Nexla)
  ↓
Stores in Ghost/TigerData + Redis
  ↓
Queries WunderGraph (all data)
  ↓
Claude analyzes patterns
  ↓
Generates cited.md brief
  ↓
Stores in Insforge API
  ↓
Optional: Vapi calls CEO with voice summary
  ↓
Dashboard shows brief + highlights
  ↓
Slack webhook notifies team
```

### Flow 2: Manual Urgent Check
```
CEO: "Did CompanyX do anything today?"
  ↓
POST /crawl endpoint (Insforge)
  ↓
Trigger immediate crawl (skip schedule)
  ↓
Transform + analyze
  ↓
Return brief in <30 seconds
  ↓
Voice call with summary (optional)
```

### Flow 3: Sales Integration
```
Sales rep in Slack: "@MarketPulse CompanyX"
  ↓
Slack bot queries Insforge API
  ↓
Returns latest CompanyX signals + talking points
  ↓
Rep uses in call preparation
```

---

## Out of Scope (MVP)

- ❌ Sentiment analysis (Phase 2)
- ❌ ML-based predictive alerts (Phase 3)
- ❌ Multi-language support (Phase 2)
- ❌ White-label / SaaS dashboard (Phase 4)
- ❌ Email/SMS alerts (Phase 2, Slack is primary)
- ❌ Integrations beyond Slack (Phase 2)
- ❌ Custom report generation (Phase 2)

---

## Timeline (1-Day Hackathon)

| Phase | Hours | Task | Owner |
|-------|-------|------|-------|
| **Setup** | 0-1 | Insforge + WunderGraph + Tinyfish setup | Team |
| **Crawlers** | 1-3 | Tinyfish crawlers for 3 competitors | Developer 1 |
| **Transform** | 2-4 | Nexla pipeline + Redis caching | Developer 2 |
| **Agent** | 3-5 | Claude agent via Insforge + WunderGraph | Developer 1 |
| **Output** | 4-6 | Generate `cited.md` brief + voice summary | Developer 2 |
| **API & Dashboard** | 5-7 | Insforge API endpoints + React dashboard | Developer 3 |
| **Workflow & Testing** | 6-7 | Schedule crawls, test end-to-end | Team |
| **Polish & Demo** | 7-8 | README, demo script, deployment | Team |

---

## Success Criteria for Hackathon

✅ **Must Have (MVP):**
- [ ] Crawl 3 competitor sites (Tinyfish)
- [ ] Transform data (Nexla)
- [ ] Generate `cited.md` brief with citations
- [ ] Voice summary via Vapi
- [ ] Scheduled crawls via Insforge
- [ ] API for briefs
- [ ] Working demo

✅ **Should Have (High Impact):**
- [ ] WunderGraph GraphQL federation
- [ ] Cosmo analytics dashboard
- [ ] Slack integration
- [ ] Dashboard UI
- [ ] Webhook support

✅ **Nice to Have:**
- [ ] Manual crawl trigger endpoint
- [ ] Competitor comparison view
- [ ] Historical trend visualization
- [ ] Email export

---

## Competitive Analysis

| Product | Market | Advantages | Disadvantages |
|---------|--------|------------|-----------------|
| **Market Pulse (Ours)** | Founders, PMs | Real-time, voice, cited, AI-native | New, MVP stage |
| **CB Insights** | Enterprise | Comprehensive, historical | $10k+/yr, slow |
| **Competitor.com** | E-commerce | Real-time pricing | Limited to retail |
| **Semrush** | Marketing | SEO + content intel | Expensive, broad |
| **LinkedIn Sales Navigator** | Sales | Hiring signals | Not designed for intel |

**Our Advantage:** AI-powered synthesis + voice delivery + real-time federation

---

## Go-to-Market (Post-Hackathon)

### Phase 1: Founder/PM Community (Month 1)
- Product Hunt launch
- Twitter/LinkedIn GTM community
- Slack communities (indie hackers, founders)
- Target: 100 beta users

### Phase 2: Sales Enablement (Month 2-3)
- Pitch to sales teams
- CRM integrations (Salesforce, HubSpot)
- Slack/Teams native apps
- Target: 20 paying customers ($500/mo)

### Phase 3: Enterprise (Month 4+)
- Compliance certifications (SOC 2)
- Multi-company dashboards
- Advanced analytics
- Target: Enterprise deals ($5k+/mo)

---

## Financial Projections

### Pricing (Post-Hackathon)
- **Startup Plan:** $99/mo (5 competitors)
- **Growth Plan:** $499/mo (50 competitors, Slack sync)
- **Enterprise:** Custom (100+ competitors, SSO, SLA)

### Year 1 Revenue Forecast
- Month 3: 20 customers @ $500/mo = $10k MRR
- Month 6: 50 customers @ $500/mo = $25k MRR
- Month 12: 150 customers @ $500/mo = $75k MRR
- **ARR: $900k**

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| **Crawl detection** | Rotate user agents, respect robots.txt, limit frequency |
| **Data accuracy** | Human review of top 10 briefs, confidence scoring |
| **Voice fatigue** | Optional alerts, only on "high" impact moves |
| **Competitor data lag** | Sub-6-hour crawl interval, real-time webhooks where available |
| **API downtime** | 99.9% SLA via Insforge, failover to backup crawlers |

---

## Appendix: Competitor Crawl Strategy

### Target Competitors (Examples)
1. **Company A** (direct competitor)
   - Website: www.companya.com (pricing, blog, announcements)
   - LinkedIn jobs: linkedin.com/company/companya/jobs
   - Twitter: @companya

2. **Company B** (indirect competitor)
   - Website: www.companyb.com
   - Product Hunt: producthunt.com/@companyb
   - GitHub releases: github.com/companyb/releases

3. **Company C** (emerging threat)
   - Crunchbase: crunchbase.com/company/companyc
   - Twitter: @companyc
   - Blog: companyc.io/blog

### Signals Extracted
| Source | Signals |
|--------|---------|
| **Pricing page** | Price, tiers, annual discounts, enterprise pricing |
| **Job board** | Open roles, departments, headcount growth |
| **Blog** | Product launches, updates, partnerships, technical posts |
| **Twitter** | Announcements, sentiment, engagement |
| **Press** | Funding, hires, partnerships, customer wins |
| **Crunchbase** | Funding rounds, investor backing, exits |

---

## Approval & Sign-Off

| Role | Name | Sign-Off | Date |
|------|------|----------|------|
| Product | Team Lead | ☐ | 2026-04-24 |
| Engineering | Dev Lead | ☐ | 2026-04-24 |
| Design | Designer | ☐ | 2026-04-24 |

---

**Next Step:** Engineering kickoff (Hour 0, Start coding now!)
