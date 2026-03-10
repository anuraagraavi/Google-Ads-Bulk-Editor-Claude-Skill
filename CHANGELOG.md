# Changelog

All notable changes to this skill are documented here.

---

## [2.0.0] — 2025

### What's New in v2.0

This is a full rebuild of the original v1.0 skill. Every module was either rewritten or added from scratch based on production experience managing Google Ads campaigns and research across Google's official policy documentation, Quality Score mechanics, and RSA best practices.

### Added

**Module 2 — Column Library**
- Complete verified column name reference for all Google Ads Editor row types
- Covers: Campaign, Ad Group, Keyword, Negative Keyword, RSA, Sitelinks, Callouts, Structured Snippets
- Prevents the single most common cause of import failures: fabricated or misnamed headers

**Module 3 — Encoding & Technical Rules**
- Full character prohibition table with safe replacements
- Explicit ban on em dashes, en dashes, smart quotes, bullets, ellipsis characters, trademark symbols, emoji, and all non-ASCII
- Row structure rules: no line breaks in cells, no merged cells, no footer rows
- Resolves "Ambiguous row type" import errors caused by special characters

**Module 4 — Policy Compliance (two-tier)**
- Quick-Check: 20-point pre-output checklist covering all editorial violation categories
- Deep Reference: Full 4-tier violation map (Egregious / Prohibited / Editorial / Restricted)
- Sensitive verticals table: alcohol, gambling, healthcare, financial services, legal, trademarks, copyright, adult content
- Enforcement severity mapped per category (instant suspension vs. 7-day warning vs. fixable disapproval)

**Module 5 — Quality Score Architecture**
- STAG (Single Theme Ad Group) framework replacing outdated broad grouping approach
- Keyword mirroring decision logic (context-dependent, not enforced mechanically)
- QS optimization cascade: STAG structure → keyword-mirrored RSA → matching landing page → full assets → negatives
- CPC reduction math: each +1 QS point ≈ 16% lower CPC
- Landing page experience requirements (1.8s LCP, above-the-fold content match, mobile optimization)

**Module 6 — RSA Asset Architecture**
- 15-headline portfolio framework across 6 semantic categories
- 4-description framework (benefit + CTA structure)
- No-pinning default with documented exception criteria
- Display URL path strategy (keyword-slug generation)
- "Excellent Ad Strength" targeting as default output goal

**Module 7 — Humanizer (Ad Copy Quality Control)**
- 6-step active process that runs on every piece of ad copy generated
- 10-category AI pattern reference with before/after substitutions adapted for ad copy constraints
- Copy Self-Test: any headline that could appear in a competitor's ad unchanged gets rewritten
- Policy-aware: humanizer process feeds back into Quick-Check to catch any violations introduced in rewriting

### Changed

**Module 1 — Structure & Hierarchy (updated from v1.0)**
- Added full match type syntax guide including all 3 negative variants
- Expanded URL rules with display URL path guidance
- Clarified asset removal vs. row deletion behavior
- Tightened naming consistency enforcement

### Removed

Nothing from v1.0 was removed — all original rules are preserved and expanded.

---

## [1.0.0] — Original Release

Initial skill covering:
- Campaign hierarchy enforcement (Account → Campaign → Ad Group → Keyword → Ad)
- Exact header rules
- URL format requirements (https://)
- Date format (mm/dd/yyyy)
- Numeric field rules (no currency symbols)
- Campaign default to Paused
- Keyword editing restrictions (Remove + recreate)
- RSA minimums (3 headlines, 2 descriptions)
- Asset removal via Action = Remove
- Pre-output validation checklist (basic)
