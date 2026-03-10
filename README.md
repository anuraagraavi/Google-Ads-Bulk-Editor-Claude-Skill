# Google Ads Bulk Upload Builder — Claude Skill v2.0

> A production-grade Claude skill that turns natural language campaign briefs into clean, policy-compliant, algorithm-optimized Google Ads bulk upload sheets — ready to import into Google Ads Editor without a single error.

---

## Table of Contents

1. [What This Is](#what-this-is)
2. [What Problem It Solves](#what-problem-it-solves)
3. [What It Can Do](#what-it-can-do)
4. [Why This Is Superior](#why-this-is-superior)
5. [How It Works — Process Flow](#how-it-works--process-flow)
6. [The 7-Module Architecture](#the-7-module-architecture)
7. [Where It Saves Time](#where-it-saves-time)
8. [Benefits at a Glance](#benefits-at-a-glance)
9. [What You Need to Do](#what-you-need-to-do)
10. [Installation](#installation)
11. [Example Outputs](#example-outputs)
12. [Limitations & What This Doesn't Cover](#limitations--what-this-doesnt-cover)
13. [Contributing](#contributing)

---

## What This Is

This is a **Claude Skill** — a structured instruction file that you install into Claude to permanently upgrade how it handles Google Ads bulk upload work. Once installed, every time you ask Claude to build a campaign, write ad copy, or create a bulk upload sheet, it reads this skill first and applies a professional-grade framework covering structure, policy, copy quality, and algorithm strategy.

Think of it as giving Claude 15 years of Google Ads institutional knowledge, encoded as an always-on operating system that runs before it produces a single row of output.

**Skill file:** `SKILL.md`  
**Format:** Claude Skill (markdown with YAML frontmatter)  
**Version:** 2.0.0  
**Compatibility:** Google Ads Editor (all current versions), Google Ads bulk upload CSV format

---

## What Problem It Solves

If you've ever used an AI to build Google Ads campaigns or write ad copy, you've almost certainly hit one or more of these walls:

### The Import Failure Problem
You spend time prompting Claude to build a bulk upload sheet. You open it in Google Ads Editor. It throws errors: *"Ambiguous row type," "Invalid column header," "Missing required field."* You iterate. You fix one thing and break another. You end up doing half the work manually anyway.

**Why this happens:** AI has no inherent knowledge of Google Ads Editor's exact column names, hierarchy requirements, encoding restrictions, or row-type rules. It guesses. Guesses cause import failures.

### The Disapproval Problem
Claude writes ad copy. It gets disapproved. You trace it back: there's a phone number in a description, an exclamation mark in a headline, a superlative claim ("Best in the Bay Area") that Google's policy engine caught. You didn't know these were violations. Claude didn't flag them.

**Why this happens:** Policy awareness is not baked into general-purpose AI. It has to be explicitly taught.

### The Low Quality Score Problem
Campaigns go live. Quality Scores come in at 4–6. CPC is high. Impression share is low. Ad relevance is flagged "Below Average." You're losing auctions you should be winning because the ad copy isn't mirroring keywords correctly, ad groups aren't structured around intent, and the RSA headline portfolio is too thin and too generic.

**Why this happens:** Building campaigns for Quality Score requires specific architectural knowledge — STAG structure, keyword mirroring logic, RSA portfolio design — that doesn't exist in a general Claude session.

### The Generic Copy Problem
Claude writes ads that are technically valid but sound like every other AI-generated ad. "World-class service." "Commitment to excellence." "Comprehensive solutions." These aren't just boring — they produce low CTR, which tanks Quality Score and raises what you pay per click.

**Why this happens:** Without explicit humanization rules, AI defaults to statistically average language, which in advertising means invisible, underperforming copy.

---

This skill solves all four problems simultaneously, in a single install.

---

## What It Can Do

### Structural Output
- Build complete bulk upload sheets covering Campaigns, Ad Groups, Keywords, Negative Keywords, RSAs, Sitelinks, Callout Assets, and Structured Snippets
- Output in correct CSV format ready for Google Ads Editor import — no manual fixes required
- Enforce exact Google Ads Editor column names across all row types (never invents headers)
- Maintain strict hierarchy: Account → Campaign → Ad Group → Keyword → Ad
- Handle keyword match types correctly: Broad, Phrase `"…"`, Exact `[…]`, and all three negative variants
- Default all new campaigns to Paused status automatically
- Generate keyword-relevant display URL path slugs

### Policy Enforcement
- Run a pre-output Quick-Check against 20+ editorial violation categories before delivering any sheet
- Catch and block: phone numbers in copy, exclamation marks in headlines, ALL CAPS, superlatives, clickbait, gimmicky symbols, trademark infringement, keyword stuffing, fake urgency, and destination mismatches
- Map violations to their enforcement severity (Editorial → Tier 3 fixable; Misrepresentation → Tier 1 account suspension)
- Flag sensitive vertical work (alcohol, gambling, healthcare, financial services, legal) and surface certification requirements before building
- Apply different handling for Egregious violations (stop and refuse) vs. Editorial violations (auto-fix with explanation)

### Quality Score Architecture
- Structure ad groups as STAGs (Single Theme Ad Groups) — the current Google-recommended format that replaced SKAGs
- Apply keyword mirroring intelligently: keyword in Headline 1 when it anchors the message naturally; value-prop-first when keyword placement would sacrifice clarity
- Build the QS optimization cascade: STAG structure → keyword-mirrored RSA → intent-matched landing page → full asset library → negative keyword coverage
- Explain the 16% CPC reduction that comes from each +1 Quality Score point
- Flag "Below Average" ad relevance issues and recommend fixes

### RSA Asset Architecture
- Build RSA headline portfolios up to the full 15-headline maximum across 6 semantic categories: keyword-mirrored, value props, social proof, CTAs, geographic signals, differentiators
- Write up to 4 descriptions following the benefit + CTA structure
- Generate keyword-relevant display URL path fields
- Leave pinning columns blank by default (max algorithm freedom for Google's ML)
- Target "Excellent" Ad Strength by ensuring sufficient asset diversity and no semantic duplication

### Copy Quality (Humanizer)
- Run an active 6-step humanization process on every piece of ad copy generated
- Detect and replace 10 categories of AI writing patterns that kill CTR: puffery, superlatives, filler phrases, rule-of-three clichés, vague CTAs, negative constructions, fake urgency, generic openers, telling-not-showing trust claims, and em dashes
- Apply a Copy Self-Test: if any headline could appear unchanged in a competitor's ad, it gets rewritten
- Ensure copy sounds like it was written by a sharp operator who knows the business — not assembled by a language model

---

## Why This Is Superior

### vs. Doing It Manually
Manual bulk upload sheet construction is slow, error-prone, and requires the person doing it to carry the entire Google Ads Editor schema in their head. One wrong column name, one em dash, one missing campaign name match — and the whole file fails. This skill handles all of that automatically.

### vs. Using Claude Without This Skill
Without this skill, Claude has no knowledge of:
- Which column headers Google Ads Editor actually accepts
- Which characters cause import errors (em dashes, smart quotes, bullet points)
- Which ad copy patterns trigger disapprovals
- How Quality Score is calculated or how to architect for it
- What RSA asset portfolio diversity actually looks like at the algorithm level

The result without the skill is output that looks right but fails on import, gets disapproved, or underperforms. The result with the skill is output that works the first time.

### vs. Other AI Prompt Templates
Most prompt templates for Google Ads tell Claude *what* to produce. This skill tells Claude *how* to produce it — at the level of individual column names, character limits, match type syntax, policy tiers, QS mechanics, and copy standards. The difference is the difference between a checklist and a brain.

### vs. Hiring Someone to Do It
This skill encodes the knowledge of an experienced Google Ads operator. It doesn't replace human judgment on strategy, budget, or targeting — but it eliminates the execution errors and the policy re-submissions that consume hours of agency time per campaign build.

### The Compound Advantage
Each module reinforces the others. Clean structure → clean import. Policy-clean copy → no disapprovals. Keyword-mirrored RSAs in STAG groups → high ad relevance → high QS → lower CPC → better Ad Rank → more impressions → more CTR data → higher QS again. The flywheel runs because the foundation was built correctly.

---

## How It Works — Process Flow

When you ask Claude to build a bulk upload sheet or write ad copy with this skill installed, here is exactly what happens under the hood:

```
USER REQUEST
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  STEP 1 — INTAKE                                    │
│  Claude reads the request and identifies:           │
│  - Campaign type (Search/Display/etc.)              │
│  - Number of campaigns, ad groups, keywords         │
│  - Industry/vertical (flags if restricted)          │
│  - Whether RSA copy is required                     │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  STEP 2 — MODULE 1: STRUCTURE PLANNING              │
│  Maps the campaign hierarchy:                       │
│  Account → Campaign → Ad Group → Keyword → Ad       │
│  Assigns correct statuses and defaults              │
│  Plans STAG-structured ad groups                    │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  STEP 3 — MODULE 2: COLUMN SELECTION                │
│  Selects exact column names for each row type       │
│  from the verified column library                   │
│  Never invents headers                              │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  STEP 4 — MODULE 5: QS ARCHITECTURE                 │
│  Groups keywords into intent-themed STAGs           │
│  Decides keyword mirroring approach per ad group    │
│  Plans negative keyword coverage                    │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  STEP 5 — MODULE 6: RSA COPY DRAFTING               │
│  Builds headline portfolio across 6 categories      │
│  Writes 3-4 descriptions                            │
│  Generates keyword-slug URL paths                   │
│  Leaves position columns blank (no pinning)         │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  STEP 6 — MODULE 7: HUMANIZER PROCESS               │
│  Scans all copy for 10 AI pattern categories        │
│  Rewrites every flagged element                     │
│  Applies Copy Self-Test to each headline            │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  STEP 7 — MODULE 4: POLICY QUICK-CHECK              │
│  Runs 20-point checklist across all copy            │
│  Catches any violations introduced in humanizer     │
│  Auto-fixes editorial violations                    │
│  Stops and flags Tier 1/2 violations to user        │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  STEP 8 — MODULE 3: ENCODING PASS                   │
│  Strips all non-ASCII characters                    │
│  Replaces em dashes, smart quotes, bullets          │
│  Checks for trailing spaces, line breaks in cells   │
└─────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  STEP 9 — PRE-OUTPUT VALIDATION                     │
│  Runs 30-point final checklist across:              │
│  Structure / Encoding / Formatting /                │
│  Policy / Copy Quality / Ad Group Architecture      │
└─────────────────────────────────────────────────────┘
    │
    ▼
OUTPUT: Clean bulk upload sheet, import-ready
```

---

## The 7-Module Architecture

| Module | Name | What It Does |
|--------|------|-------------|
| **1** | Structure & Hierarchy | Enforces Campaign → Ad Group → Keyword → Ad order, naming consistency, status defaults, keyword rules, URL format, match type syntax |
| **2** | Column Library | Complete reference of every valid Google Ads Editor column name per row type (Campaign, Ad Group, Keyword, Negative Keyword, RSA, Sitelinks, Callouts, Structured Snippets) |
| **3** | Encoding & Technical Rules | Eliminates all characters that cause import failures: em dashes, smart quotes, bullets, ellipsis characters, trademark symbols, emoji, and all non-ASCII |
| **4** | Policy Compliance | Two-tier: Quick-Check (20-point checklist, always runs) + Deep Reference (full 4-tier violation map for sensitive verticals) |
| **5** | Quality Score Architecture | STAG ad group framework, keyword mirroring decision logic, the QS cascade, landing page requirements, CPC reduction math |
| **6** | RSA Asset Architecture | 15-headline portfolio design across 6 semantic categories, 4-description framework, URL path strategy, no-pinning default |
| **7** | Humanizer | 6-step active process for new copy + 10-category reference list for reviewing existing copy. Kills AI patterns that cause disapprovals and low CTR |

---

## Where It Saves Time

| Task | Without This Skill | With This Skill |
|------|-------------------|----------------|
| **Bulk upload sheet build** | 60–120 min + multiple import error fix cycles | One pass, imports clean |
| **Ad copy writing** | Write → submit → disapproval → rewrite → resubmit (1–3 cycles) | Write → submit → approved (first attempt in most cases) |
| **RSA headline portfolio** | Manual brainstorming across 15 slots with no framework | Portfolio generated with category coverage by default |
| **Policy review** | Manual reference of Google's policy pages per ad | Automated pre-output check on every run |
| **Encoding errors** | Discovered only after import fails in Editor | Caught and corrected before the file is output |
| **Quality Score diagnosis** | Retrospective audit after campaign underperforms | Architecture built correctly from day one |
| **Ad group structuring** | Intuitive grouping that often mixes intent | STAG framework applied systematically |
| **Negative keyword setup** | Often skipped or done partially | Built into the module framework and checklist |

**Rough time saving per campaign build: 2–4 hours of iteration, editing, and re-importing.**

For agencies managing multiple accounts, multiply that by every campaign build per month.

---

## Benefits at a Glance

**Accuracy**
- Zero import errors from column name mismatches
- Zero import errors from encoding violations
- Correct match type syntax every time
- Campaign names and ad group names match across all rows automatically

**Compliance**
- Ads arrive policy-clean — no phone numbers, no superlatives, no exclamation marks in headlines, no ALL CAPS
- Sensitive verticals (healthcare, finance, gambling) are flagged before work begins
- Tier 1 egregious violations are blocked entirely — protects account standing

**Performance**
- STAG-structured ad groups → higher ad relevance → higher Quality Score
- Keyword mirroring in headlines → Google bolds matched terms → higher CTR
- Full RSA headline portfolios → more combination testing → higher eventual CTR
- Specific, credentialed copy → more compelling ads → CTR that builds QS flywheel
- Upfront negative keyword coverage → less wasted spend on irrelevant queries

**Copy Quality**
- No AI-sounding generic copy that produces low CTR
- No puffery that triggers editorial flags
- Specific, human-sounding copy that builds trust and drives action
- First-person CTAs, concrete numbers, verifiable trust signals

**Speed**
- Full campaign structures in a single Claude session
- No back-and-forth fix cycles on import errors
- No policy re-submissions
- No manual encoding cleanup

---

## What You Need to Do

### Before You Start

1. **Gather your inputs.** Before asking Claude to build a campaign, have ready:
   - Business name and website URL
   - Campaign goal (calls, form fills, sales, etc.)
   - Target geography (city, region, national)
   - Core services or products to advertise
   - Any known keywords you want to target
   - Daily budget range
   - Landing page URL(s) — one per ad group is ideal
   - Any trust signals or credentials: years in business, certifications, review ratings, guarantees

2. **Know your bid strategy.** Manual CPC for new accounts with no conversion history. Target CPA or Maximize Conversions once you have 30+ conversions per month.

3. **Have your landing pages ready.** The skill enforces landing page relevance requirements. If your landing page doesn't match the ad group's theme, Quality Score will still suffer even with perfect ad copy.

### What to Tell Claude

The more specific your brief, the better the output. Useful prompt pattern:

```
Build a Google Ads bulk upload sheet for [business name].

Campaign: [campaign name]
Goal: [calls / form fills / etc.]
Target area: [city/region]
Services to advertise: [list]
Keywords to include: [list or "research for me"]
Budget: $[X]/day
Landing page: [URL]
Trust signals: [years in business, review rating, certifications, etc.]
Bid strategy: [Manual CPC / Target CPA / etc.]
```

You can also just describe the business and let the skill handle the structure.

### After You Receive the Output

1. **Review the sheet** — check that campaign names, ad group names, and keywords match your actual account structure if importing into an existing account
2. **Verify landing page URLs** are live and resolve correctly
3. **Import into Google Ads Editor** using File → Import → Import CSV
4. **Review in Editor** before posting — check bids, budgets, and geo-targeting
5. **Post to Google Ads** and monitor Quality Scores after 7–14 days of data accumulation

---

## Installation

### For Claude.ai (Web / App)

1. Copy the contents of `SKILL.md` from this repo
2. In Claude.ai, go to **Settings → Custom Instructions** (or your Claude Project's instructions)
3. Paste the skill content, or reference it as a file attachment in your project
4. Alternatively, install as a Claude Skill if your plan supports the Skills feature:
   - Navigate to your Skills folder
   - Create a new skill named `google-ads-bulk-upload-sheet-creator`
   - Paste the `SKILL.md` content

### For Claude API / Custom Deployments

1. Include the `SKILL.md` content in your system prompt, or
2. Attach `SKILL.md` as a document in the user turn with instruction: "Read and follow this skill before proceeding"

### Verification

After installation, ask Claude:
> "What modules does your Google Ads bulk upload skill include?"

If installed correctly, Claude will describe all 7 modules.

---

## Example Outputs

The `/examples` folder contains:

| File | Description |
|------|-------------|
| `example-towing-campaign.csv` | Complete Search campaign for a local towing company: 3 ad groups, 12 keywords, full RSA copy, sitelinks, callouts |
| `example-prompt.md` | Sample prompt that produced the towing campaign output |

These are reference examples showing what correct, import-ready output looks like. Use them to validate that the skill is producing the right structure.

---

## Limitations & What This Doesn't Cover

This skill covers Google Search campaign bulk uploads. It does not cover:

- **Display campaigns** — image ad specs and responsive display ad structure differ
- **Performance Max** — PMax uses a different asset architecture; bulk upload via Editor has limited support
- **Shopping campaigns** — product feed management is a separate domain
- **YouTube / Video campaigns** — video ad formats not included
- **Smart campaigns** — not editable via bulk upload
- **Conversion tracking setup** — this must be done directly in Google Ads or Google Tag Manager
- **Audience targeting** — in-market audiences, customer match, RLSA not in scope
- **Geographic bid adjustments** — not fully covered in this version
- **Ad scheduling** — dayparting rules not included
- **Google Ads API integration** — this skill is for Editor CSV bulk uploads, not API-based automation

---

## Contributing

This skill was built from production Google Ads management experience and research across Google's official policy documentation, Quality Score mechanics, and RSA best practices as of 2025.

If you find a column name that's changed, a new policy violation category, or a structural rule that needs updating, open a pull request with:

1. The specific change
2. A link to the Google Ads support page confirming the change
3. The version of Google Ads Editor where you observed the behavior

Google updates their policy documentation frequently. Pull requests that keep the skill current are the most valuable contributions.

---

## License

MIT License. Use freely, modify freely, give credit if you share.

---

*Built for operators who are serious about Google Ads performance and tired of losing hours to import errors, disapprovals, and generic copy.*
