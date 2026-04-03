# Instantly Outreach Strategy & Learnings

> **Owner:** Addison C. Dowell
> **Last Updated:** 2026-04-03
> **Status:** DRAFT — Pending review before launch

---

## Table of Contents

1. [Strategic Priorities](#strategic-priorities)
2. [Target Segments & ICP Definitions](#target-segments--icp-definitions)
3. [Campaign Architecture](#campaign-architecture)
4. [Lead Allocation Framework](#lead-allocation-framework)
5. [Zenture Lead Handling](#zenture-lead-handling)
6. [Evaluation Rubrics](#evaluation-rubrics)
7. [Sequence Playbooks](#sequence-playbooks)
8. [Deliverability & Infrastructure](#deliverability--infrastructure)
9. [Performance Benchmarks](#performance-benchmarks)
10. [Learnings Log](#learnings-log)

---

## Strategic Priorities

These two directives override all other tactical decisions:

### 1. No New Lab Pursuit
- **We are not chasing labs** — maintain and service existing lab relationships only.
- Existing lab contacts remain in their current campaigns; no new lab-focused list building or prospecting.
- If a lab lead comes inbound, route to existing campaign infrastructure. Do not spin up new lab campaigns.

### 2. Lower-End Enterprise is the Primary Target
- Shift targeting from SMB/mid-market toward the **lower end of enterprise** (500–2,500 employees, $50M–$500M revenue).
- These organizations have budget for automation/AI but are underserved by the big consultancies and hungry for custom solutions.
- They are large enough to have operational pain but small enough to move fast on tooling decisions.

---

## Target Segments & ICP Definitions

### Segment A: Lower Enterprise — Operations & Process Leaders
| Attribute | Criteria |
|---|---|
| Company Size | 500–2,500 employees |
| Revenue | $50M–$500M |
| Industries | Manufacturing, logistics, financial services, healthcare admin, professional services, insurance |
| Target Roles | VP/Director of Operations, Chief Operating Officer, VP of Process Improvement, Head of Business Transformation |
| Pain Signals | Manual workflows, legacy system complaints, recent ERP migration, hiring freezes (doing more with less) |
| Disqualifiers | Companies with existing enterprise AI contracts (Palantir, C3.ai, etc.), companies in active M&A |

### Segment B: Lower Enterprise — Technology & Digital Leaders
| Attribute | Criteria |
|---|---|
| Company Size | 500–2,500 employees |
| Revenue | $50M–$500M |
| Industries | Same as Segment A + SaaS, e-commerce, media |
| Target Roles | CTO, VP of Engineering, Director of IT, Head of Digital Transformation, VP of Data & Analytics |
| Pain Signals | Tech debt complaints, scaling challenges, "AI strategy" language in job postings, recent cloud migration |
| Disqualifiers | Pure dev shops, companies already building AI internally (check for ML engineer headcount) |

### Segment C: Lower Enterprise — Revenue & GTM Leaders
| Attribute | Criteria |
|---|---|
| Company Size | 500–2,500 employees |
| Revenue | $50M–$500M |
| Industries | B2B SaaS, professional services, financial services, insurance |
| Target Roles | CRO, VP of Sales, VP of Revenue Operations, Director of Marketing Operations |
| Pain Signals | CRM bloat, manual reporting, scaling outbound, lead scoring gaps |
| Disqualifiers | Companies with <12 months runway, companies already deep into Salesforce Einstein or HubSpot AI |

### Segment Z: Zenture-Sourced Leads
| Attribute | Criteria |
|---|---|
| Company Size | Varies — Zenture client base |
| Source | Zenture-provided lead lists, referrals, and warm intros |
| Handling | See [Zenture Lead Handling](#zenture-lead-handling) section |
| Priority | High — these are relationship leads and must be treated with care |

---

## Campaign Architecture

### Naming Convention
```
[Segment]-[Role Cluster]-[Angle]-[Version]
```
Examples:
- `A-OpsLeaders-ProcessAutomation-v1`
- `B-TechLeaders-AIStrategy-v1`
- `C-RevLeaders-CRMAutomation-v1`
- `Z-Zenture-WarmIntro-v1`

### Campaign-to-Segment Mapping

Each segment gets **dedicated campaigns** — never mix segments in a single campaign. This ensures:
- Clean attribution and performance tracking per ICP
- Tailored messaging that speaks to role-specific pain
- No deliverability cross-contamination between warm (Zenture) and cold leads

### Campaign Limits
- **Max leads per campaign:** 500 (start at 200, scale if reply rate holds above 3%)
- **Max active campaigns per segment:** 3 (1 primary + 2 A/B test variants)
- **Zenture campaigns:** Separate sender domains, lower volume, higher personalization

---

## Lead Allocation Framework

### Zero-Waste Principle
Every lead that enters the system MUST be:
1. **Scored** against segment ICP criteria (see rubric below)
2. **Allocated** to the correct campaign based on segment + role cluster
3. **Tracked** through campaign lifecycle — no leads sitting unallocated
4. **Dispositioned** with a clear outcome (replied, bounced, unsubscribed, no-response-after-sequence)

### Allocation Decision Tree

```
Lead enters system
    |
    ├── Is this a Zenture lead?
    |     ├── YES → Score against Segment Z rubric → Zenture campaign
    |     └── NO → Continue
    |
    ├── Does lead match any ICP segment (A/B/C)?
    |     ├── YES → Score against segment rubric
    |     |     ├── Score >= 7 → Allocate to primary campaign
    |     |     ├── Score 4-6 → Allocate to nurture/test campaign
    |     |     └── Score < 4 → DO NOT ALLOCATE — flag for review
    |     └── NO → DO NOT ALLOCATE — log reason
    |
    └── Is this a lab lead?
          ├── Existing relationship → Route to existing lab campaign (no new campaigns)
          └── New lab lead → DO NOT PURSUE — log and archive
```

### Anti-Waste Rules
- **No duplicate leads across campaigns.** Deduplicate on email + domain before allocation.
- **No leads without verified emails.** Bounce rate above 3% kills deliverability.
- **No leads allocated without role match.** Generic titles (e.g., "Manager") get manual review before allocation.
- **No stale leads.** Leads older than 90 days without engagement get archived, not re-sent.

---

## Zenture Lead Handling

Zenture is a client organization. Their leads carry relationship equity and must be handled differently than cold outreach.

### Zenture-Specific Rules
1. **Separate sender accounts and domains** — Zenture campaigns never share infrastructure with cold campaigns
2. **Higher personalization floor** — Every Zenture email must reference the Zenture connection or a specific shared context
3. **Lower send velocity** — Max 20 emails/day per sender account for Zenture campaigns
4. **Approval gate** — Zenture lead lists must be reviewed and approved before loading into any campaign
5. **Escalation path** — Any Zenture lead that replies (positive or negative) gets flagged for immediate human follow-up within 4 hours
6. **No automation-only sequences** — Zenture leads get a max 3-step sequence, then manual outreach if no reply

### Zenture Allocation Rubric
| Criteria | Weight | Scoring |
|---|---|---|
| Relationship warmth (direct intro vs. list) | 25% | Direct intro = 10, Warm list = 7, Cold list = 4 |
| Role fit for automation/AI pitch | 25% | Decision maker = 10, Influencer = 7, End user = 3 |
| Company size/budget fit | 20% | Enterprise = 10, Mid-market = 7, SMB = 4 |
| Recency of Zenture engagement | 15% | Active client = 10, Recent = 7, Dormant = 3 |
| Industry alignment | 15% | Core vertical = 10, Adjacent = 6, Mismatch = 2 |

---

## Evaluation Rubrics

### Lead Scoring Rubric (Segments A, B, C)

Each lead is scored 1–10 on five dimensions. Weighted total determines allocation.

| Dimension | Weight | 8-10 (Strong) | 5-7 (Moderate) | 1-4 (Weak) |
|---|---|---|---|---|
| **Role Fit** | 30% | VP+ title in target function; direct budget authority | Director-level; influences but doesn't own budget | Manager or below; no clear authority |
| **Company Fit** | 25% | 500–2,500 employees; $50M–$500M rev; target industry | Slightly outside range but close; adjacent industry | Way outside ICP; wrong industry entirely |
| **Pain Signal** | 20% | Explicit signals (job posts for automation roles, tech debt mentions, process improvement initiatives) | Implicit signals (growing headcount, legacy tech stack visible) | No discernible signal |
| **Timing** | 15% | Recent trigger event (funding, leadership change, digital transformation announcement) | General growth indicators | No timing signal; appears stable/static |
| **Data Quality** | 10% | Verified email, LinkedIn active, recent job title confirmed | Email verified but limited other data | Unverified email, stale title, incomplete data |

**Allocation Thresholds:**
- **7.0+** → Primary campaign (high confidence)
- **4.0–6.9** → Test/nurture campaign (worth a shot, lower priority)
- **Below 4.0** → Do not allocate. Archive with reason.

### Campaign Performance Rubric

Evaluate each campaign weekly against these benchmarks:

| Metric | Green (Healthy) | Yellow (Watch) | Red (Intervene) |
|---|---|---|---|
| **Open Rate** | > 55% | 40–55% | < 40% |
| **Reply Rate** | > 5% | 3–5% | < 3% |
| **Positive Reply Rate** | > 2% | 1–2% | < 1% |
| **Bounce Rate** | < 2% | 2–3% | > 3% |
| **Unsubscribe Rate** | < 0.5% | 0.5–1% | > 1% |
| **Meeting Booked Rate** | > 1.5% | 0.5–1.5% | < 0.5% |

**Red triggers immediate action:** Pause campaign, diagnose root cause, adjust before reactivating.

### Sender Health Rubric

| Metric | Healthy | Degrading | Critical |
|---|---|---|---|
| **Warm-up Score** | > 90 | 70–90 | < 70 |
| **Daily Send Volume** | Within plan | 10–20% over | > 20% over |
| **Spam Complaints** | 0 | 1–2 per week | 3+ per week |
| **Inbox Placement** | > 85% | 70–85% | < 70% |

---

## Sequence Playbooks

### Segment A — Operations Leaders (Process Automation Angle)

**Sequence: 3 emails over 10 days**

| Step | Day | Purpose | Approach |
|---|---|---|---|
| Email 1 | Day 0 | Pattern interrupt + relevance | Lead with a specific operational pain point for their industry. Reference a concrete automation win (e.g., "cut invoice processing from 3 days to 20 minutes"). Under 80 words. |
| Email 2 | Day 3 | Value-add follow-up | Share a mini case study or stat relevant to their role. No hard ask — just "thought this was relevant." |
| Email 3 | Day 10 | Soft close | Direct but low-pressure ask for a 15-min call. Offer a specific time. Include a graceful out ("if timing's off, no worries"). |

### Segment B — Technology Leaders (AI Strategy Angle)

**Sequence: 3 emails over 10 days**

| Step | Day | Purpose | Approach |
|---|---|---|---|
| Email 1 | Day 0 | Technical credibility + curiosity | Lead with a technical insight about their stack or industry. Reference AI/automation use case that's specific, not generic. Under 80 words. |
| Email 2 | Day 3 | Proof point | Reference a build you've done or a technical outcome. Speak their language — APIs, integrations, workflow orchestration. |
| Email 3 | Day 10 | Architecture conversation invite | Frame the ask as a technical conversation, not a sales pitch. "Would it be useful to walk through how this could work with your [specific system]?" |

### Segment C — Revenue Leaders (CRM/RevOps Automation Angle)

**Sequence: 3 emails over 10 days**

| Step | Day | Purpose | Approach |
|---|---|---|---|
| Email 1 | Day 0 | Revenue pain + quick win | Lead with a revenue operations pain (manual reporting, lead routing, pipeline visibility). Reference a specific metric improvement. |
| Email 2 | Day 3 | ROI framing | Quantify the cost of the manual process. "If your team spends X hours/week on Y, that's $Z/year." |
| Email 3 | Day 10 | Meeting ask with specificity | Offer a concrete deliverable for the meeting: "I can map out what automation would look like for your [specific process] in 15 minutes." |

### Segment Z — Zenture Leads

**Sequence: 3 emails over 14 days (slower cadence)**

| Step | Day | Purpose | Approach |
|---|---|---|---|
| Email 1 | Day 0 | Warm intro + context | Reference the Zenture connection explicitly. Explain why you're reaching out and what you've seen work for similar organizations. Highly personalized. |
| Email 2 | Day 5 | Value share | Send something genuinely useful — a relevant insight, a quick analysis, or a resource. No hard ask. |
| Email 3 | Day 14 | Gentle ask | "Would it make sense to connect for 15 minutes? [Zenture contact] thought there might be alignment." |

**After sequence completion with no reply:** Transition to manual outreach (LinkedIn, phone, or ask Zenture contact for a direct intro).

---

## Deliverability & Infrastructure

### Domain & Sender Setup
- **Cold outreach domains:** Use separate domains from primary business domain. Minimum 2 weeks warm-up before sending.
- **Zenture domains:** Dedicated domains, never shared with cold campaigns.
- **Sender accounts:** Max 30 emails/day per account for cold. Max 20/day for Zenture.
- **Warm-up:** Use Instantly's built-in warm-up. Don't disable it even after campaigns go live.

### Sending Schedule
- **Days:** Monday–Thursday (avoid Friday for cold, Friday okay for Zenture follow-ups)
- **Hours:** 8:00 AM–11:00 AM recipient local time (stagger across time zones)
- **Spacing:** Minimum 3-minute gap between sends per account

### Health Monitoring
- Check sender health scores daily during first 2 weeks of any new campaign
- Rotate underperforming senders (warm-up score < 70) out immediately
- If bounce rate exceeds 3% on any campaign, pause and re-verify the list before continuing

---

## Performance Benchmarks

### Industry Baselines (2026)
| Metric | Average | Good | Elite |
|---|---|---|---|
| Reply Rate | 3.4% | 5.5% | 10%+ |
| Open Rate | 45% | 55% | 65%+ |
| Conversion (reply → meeting) | 15% | 25% | 40%+ |
| Bounce Rate | 3% | < 2% | < 1% |

### Our Targets (Initial)
| Metric | Target | Stretch |
|---|---|---|
| Reply Rate | 5% | 8% |
| Open Rate | 55% | 65% |
| Positive Reply Rate | 2.5% | 4% |
| Meeting Booked Rate | 1.5% | 3% |
| Bounce Rate | < 2% | < 1% |
| Lead Waste (unallocated or misallocated) | 0% | 0% |

---

## Learnings Log

> This section is a living record. Add entries as we observe patterns, run experiments, and gather data.

### Format
```
### [YYYY-MM-DD] — [Topic]
**Context:** What happened or what we tested
**Observation:** What we saw
**Learning:** What we now believe to be true
**Action:** What we changed or will change as a result
**Status:** Applied / Testing / Proposed
```

### 2026-04-03 — Initial Strategy Baseline
**Context:** Strategy document created based on web research and strategic direction. No live campaign data yet.
**Observation:** Industry benchmarks show 3.4% average reply rate, with elite campaigns hitting 10%+. Follow-ups generate 42% of all replies. Micro-segmentation and role-specific messaging are the primary drivers of outperformance.
**Learning:** Volume-based approaches are dead. The path to high reply rates is tight ICP definition + role-specific pain + short sequences (3 steps, under 80 words per email). Mixing segments in campaigns kills both attribution and deliverability.
**Action:** Built campaign architecture around strict segment isolation, role-based targeting, and zero-waste lead allocation.
**Status:** Proposed — awaiting review

### 2026-04-03 — Strategic Pivot: Labs Out, Lower Enterprise In
**Context:** Decision made to stop pursuing lab segment (except existing relationships) and redirect all prospecting energy toward lower-end enterprise (500–2,500 employees).
**Observation:** Lower enterprise is underserved by big consultancies for custom AI/automation work. They have budget but lack internal ML/AI talent. They move faster on tooling decisions than large enterprise.
**Learning:** This segment likely has the best ratio of deal size to sales cycle length for our offering. Custom automation/AI tooling solves acute pain here — they can't build it themselves and the off-the-shelf tools don't fit their workflows.
**Action:** Defined three ICP segments (Ops, Tech, Revenue leaders) within lower enterprise. All new list building targets this range exclusively.
**Status:** Applied

### 2026-04-03 — Zenture Leads Require Separate Treatment
**Context:** Zenture is a client organization providing leads. These carry relationship equity.
**Observation:** Mixing warm/relationship leads with cold campaigns risks damaging both deliverability and the Zenture relationship.
**Learning:** Zenture leads must be isolated into their own campaign infrastructure with higher personalization standards, lower velocity, and faster human follow-up on replies.
**Action:** Created Segment Z with dedicated handling rules, separate sender domains, and an approval gate before any Zenture leads enter campaigns.
**Status:** Proposed — awaiting review

---

## Appendix: Future Sections (To Be Added)

- [ ] **A/B Test Results Log** — Track subject line, body copy, and CTA experiments per segment
- [ ] **Sender Account Roster** — Track warm-up status, daily volume, and health score per account
- [ ] **Lead Source Quality Rankings** — Score lead providers/sources by downstream conversion
- [ ] **Competitor Messaging Intel** — Track what competitors are sending (forwarded emails, etc.)
- [ ] **Objection Handling Playbook** — Common replies and approved response templates
- [ ] **Monthly Performance Reviews** — Structured monthly rollup of all campaign metrics
- [ ] **Instantly Platform Notes** — Tips, bugs, and workarounds specific to the Instantly platform
- [ ] **Integration Notes** — CRM sync, webhook setup, lead enrichment tool configs
