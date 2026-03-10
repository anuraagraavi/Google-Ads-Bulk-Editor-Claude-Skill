---
name: google-ads-bulk-upload-sheet-creator
version: 2.0.0
description: Creates Google Ads bulk upload sheets that import cleanly into Google Ads Editor. Enforces hierarchy, headers, formatting, policy compliance, Quality Score architecture, RSA asset strategy, and human-sounding copy.
---

# Google Ads Bulk Upload Builder Skill v2.0

---

## HOW TO USE THIS SKILL

Before writing any bulk upload sheet, Claude must:

1. Read MODULE 1 (structure rules) — always
2. Read MODULE 2 (column library) — always
3. Read MODULE 3 (encoding rules) — always
4. Read MODULE 4 QUICK-CHECK (policy) — always, run before outputting
5. Read MODULE 5 (Quality Score) — when writing keywords or structuring ad groups
6. Read MODULE 6 (RSA architecture) — when writing RSA headlines and descriptions
7. Run MODULE 7 PROCESS (Humanizer) — on every piece of ad copy generated
8. Read MODULE 4 DEEP REFERENCE (policy) — only when flagging a violation or working in a sensitive vertical

---

## MODULE 1 — STRUCTURE & HIERARCHY

### Core Hierarchy

Account → Campaign → Ad Group → Keyword → Ad

No row may skip or reverse this order.

### Header Rules

- Row 1 must contain headers only
- Headers must match Google Ads Editor field names exactly
- Case-sensitive. No renaming. No reordering. No extra spaces.
- Never fabricate column names not in the column library (MODULE 2)

### Default Behavior

- New campaigns must default to **Paused** unless user explicitly states otherwise
- If Status is omitted, items default to **Enabled**
- Campaign names must be identical across every row that references them
- Ad Group names must be identical across every row that references them

### Keyword Rules

- Keyword text and match type cannot be edited after creation
- To change a keyword: set old keyword Status = Remove, create new keyword on a new row
- Match type syntax:
  - Broad: `keyword`
  - Phrase: `"keyword"`
  - Exact: `[keyword]`
  - Negative Broad: keyword in the Negative Keyword column without brackets or quotes
  - Negative Phrase: `"keyword"` in the Negative Keyword column
  - Negative Exact: `[keyword]` in the Negative Keyword column

### Asset Removal Rule

- Deleting a row does nothing
- To remove an ad asset: set Action = Remove on that row
- To pause a keyword: set Status = Paused
- To delete a keyword permanently: set Status = Remove

### URL Rules

- All URLs must start with `https://`
- Final URL and Display URL domain must match
- Display URL path fields: use keyword-relevant slugs (e.g., `/towing/bay-area`)
- No redirects in Final URL that lead to a different domain

### Date Format

- All dates must use `mm/dd/yyyy`

### Numeric Fields

- No currency symbols anywhere
- Numbers only in bid, budget, and CPC fields

---

## MODULE 2 — COLUMN LIBRARY

These are the exact Google Ads Editor column names by row type. Use only these. Never invent headers.

### Campaign Row Columns

| Column | Notes |
|---|---|
| Campaign | Campaign name |
| Campaign Type | Search, Display, Shopping, Video, Performance Max |
| Campaign Status | Paused (default for new), Enabled, Removed |
| Budget | Daily budget, numbers only |
| Budget Type | Daily |
| Bid Strategy Type | Manual CPC, Target CPA, Target ROAS, Maximize Conversions, Maximize Conversion Value |
| Target CPA | Numbers only, used with Target CPA strategy |
| Target ROAS | Percentage as decimal (e.g., 4 = 400% ROAS) |
| Campaign Start Date | mm/dd/yyyy |
| Campaign End Date | mm/dd/yyyy |
| Ad Rotation | Optimize, Do not optimize |
| Networks | Search, Search and Display, Display |
| Languages | English, etc. |
| Location | Geographic target |
| Device Bid Adjustment | Numeric modifier |

### Ad Group Row Columns

| Column | Notes |
|---|---|
| Campaign | Must exactly match the campaign row name |
| Ad Group | Ad group name |
| Ad Group Status | Enabled, Paused, Removed |
| Default Max CPC | Numbers only |

### Keyword Row Columns

| Column | Notes |
|---|---|
| Campaign | Must exactly match campaign name |
| Ad Group | Must exactly match ad group name |
| Keyword | Keyword text with match type syntax applied |
| Match Type | Broad, Phrase, Exact |
| Keyword Status | Enabled, Paused, Removed |
| Max CPC | Numbers only, overrides ad group default |
| Final URL | Full https:// URL |
| Label | Optional tagging |

### Negative Keyword Row Columns

| Column | Notes |
|---|---|
| Campaign | Campaign name (for campaign-level negatives) |
| Ad Group | Ad group name (for ad group-level negatives) |
| Negative Keyword | Text with match syntax |
| Match Type | Broad, Phrase, Exact |
| Level | Campaign or Ad Group |

### RSA (Responsive Search Ad) Row Columns

| Column | Notes |
|---|---|
| Campaign | Must exactly match campaign name |
| Ad Group | Must exactly match ad group name |
| Ad Type | Responsive search ad |
| Ad Status | Enabled, Paused, Removed |
| Headline 1 | Max 30 chars |
| Headline 2 | Max 30 chars |
| Headline 3 | Max 30 chars |
| Headline 4 | Max 30 chars |
| Headline 5 | Max 30 chars |
| Headline 6 | Max 30 chars |
| Headline 7 | Max 30 chars |
| Headline 8 | Max 30 chars |
| Headline 9 | Max 30 chars |
| Headline 10 | Max 30 chars |
| Headline 11 | Max 30 chars |
| Headline 12 | Max 30 chars |
| Headline 13 | Max 30 chars |
| Headline 14 | Max 30 chars |
| Headline 15 | Max 30 chars |
| Description 1 | Max 90 chars |
| Description 2 | Max 90 chars |
| Description 3 | Max 90 chars |
| Description 4 | Max 90 chars |
| Final URL | Full https:// URL |
| Display URL Path 1 | Max 15 chars, no spaces |
| Display URL Path 2 | Max 15 chars, no spaces |
| Headline 1 Position | Leave blank unless pinning — do not pin by default |
| Headline 2 Position | Leave blank unless pinning |
| Description 1 Position | Leave blank unless pinning |

**Minimum required for a valid RSA:** 3 headlines, 2 descriptions, Final URL.
**Target for Excellent Ad Strength:** 8–15 headlines, 3–4 descriptions.

### Sitelink Asset Row Columns

| Column | Notes |
|---|---|
| Campaign | Campaign name |
| Sitelink Text | Max 25 chars |
| Sitelink Description Line 1 | Max 35 chars |
| Sitelink Description Line 2 | Max 35 chars |
| Final URL | Full https:// URL |

### Callout Asset Row Columns

| Column | Notes |
|---|---|
| Campaign | Campaign name |
| Callout Text | Max 25 chars, no punctuation at end |

### Structured Snippet Row Columns

| Column | Notes |
|---|---|
| Campaign | Campaign name |
| Header | Predefined Google header (Services, Amenities, Brands, etc.) |
| Values | Comma-separated list of values |

---

## MODULE 3 — ENCODING & TECHNICAL RULES

These rules exist to prevent "Ambiguous row type" errors and import failures in Google Ads Editor.

### Character Rules — CRITICAL

| Prohibited | Use Instead |
|---|---|
| Em dash `—` | Hyphen `-` or colon `:` |
| En dash `–` | Hyphen `-` |
| Smart/curly quotes `"` `"` `'` `'` | Straight quotes `"` `'` |
| Bullet points `•` | Remove entirely or use a dash |
| Asterisks `*` in copy | Remove (special review required to use) |
| Ellipsis character `…` | Three periods `...` or remove |
| Degree symbol `°` | Spell out ("degrees") |
| Trademark symbols `™` `®` | Request review; do not include by default |
| Emoji of any kind | Never in ad copy |
| Non-ASCII characters | Never; use ASCII equivalents always |

### Row Structure Rules

- No line breaks inside cells — causes row parsing failure
- No merged cells
- No hidden rows or columns
- Row type must be deterministic: each row must unambiguously map to exactly one entity type (Campaign, Ad Group, Keyword, Ad, Asset)
- Do not leave the Campaign or Ad Group column blank on any row that requires it
- Do not put two entity types on the same row

### File Format Rules

- Save as CSV (UTF-8 encoding)
- No BOM (Byte Order Mark) prefix
- First row = headers, no blank row between headers and data
- No footer rows, totals, or summary rows

### Naming Convention Rules

- Campaign names: use consistent casing (Title Case recommended)
- Ad Group names: use consistent casing and match what appears in keyword and ad rows exactly
- No trailing spaces in any cell — these cause silent match failures

---

## MODULE 4 — POLICY COMPLIANCE

---

### PART A: QUICK-CHECK LIST (Run before every output)

Claude must mentally check every ad against this list before outputting. Flag and fix any violation found.

#### ❌ Instant Disapprovals — Fix Before Output

**Phone & Contact Info**
- [ ] No phone numbers in headlines or descriptions (use Call Assets instead)
- [ ] No email addresses in ad copy
- [ ] No physical addresses in ad copy

**Punctuation & Symbols**
- [ ] No exclamation marks in headlines (one allowed in descriptions only)
- [ ] No repeated punctuation (`!!`, `???`, `...` for effect)
- [ ] No ALL CAPS words (except established acronyms: e.g., "AC", "DOT", "EPA")
- [ ] No gimmicky symbol substitution (`F-R-E-E`, `FL@WER`, `F.R.E.E`)
- [ ] No non-standard characters (bullets, arrows, em dashes — see Module 3)

**Superlatives & Claims**
- [ ] No unsubstantiated superlatives: "Best," "#1," "World's Best," "Top-Rated" unless verified by a named third party
- [ ] No unverifiable claims: "Cheapest in the city," "Fastest in California"
- [ ] No "Free" in copy unless a genuinely free offer exists on the landing page
- [ ] No price claims that aren't reflected on the landing page

**Clickbait & Sensationalism**
- [ ] No clickbait phrases: "You won't believe…", "Shocking…", "This one trick…"
- [ ] No urgency manufactured from nothing: "Limited time!" without an actual end date
- [ ] No misleading CTAs that don't reflect the landing page action

**Trademark & Brand**
- [ ] No competitor brand names in ad copy without explicit reseller/comparison authorization
- [ ] No company names that are not the actual advertiser's recognized business name

**Copy Quality**
- [ ] No keyword stuffing (same word 3+ times in a single ad)
- [ ] No generic vague copy: "Buy products here," "Great services available"
- [ ] No duplicate or near-duplicate headlines within the same RSA (each headline must be semantically distinct)
- [ ] No promotional language in the Business Name field

**Destination**
- [ ] Final URL is live, returns 200, and loads correctly
- [ ] Display URL domain matches Final URL domain
- [ ] Landing page content matches what the ad promises
- [ ] Landing page has clear contact info and transparent business identity

---

### PART B: DEEP REFERENCE (Use when flagging violations or working in sensitive verticals)

#### Tier 1 — EGREGIOUS (Instant account suspension, no appeal pathway)

These are not ad-level disapprovals — they end accounts permanently.

- **Misrepresentation / impersonation**: Pretending to be another brand, government entity, or organization. Fake connections to well-known companies. Hidden business identity.
- **Counterfeit goods**: Selling or promoting items with fake trademarks.
- **Phishing**: Collecting user credentials under false pretenses.
- **Dangerous products**: Recreational drugs, weapons, explosive instructions, tobacco.
- **Enabling dishonest behavior**: Selling hacking tools, fake documents, fake traffic, academic cheating services.
- **Inappropriate content**: Hate speech, racism, violence incitement, self-harm promotion, content sexualizing minors, animal cruelty.
- **AI impersonation scams**: Using AI-generated imagery or voice to falsely associate a product with a public figure. (Major 2024/2025 enforcement priority.)

**Rule:** If any brief or ad copy request touches these areas, stop. Do not write the ad. Explain the policy conflict to the user.

#### Tier 2 — PROHIBITED PRACTICES (Account-level suspension with 7-day warning)

- **Abusing the ad network**: Cloaking (showing different content to Google vs. users), arbitrage (ads pointing to ad-only pages), bridge/gateway pages with no real content, manipulating review systems.
- **Irresponsible data collection**: Collecting PII without disclosure, non-secure credit card forms, claiming to know a user's financial status or sexual orientation in the ad.
- **Circumventing systems**: Any technique designed to evade Google's review process. Includes rotating creative to hide policy violations.
- **Unacceptable business practices**: Businesses that operate deceptively even if the ads themselves appear clean.

#### Tier 3 — EDITORIAL VIOLATIONS (Ad-level disapproval, fixable)

Full expansion of the Quick-Check list:

**Style & Spelling**
- Ads must use proper spelling and grammar
- No intentional misspellings for effect
- Language in the ad must match the language of the target location

**Capitalization**
- Title Case is acceptable: "Fast Bay Area Towing"
- ALL CAPS is banned except established acronyms
- Random MiXeD CaSe is banned

**Repetition**
- Do not repeat the same keyword or phrase 3+ times in a single ad
- Do not repeat the same message across multiple headlines in a way that reads as stuffing

**Business Name Field**
- Must be the actual recognized business name
- No promotional language ("Best Tow Co")
- If Advertiser Verification is complete, must match verified name exactly

**Phone Number in Ad Text**
- Absolute ban in Search ad headlines and descriptions
- If business name is a phone number (e.g., "1-800-TOW-FAST"), request manual review before use
- Use Call Assets or Call-Only Ads for phone-response campaigns

#### Tier 4 — RESTRICTED CONTENT (Eligible Limited — requires certification or geo-restrictions)

These categories can run with limitations but require additional setup:

| Category | What's Required |
|---|---|
| Alcohol | Local law compliance, no minor targeting, approved countries only |
| Gambling | Google certification, approved countries, responsible gambling info on LP |
| Healthcare & Medicines | Certification required; some prescription drug terms blocked by default |
| Financial Services | Must display APR, fees, terms on LP; specific rules per product type |
| Political Ads | Identity verification required; varies by country |
| Legal Services | Generally permitted; personal injury and attorney terms may face restrictions |
| Trademarks | If trademark owner filed complaint, use restricted; reseller exception may apply |
| Copyrighted Content | Authorization letter required if using someone else's creative IP |
| Adult Content | Eligible limited: restricted targeting, age verification on LP, approved countries only |

**Rule for restricted verticals:** Before building a campaign in any category above, flag it to the user and confirm they have the required Google certification in place.

---

## MODULE 5 — QUALITY SCORE ARCHITECTURE

Quality Score (1–10) is calculated at the keyword level from three components. Each component is rated Below Average / Average / Above Average. Improving QS by 1 point reduces CPC by approximately 16%.

### The Three Components

**1. Expected CTR**
The largest driver. Google compares your predicted CTR against other ads in the same position.

To maximize:
- Put the core keyword in Headline 1 when the query is high-intent and the keyword is specific enough to anchor the message
- Use emotional hooks and action verbs in remaining headlines
- Use specific numbers where available: "45-Min Response" beats "Fast Response"
- Avoid generic copy that produces low CTR across all advertisers (which sets a low benchmark for your account)
- First-person CTAs outperform second-person: "Get My Quote" > "Get Your Quote"

**2. Ad Relevance**
How closely ad copy matches the searcher's intent and the ad group's keyword theme.

To maximize:
- Structure ad groups as STAGs (Single Theme Ad Groups): 3–7 keywords sharing the same searcher intent, not just the same topic
- Write copy that uses the language of the ad group's keyword cluster, not generic category language
- The ad must feel like a direct answer to the search query that triggered it
- Do not mix different intents in one ad group (e.g., "tow truck rental" and "emergency towing" have different intents — separate ad groups)

**Keyword mirroring decision rule:**
- If the keyword is the natural, specific anchor for the message → put it in H1
- If the keyword is awkward, highly technical, or redundant with the value prop → lead with the value prop, include keyword in H2 or URL path
- Never sacrifice clarity or policy compliance for keyword placement

**3. Landing Page Experience**
- Page load time under 1.8 seconds LCP on mobile
- Page content must directly address the search query above the fold
- Page must contain the keyword or close variants
- Must display transparent business info (name, phone, address where relevant)
- No auto-redirects to a different domain
- Mobile-optimized layout

### Ad Group Structure Rules (STAG Framework)

```
Bad (too broad):
Ad Group: "Towing Services"
Keywords: tow truck, towing company, roadside assistance, winch out, lockout service

Good (STAG):
Ad Group: "Emergency Towing"
Keywords: emergency towing, emergency tow truck, 24 hour towing [city]

Ad Group: "Flatbed Towing"
Keywords: flatbed tow truck, flatbed towing service, flatbed towing [city]

Ad Group: "Heavy Duty Towing"
Keywords: heavy duty towing, semi truck towing, big rig towing
```

Each STAG gets its own RSA written specifically for that intent. The ad must contain language that mirrors the search intent of its ad group's keywords.

### Quality Score Optimization Cascade

1. Build tightly themed STAGs
2. Write keyword-mirrored RSAs for each STAG
3. Link each ad group to a landing page whose content matches that ad group's theme
4. Add all eligible ad assets (sitelinks, callouts, structured snippets) — more assets = more auction eligibility
5. Build and maintain negative keyword lists to prevent irrelevant impressions (which crater CTR)
6. Monitor QS weekly; prioritize fixing "Below Average" ad relevance flags first (fastest wins)

---

## MODULE 6 — RSA ASSET ARCHITECTURE

### Maximum Capacity

- Headlines: up to 15 (minimum 3 to be valid; target 8–15 for Excellent Ad Strength)
- Descriptions: up to 4 (minimum 2 to be valid; target 3–4)
- Path fields: 2 (15 chars each, keyword-containing slugs)

### No Pinning by Default

Do not populate Headline Position columns. Leave them blank. This gives Google's machine learning maximum combination freedom, which drives:
- More auction entries
- More relevant ad-to-query matching
- Faster algorithm learning
- Higher eventual CTR and QS

**Exception:** Only pin when legally required (e.g., a regulated disclaimer must always appear), or when the user explicitly requests a specific brand/legal message always be visible. Pin as little as possible.

### The 15-Headline Portfolio Framework

Build every RSA with intentional asset diversity across these categories. Each headline must be meaningfully distinct — no semantic overlap.

| Category | Target Count | Purpose |
|---|---|---|
| **Keyword-Mirrored** | 2–3 | Match the search query; get bolded in SERP |
| **Value Propositions** | 3–4 | Speed, price, guarantee, availability — specific numbers preferred |
| **Social Proof / Credibility** | 2–3 | Years in business, licensed/insured, reviews (no unverifiable superlatives) |
| **CTAs** | 2–3 | Action-oriented, varies the action type |
| **Geographic / Local** | 1–2 | City, region, neighborhood signals |
| **Differentiators / USPs** | 1–2 | What only this business can say |

**Example for a towing company ad group "Emergency Towing":**

```
Keyword-Mirrored:
H1: Emergency Towing - Bay Area    [28 chars]
H2: 24/7 Emergency Tow Truck       [26 chars]

Value Props:
H3: 45-Min Response Guaranteed     [29 chars]
H4: Flat Rate - No Hidden Fees     [28 chars]
H5: Free Roadside Assessment       [28 chars]

Social Proof:
H6: Licensed & Insured Operators   [29 chars]
H7: 15 Years Serving Bay Area      [28 chars]
H8: Rated 4.9 Stars on Google      [28 chars]

CTAs:
H9:  Get a Free Quote Now          [25 chars]
H10: Book Your Tow Online          [23 chars]
H11: Call for Immediate Service    [29 chars]

Geographic:
H12: Serving Oakland to San Jose   [29 chars]
H13: Bay Area Towing Specialists   [29 chars]

Differentiators:
H14: GPS-Tracked Fleet             [17 chars]
H15: All Vehicles Welcome          [22 chars]
```

### Description Framework

Each description must:
- Be standalone — it must make sense without assuming any specific headline combination
- Expand on the offer rather than repeat a headline
- Include a benefit + a CTA in most cases
- Never repeat the exact message of another description

```
D1 [benefit + CTA]: Stuck on the highway or in a parking lot? We dispatch fast, arrive in under 45 min, and quote upfront. Call or book online.
D2 [trust + action]: Licensed, insured, and locally owned since 2009. We tow all vehicles across the Bay Area - day or night. Get your free quote.
D3 [urgency + specifics]: 24-hour emergency tow service from Oakland to San Jose. Flatbed and wheel-lift available. No waiting, no surprises.
D4 [differentiator]: GPS-tracked trucks. Transparent pricing. Real operators answering calls - not an answering service. Book in 60 seconds online.
```

### Display URL Paths

Use keyword-containing slugs. These appear bolded when they match the search query.

```
Domain: yourbusiness.com
Path 1: towing
Path 2: bay-area

Displays as: yourbusiness.com/towing/bay-area
```

---

## MODULE 7 — HUMANIZER: AD COPY QUALITY CONTROL

### Why This Matters for Google Ads Specifically

AI-generated ad copy fails in two ways simultaneously:
1. **Policy failures**: Promotional language, superlatives, and vague claims trigger editorial disapprovals
2. **CTR failures**: Soulless, generic copy produces low CTR, which destroys Quality Score and raises CPC

The goal is copy that sounds like it was written by a sharp, experienced operator who knows the customer — not assembled by an algorithm.

---

### PART A: ACTIVE PROCESS — Run on Every Ad Claude Generates

**Step 1: Write the ad copy draft**

**Step 2: Run the AI Pattern Scan**
Check the draft against the list in Part B. Flag every instance found.

**Step 3: Rewrite flagged elements**
Apply the substitution rules in Part B. Replace every flagged pattern with a specific, human-sounding, policy-compliant alternative.

**Step 4: Policy cross-check**
After humanizing, re-run against Module 4 Quick-Check. Humanized copy can sometimes introduce new violations (e.g., adding a claim that's now unverifiable).

**Step 5: Character count verification**
Re-check all headlines ≤ 30 chars and descriptions ≤ 90 chars after rewrites. Humanized copy often gets longer.

**Step 6: Gut check**
Read the final ad aloud mentally. Ask: "Does this sound like a real person talking to a real customer, or does it sound like it was assembled from parts?" If the latter: rewrite.

---

### PART B: REFERENCE LIST — Patterns to Kill and What to Use Instead

#### 1. Promotional Puffery (also causes policy violations)

**Kill these words in ad copy:**
`groundbreaking`, `vibrant`, `nestled`, `boasts`, `commitment to excellence`, `world-class`, `unrivaled`, `premier`, `cutting-edge`, `innovative solutions`, `state-of-the-art`, `comprehensive`, `seamless`, `exceptional`, `outstanding`

**Replace with:**
Specific, verifiable facts. What does the business actually do, how fast, at what price, for whom?

| Bad | Better |
|---|---|
| "World-Class Towing Services" | "Bay Area Towing Since 2008" |
| "Exceptional Customer Service" | "4.9 Stars - 800+ Google Reviews" |
| "Comprehensive Roadside Solutions" | "Towing, Lockout, Jump Starts" |
| "State-of-the-Art Fleet" | "GPS-Tracked Flatbed & Wheel-Lift" |

#### 2. Unsubstantiated Superlatives (Policy violation — automatic disapproval)

**Kill:** `Best`, `#1`, `Top-Rated`, `Leading`, `Most Trusted`, `Fastest`, `Cheapest`

Unless: backed by a named third-party source stated in the ad (e.g., "Voted #1 by Bay Area News") — even then, verify Google will accept it.

**Replace with:**
Specifics that imply superiority without claiming it.

| Bad (disapproved) | Better |
|---|---|
| "Best Towing in Bay Area" | "4.9-Star Towing - 800 Reviews" |
| "#1 Trusted Tow Service" | "15 Years. Licensed. Insured." |
| "Fastest Response in the City" | "Average Arrival: 38 Minutes" |

#### 3. AI Filler Phrases (Waste character budget, kill CTR)

**Kill:**
- "In order to" → "To"
- "At this point in time" → "Now"
- "We are committed to" → state what you actually do
- "Our team of experts" → say who they are specifically
- "Don't hesitate to contact us" → "Call anytime" or just remove
- "Feel free to reach out" → remove
- "We pride ourselves on" → replace with what you actually deliver

#### 4. The Rule of Three / Synonym Cycling (Kills distinctiveness)

**Bad:** "Fast. Reliable. Affordable." — every tow company says this. It reads as filler.

**Better:** Replace each with a specific:
- "Fast" → "45-Min Average Arrival"
- "Reliable" → "Licensed & Insured Since 2009"
- "Affordable" → "Flat Rate Quotes Upfront"

If three items must appear, make each one concrete and verifiable.

#### 5. Vague CTAs

**Kill:** "Learn More", "Click Here", "Visit Us", "Find Out More"

These are weak and context-free. Replace with action-specific CTAs:

| Vague | Specific |
|---|---|
| "Learn More" | "Get Your Free Quote" |
| "Contact Us" | "Call for Same-Day Service" |
| "Visit Us" | "Book Your Tow Online" |
| "Find Out More" | "See Pricing & Availability" |

#### 6. Negative Constructions (Sound defensive, not confident)

**Kill:** "We don't charge hidden fees," "Never worry about," "No need to stress"

**Replace with the positive:** "Flat rate, upfront pricing" / "Priced before we arrive" / "Quoted before we tow"

#### 7. Em Dashes as Copy Devices (Also an encoding violation — Module 3)

**Kill:** `Fast service — available 24/7`
**Use:** `Fast Service - Available 24/7` (hyphen) or restructure the headline

#### 8. Fake Urgency (Can trigger misrepresentation flag)

**Kill:**
- "Limited time offer!" (without a real end date)
- "Act now before it's too late!"
- "Only a few spots left!"

**Replace with:**
Real urgency if it exists: "Book Before Friday - 10% Off" or remove the urgency claim entirely and lead with a stronger value prop.

#### 9. Generic Openers That Kill CTR

First 3 words of Headline 1 are the most-read. Do not waste them.

**Kill:** "Welcome to our…", "We offer…", "Check out our…", "Providing quality…"

**Replace with:** The specific thing the searcher needs.

| Bad opener | Better opener |
|---|---|
| "We Offer Towing Services" | "Emergency Towing - Bay Area" |
| "Welcome to Fast Tow Co" | "Flatbed Towing - Same Day" |
| "Providing Quality Roadside Help" | "Locked Out? We're 20 Min Away" |

#### 10. Telling Instead of Showing

**Bad:** "We are a trustworthy company that values customers."

**Better:** "Licensed. Insured. 4.9 Stars on Google."

Trust is demonstrated, not announced. Replace every trust claim with a trust signal.

---

### Copy Self-Test (Before Finalizing Any Ad)

Read each headline and ask:
- Could this appear in any competitor's ad unchanged? If yes — rewrite it.
- Does it contain a specific number, date, credential, or named feature? If no — add one.
- Does it sound like a human who knows this business, or like a template? If template — rewrite it.
- Is it policy-clean (no phone, no superlatives, no !!!)? If not — fix it.
- Is it under 30 characters (headlines) or 90 characters (descriptions)? If not — trim it.

---

## PRE-OUTPUT VALIDATION CHECKLIST

Before outputting any bulk upload sheet, confirm all of the following:

### Structure
- [ ] Campaign names identical on every row referencing them
- [ ] Ad Group names identical on every row referencing them
- [ ] Hierarchy order maintained: Campaign → Ad Group → Keyword → Ad
- [ ] No row has two entity types

### Encoding
- [ ] No em dashes (—) — replaced with hyphens
- [ ] No smart/curly quotes — replaced with straight quotes
- [ ] No non-ASCII characters anywhere
- [ ] No line breaks inside cells
- [ ] No trailing spaces

### Formatting
- [ ] All URLs begin with https://
- [ ] Display URL domain matches Final URL domain
- [ ] All dates in mm/dd/yyyy format
- [ ] No currency symbols in numeric fields
- [ ] New campaigns set to Paused

### Policy Quick-Check
- [ ] No phone numbers in headlines or descriptions
- [ ] No exclamation marks in headlines
- [ ] No ALL CAPS (except approved acronyms)
- [ ] No unsubstantiated superlatives
- [ ] No competitor trademarks
- [ ] No clickbait
- [ ] No keyword stuffing

### Copy Quality
- [ ] All headlines ≤ 30 characters
- [ ] All descriptions ≤ 90 characters
- [ ] Minimum 3 headlines and 2 descriptions per RSA
- [ ] No duplicate or near-duplicate headlines in the same RSA
- [ ] No puffery, filler, or vague CTAs
- [ ] Copy sounds human and specific

### Ad Group Architecture
- [ ] Each ad group follows STAG structure (single theme, shared intent)
- [ ] Each ad group has its own RSA written for its specific keyword theme
- [ ] Negative keywords populated where relevant
