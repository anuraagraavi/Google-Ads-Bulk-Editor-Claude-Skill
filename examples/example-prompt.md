# Example Prompt — Local Towing Company Campaign

This is the exact prompt used to generate `example-towing-campaign.csv`.
Use this as a template for your own campaign briefs.

---

## The Prompt

```
Build a Google Ads bulk upload sheet for HeavyTowPro.

Business: Local towing company serving the San Francisco Bay Area
Website: https://heavytowpro.com

Campaign: DG Light and Medium Towing
Goal: Phone calls and form fill leads
Target area: Bay Area - Oakland, San Jose, San Francisco, Fremont, Hayward
Budget: $80/day
Bid strategy: Manual CPC
Landing page: https://heavytowpro.com/towing

Ad Groups needed:
1. Emergency Towing (24/7 emergency tow requests)
2. Flatbed Towing (vehicle transport, flatbed-specific searches)
3. Local Towing Bay Area (general local towing searches)

Keywords: Research and suggest appropriate keywords for each ad group.
Include phrase and exact match variants. Add campaign-level negative keywords
to block: roadside assistance, AAA, insurance, DIY, free, towing jobs,
towing trailer.

Trust signals:
- Licensed and insured
- 15 years serving the Bay Area
- 4.9 stars on Google
- 45-minute average arrival time
- Flat rate pricing, upfront quotes
- GPS-tracked fleet

Please include:
- Full RSA copy for each ad group (aim for 10+ headlines each)
- Callout assets
- Sitelinks with descriptions
- Negative keywords at campaign level
```

---

## Notes on This Prompt

**Why it works well:**

1. **Named trust signals** — specific numbers ("15 years," "4.9 stars," "45 minutes") give the Humanizer module concrete facts to use instead of vague claims

2. **Explicit landing page URL** — allows the skill to populate Final URLs correctly and flag if the URL doesn't meet requirements

3. **Pre-supplied negative keywords** — saves time and gets the negatives right from day one instead of discovering waste after the campaign runs

4. **Specified ad group intent** — "24/7 emergency tow requests" tells the STAG framework exactly what intent to write copy around

5. **Asset request** — asking for callouts and sitelinks in the same prompt means one complete output, not multiple follow-up prompts

---

## What to Add for Better Output

The more detail you provide, the tighter the copy. Consider adding:

- **Specific pricing** if you can advertise it: "Tows from $75"
- **Service area landmarks**: "Serving I-880, I-580, Highway 101 corridors"
- **Certifications**: "AAA-approved," "California BIT compliant," "CDL-licensed operators"
- **Response time guarantees**: "30-minute guarantee or $20 off"
- **Unique differentiators**: anything the business offers that competitors don't

---

## What to Avoid in Your Brief

- Giving Claude a brief with superlatives already in it ("we're the best towing company") — the Humanizer will catch and replace these, but it's cleaner to start without them
- Vague service descriptions that don't map to specific keyword intent
- Missing landing page URLs — the skill will ask, but you'll save a round trip
- Unclear geographic targeting — "Bay Area" is fine; "West Coast" needs narrowing before building
