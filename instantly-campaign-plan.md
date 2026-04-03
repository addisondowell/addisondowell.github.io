# Instantly Campaign Setup Plan

## Objective
Fully map our Instantly account and ensure every uploaded lead is allocated to a campaign whose sole purpose is **booking meetings**. Two campaign archetypes exist:

| Type | Goal | Mechanism |
|------|------|-----------|
| **Direct Ask** | Book a meeting from the email itself | Clear CTA → calendar link |
| **Interest Solicitation** | Surface intent, then convert via reply | Offer value (e.g., custom competitive report) → qualify via reply → book |

---

## Phase 1: Account Audit & Lead Inventory

### 1.1 Export Full Lead List
- Export all contacts currently uploaded to Instantly (CSV).
- Record: email, name, company, domain, campaign assignment (if any), status (contacted / not contacted / replied / bounced).

### 1.2 Map Existing Campaigns
For every campaign currently in the account, document:

| Field | Notes |
|-------|-------|
| Campaign name | |
| Status (active / paused / draft) | |
| Total leads assigned | |
| Leads contacted | |
| Open rate | |
| Reply rate | |
| Positive reply rate | |
| Meetings booked (if tracked) | |
| Sequence length (# of steps) | |
| Primary CTA type (direct ask vs. interest) | |

### 1.3 Identify Orphan Leads
- Leads uploaded but **not assigned** to any campaign.
- Leads in **paused/dead campaigns** that were never contacted or never replied.
- These are your reallocation pool.

---

## Phase 2: Campaign Architecture

### 2.1 Campaign Naming Convention
```
[Type]-[Vertical]-[Offer]-[Version]
```
Examples:
- `DA-SaaS-Demo-v1` (Direct Ask, SaaS vertical, demo offer, version 1)
- `IS-Fintech-CompReport-v2` (Interest Solicitation, Fintech, competitive report, version 2)

### 2.2 Direct Ask Campaigns
**Goal:** Get a meeting booked directly from the email sequence.

Sequence structure (3-4 steps):
1. **Email 1 (Day 0):** Personalized opener → pain point → direct CTA (calendar link or "reply with a time").
2. **Email 2 (Day 3):** Short follow-up. Reference E1. Add one proof point / case study.
3. **Email 3 (Day 7):** Different angle. Social proof or specific metric.
4. **Email 4 (Day 14):** Breakup email. Light, give them an easy out, but restate value.

Key variables to test:
- Subject line (question vs. statement vs. personalized)
- CTA format (calendar link vs. "reply yes")
- Pain point framing
- Proof point type (metric vs. testimonial vs. case study)

### 2.3 Interest Solicitation Campaigns
**Goal:** Offer something valuable to surface intent, then convert responders.

Primary offer: **Custom competitive analysis report** (automated if possible).

Sequence structure (3-4 steps):
1. **Email 1 (Day 0):** "We put together a competitive landscape report for [Company] — want me to send it over?"
2. **Email 2 (Day 3):** Short nudge. Mention one specific insight from the report to create curiosity.
3. **Email 3 (Day 7):** Different angle — frame the report as something their competitors are already seeing.
4. **Email 4 (Day 14):** Breakup. Offer the report one last time.

Automation path for custom reports:
- Pull competitor data via APIs (e.g., SimilarWeb, BuiltWith, LinkedIn, Crunchbase).
- Template a 1-2 page PDF per prospect.
- Attach or link in the initial email.
- If automation is too heavy, start with a **semi-automated** version: template with manual fill-in of 2-3 key data points.

Key variables to test:
- Report offer framing (competitive analysis vs. market positioning vs. benchmarking)
- Specificity level (generic industry vs. named competitors)
- Delivery mechanism (PDF attachment vs. link vs. "reply and I'll send")

---

## Phase 3: Lead Allocation

### 3.1 Segmentation Criteria
Segment all leads before assigning to campaigns:

| Segment Dimension | Options |
|-------------------|---------|
| **Vertical / Industry** | SaaS, Fintech, Healthcare, etc. |
| **Company Size** | SMB (<50), Mid-market (50-500), Enterprise (500+) |
| **Title / Seniority** | C-suite, VP, Director, Manager |
| **Prior engagement** | Fresh (never contacted), Re-engagement (contacted, no reply), Warm (replied but no meeting) |
| **Geography** | US, EU, APAC, etc. |

### 3.2 Allocation Rules
1. **Fresh leads** → Split test between Direct Ask and Interest Solicitation (50/50 or as sample size allows).
2. **Re-engagement leads** → Interest Solicitation (they ignored Direct Ask before; lead with value).
3. **Warm leads** → Direct Ask with stronger personalization (they've already shown some interest).
4. **Bounced leads** → Remove. Do not reallocate.
5. **No lead should be unassigned.** Every valid lead belongs to exactly one active campaign.

### 3.3 Deduplication & Hygiene
- Deduplicate by email address across all campaigns.
- Remove catch-all / role-based emails (info@, sales@, support@).
- Verify deliverability (use Instantly's built-in or a tool like MillionVerifier).

---

## Phase 4: Execution & Measurement

### 4.1 Launch Sequence
1. Pause all existing campaigns (clean slate).
2. Export all leads.
3. Segment and allocate per Phase 3 rules.
4. Create new campaigns per Phase 2 architecture.
5. Upload allocated leads to respective campaigns.
6. Set sending schedules (respect Instantly's warm-up and daily limits).
7. Activate campaigns in batches (don't launch everything at once — stagger by 1-2 days).

### 4.2 KPIs to Track
| Metric | Target | Notes |
|--------|--------|-------|
| Open rate | >50% | Subject line quality indicator |
| Reply rate | >5% | Message-market fit indicator |
| Positive reply rate | >2% | Offer quality indicator |
| Meeting booked rate | >1% | End-to-end conversion |
| Bounce rate | <3% | List hygiene indicator |

### 4.3 Reporting Cadence
- **Daily:** Check for replies, bounces, and deliverability issues.
- **Weekly:** Update the learnings tracker (see `instantly-learnings.md`). Compare campaign variants.
- **Bi-weekly:** Make allocation and copy changes based on data.
- **Monthly:** Full retrospective. Archive losing variants. Scale winning ones.

---

## Phase 5: Bayesian Optimization Loop

See `instantly-learnings.md` for the full framework. The short version:

1. **Hypothesize** which variable matters most (subject line? offer? vertical?).
2. **Test** with sufficient sample size (minimum ~200 sends per variant for reply rate signal).
3. **Update** your priors based on observed data.
4. **Exploit** high-confidence winners. Continue exploring uncertain variables.
5. **Document** every test and outcome in the learnings tracker.

The goal is to **converge on a repeatable, high-conversion playbook** by systematically eliminating low-signal variables and doubling down on what works.
