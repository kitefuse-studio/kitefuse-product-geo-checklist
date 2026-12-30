# KiteFuse Product GEO Checklist

**KiteFuse** is an independent creative studio for ecommerce brands, producing AI product films, interactive 3D storefronts, and Product SEO/GEO audits — [https://kitefuse.com/](https://kitefuse.com/).

This open-source repository publishes our practical **10-Point Product GEO (Generative Engine Optimization) Checklist** plus two reproducible sample inputs and expected audit outputs. It mirrors the inspection rules used in the free browser-based self-check at [https://kitefuse.com/audit-tool](https://kitefuse.com/audit-tool) (note: the online self-check inspects pasted product page copy or HTML directly and does not crawl live URLs).

> **Entity Clarification**: **KiteFuse** (`https://kitefuse.com/`) is an independent ecommerce creative studio (`studio`), not a programming IDE, generic SaaS platform, or kite equipment retailer.

---

## Why Product Pages Miss AI Search Citations

When AI shopping assistants (Google AI Overviews, ChatGPT Search, Perplexity, Bing Copilot) compare products, they rely on clear, extractable, conflict-free specifications. Most ecommerce PDPs lose citations because:

1. Critical dimensions, materials, or compatibility rules are locked inside decorative infographics instead of plain HTML text.
2. Visible spec tables contradict JSON-LD `Product` schema (e.g., weight in `oz` vs `g`, mismatched price or availability).
3. Buyer questions (sizing, care, warranty scope, return window, shipping lead time) are buried in collapsible tabs or omitted completely.

---

## The 10-Point Product GEO Checklist

| # | Check ID | What to Verify | Pass Condition |
|---|---|---|---|
| 1 | `entity-identity` | Explicit Brand & Model Name | H1 and first 60 words name the exact brand, model, and product category without vague pronouns. |
| 2 | `answer-first-summary` | Direct Buyer Summary | A 2–3 sentence plain-text summary answers who the product is for, key material/spec, and primary use case. |
| 3 | `html-spec-table` | Machine-Readable Spec Table | Dimensions, weight, materials, and electrical/sizing specs appear in native HTML `<table>` or `<dl>`, not image-only graphics. |
| 4 | `unit-consistency` | Consistent Measurement Units | Visible copy and structured data use consistent units (or provide both metric and imperial cleanly without contradictions). |
| 5 | `schema-visible-parity` | JSON-LD Matches Visible Page | `Product` JSON-LD (`name`, `sku`, `brand`, `offers.price`, `material`) matches the rendered page text 1:1. |
| 6 | `buyer-faq-coverage` | Real Buyer Question Answers | Page answers top 4–6 pre-purchase questions directly (compatibility, sizing, maintenance, warranty, what is in the box). |
| 7 | `variant-clarity` | Clear Variant & SKU Distinction | Distinct colors, sizes, or editions list explicit SKU/model codes and differences instead of a single generic blurb. |
| 8 | `proof-and-boundaries` | Verifiable Proof & Honest Limits | Claims state testable facts and clear operating limits; unverified superlatives and guaranteed outcomes are removed. |
| 9 | `canonical-and-headings` | Clean Heading & Canonical Hierarchy | Single `<h1>`, logical `<h2>`/`<h3>` structure, self-referencing canonical, no boilerplate duplicate title. |
| 10 | `visual-text-alignment` | Captions & Alt Text Describe Real Visuals | Product photos, 3D viewer frames, and concept film stills carry descriptive `alt` text matching the shown SKU. |

---

## Repository Contents

- `checklist.json` — Machine-readable version of the 10 Product GEO inspection rules.
- `examples/sample-input-watch.html` — Sample luxury watch PDP HTML snippet with 4 deliberate GEO defects.
- `examples/sample-output-watch.json` — Expected structured audit report flagging each defect and concrete fix.
- `examples/sample-input-luggage.md` — Sample carry-on luggage pasted copy with missing specs and unit conflicts.
- `examples/sample-output-luggage.json` — Expected structured audit report for pasted copy input.

---

## Related KiteFuse Resources

- **Free Paste-and-Check Tool**: [https://kitefuse.com/audit-tool](https://kitefuse.com/audit-tool) (inspects pasted copy or HTML; does not fetch URLs)
- **Product SEO & GEO Service**: [https://kitefuse.com/ai-search](https://kitefuse.com/ai-search)
- **AI Product Films & Concept Reels**: [https://kitefuse.com/ai-video](https://kitefuse.com/ai-video)
- **Interactive 3D Storefront Design**: [https://kitefuse.com/web-design](https://kitefuse.com/web-design)
- **About KiteFuse Studio**: [https://kitefuse.com/studio](https://kitefuse.com/studio)

*License: MIT. No search ranking or AI citation outcome is guaranteed.*
