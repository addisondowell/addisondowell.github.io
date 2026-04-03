# Instantly Campaign Learnings Tracker

> **Purpose:** Organizational knowledge base for isolating high-signal variables in our outbound email campaigns. Updated weekly. The goal is to converge on a repeatable playbook for booking meetings.

---

## How to Use This Document

1. **Log every test** in the Test Log below — even failed ones. Negative results are data.
2. **Update beliefs** in the Variable Confidence Table after each test concludes.
3. **Record wins** in the Playbook section once a variable reaches high confidence.
4. **Review weekly** as a team. This is our shared memory.

---

## Bayesian Framework

We treat each variable as having a **prior belief** about its impact on meeting conversion. As we run tests, we update that belief.

### Confidence Levels
| Level | Meaning | Action |
|-------|---------|--------|
| **Low** (0.0 - 0.3) | We don't know if this matters | Explore: run a test |
| **Medium** (0.3 - 0.7) | Some signal, not conclusive | Continue testing with more volume |
| **High** (0.7 - 1.0) | Confident this matters | Exploit: standardize the winner and move on |

### Decision Rule
- **If confidence < 0.3:** Allocate ~20% of sends to testing this variable.
- **If confidence 0.3 - 0.7:** Allocate ~30% of sends; increase sample size.
- **If confidence > 0.7:** Lock in the winner. Stop testing. Reallocate test budget elsewhere.

---

## Variable Confidence Table

Track our current belief about what drives meetings.

| Variable | Current Best Variant | Confidence | Last Updated | Notes |
|----------|---------------------|------------|--------------|-------|
| **Subject line style** | TBD | Low (0.1) | -- | Question vs. statement vs. personalized |
| **CTA format** | TBD | Low (0.1) | -- | Calendar link vs. "reply yes" vs. "reply with time" |
| **Campaign type** | TBD | Low (0.1) | -- | Direct Ask vs. Interest Solicitation |
| **Offer framing** | Competitive analysis | Low (0.2) | -- | Comp analysis vs. benchmarking vs. market map |
| **Report delivery** | TBD | Low (0.1) | -- | Attached PDF vs. link vs. "reply to receive" |
| **Sequence length** | TBD | Low (0.1) | -- | 3-step vs. 4-step vs. 5-step |
| **Send time** | TBD | Low (0.1) | -- | Morning vs. afternoon vs. evening |
| **Personalization depth** | TBD | Low (0.1) | -- | Name only vs. company ref vs. specific insight |
| **Vertical** | TBD | Low (0.1) | -- | Which industries respond best |
| **Title / Seniority** | TBD | Low (0.1) | -- | C-suite vs. VP vs. Director vs. Manager |
| **Company size** | TBD | Low (0.1) | -- | SMB vs. mid-market vs. enterprise |
| **Follow-up cadence** | TBD | Low (0.1) | -- | Aggressive (2-day gaps) vs. standard (3-5) vs. slow (7+) |

---

## Test Log

### Template
```
### Test [NUMBER]: [VARIABLE TESTED]
- **Date range:** YYYY-MM-DD to YYYY-MM-DD
- **Campaign(s):** [campaign names]
- **Hypothesis:** [What we expected]
- **Variants:**
  - A: [description] — [N sends, N replies, N meetings]
  - B: [description] — [N sends, N replies, N meetings]
- **Result:** [Winner + margin]
- **Confidence update:** [Variable] moved from X to Y
- **Takeaway:** [One sentence learning]
```

### Test 1: [PENDING — First test to be logged here]
- **Date range:** --
- **Campaign(s):** --
- **Hypothesis:** --
- **Variants:**
  - A: --
  - B: --
- **Result:** --
- **Confidence update:** --
- **Takeaway:** --

---

## Confirmed Playbook

> Variables that have reached **High confidence (>0.7)**. These are our current best practices.

| Variable | Winner | Confidence | Evidence |
|----------|--------|------------|----------|
| *(none yet)* | -- | -- | -- |

---

## Retired Hypotheses

> Variables we tested and found **do not significantly impact** meeting conversion.

| Variable | Finding | Confidence | Date Retired |
|----------|---------|------------|--------------|
| *(none yet)* | -- | -- | -- |

---

## Weekly Review Notes

### Template
```
### Week of YYYY-MM-DD
- **Active campaigns:** [count]
- **Total sends this week:** [N]
- **Replies:** [N] ([X]%)
- **Meetings booked:** [N] ([X]%)
- **Tests running:** [list]
- **Key learning:** [one sentence]
- **Action items:** [what changes next week]
```

### Week of [PENDING]
- **Active campaigns:** --
- **Total sends this week:** --
- **Replies:** --
- **Meetings booked:** --
- **Tests running:** --
- **Key learning:** --
- **Action items:** --

---

## Competitive Analysis Report — Automation Notes

### Current State
- Manual / semi-automated.
- Perceived value by prospects: **mixed** (not always seen as valuable).

### Automation Options
| Approach | Effort | Quality | Scalability |
|----------|--------|---------|-------------|
| **Fully manual** | High | High | Low |
| **Template + manual data points** | Medium | Medium-High | Medium |
| **API-driven auto-generation** | High upfront, low ongoing | Medium | High |

### Data Sources to Explore
- SimilarWeb API (traffic, competitors)
- BuiltWith (tech stack)
- LinkedIn Sales Navigator (headcount, growth)
- Crunchbase (funding, recent news)
- G2 / Capterra (reviews, positioning)
- SEMrush / Ahrefs (SEO/content positioning)

### Key Question
> Is the competitive report the right offer, or should we test alternatives?

Alternative offers to test:
1. **ROI calculator** — "We modeled what [outcome] would mean for [Company]"
2. **Teardown / audit** — "We reviewed your [website/funnel/pricing page] and found 3 things"
3. **Industry benchmark** — "Here's how [Company] stacks up against [N] peers on [metric]"
4. **Warm intro offer** — "We work with [similar company] — happy to connect you"

Track results of offer type in the Variable Confidence Table above.
