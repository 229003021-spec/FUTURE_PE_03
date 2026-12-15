# AI SEO Blog & Content Cluster Generator — Reusable Workflow Guide

**Project:** Future Interns Prompt Engineering Internship – Task 3 (2026)  
**Purpose:** End-to-end reusable prompt engineering pipeline for generating grounded keyword strategies, content clusters, pillar blogs, supporting blogs, and local SEO assets for any business website.  

---

## 1. Workflow Architecture

The generator uses a **6-Stage Chained Prompt Pipeline**. Each stage passes structured outputs into the next stage so generated articles stay grounded in verified business facts, avoid keyword cannibalization, and maintain consistent internal linking.

```mermaid
flowchart LR
    I["Inputs: Business URL, Location, Audience, Services"] --> S1["Stage 1: Business & Competitor Grounding"]
    S1 --> S2["Stage 2: Keyword & Cluster Architect"]
    S2 --> S3["Stage 3: Pillar Blog Generator"]
    S2 --> S4["Stage 4: Supporting Spoke Generator"]
    S2 --> S5["Stage 5: Local SEO & GBP Pack Generator"]
    S3 --> S6["Stage 6: QA, Fact-Check & Schema Validator"]
    S4 --> S6
    S5 --> S6
```

---

## 2. Standard Input Schema (Variable Dictionary)

Before running the workflow for a new client or business website, populate this input JSON/YAML block:

```yaml
business_profile:
  business_name: ""          # e.g., "DigiMark Agency"
  website_url: ""            # e.g., "https://www.digimarkagency.com/"
  primary_location: ""       # e.g., "Bangalore, Karnataka, India"
  service_areas: []          # e.g., ["BTM Layout", "Koramangala", "HSR Layout", "Whitefield"]
  target_audience: []        # e.g., ["Startups", "SMBs", "Local Clinics & Businesses"]
  core_services: []          # e.g., ["SEO", "Local SEO", "AEO/GEO", "CRO", "PPC"]
  verified_usps: []          # Only claims directly supported by the website
  verified_proof_points: []  # Only published case studies/numbers
  pricing_context: ""        # Optional verified starting price or "Contact for quote"
  primary_cta_url: ""        # e.g., "https://www.digimarkagency.com/contact-us"
  primary_cta_text: ""       # e.g., "Book a Free Growth Audit"
  existing_money_pages: []   # URLs to protect from keyword cannibalization
  existing_blog_topics: []   # Topics already covered so new posts complement rather than duplicate
```

---

## 3. Stage-by-Stage Execution Protocol

| Stage | Input Required | Output Produced | Anti-Hallucination & Quality Guardrail |
| :--- | :--- | :--- | :--- |
| **Stage 1: Business & Competitor Grounding** | `business_profile` + live website/competitor URLs | Verified Business Brief, Audience Pain Points, Competitor Gap Matrix | Never invent addresses, prices, client counts, or testimonials; label missing items as `[NEEDS OWNER CONFIRMATION]`. |
| **Stage 2: Keyword & Cluster Architect** | Stage 1 output | 4 Pillar topics, 16 Supporting spoke topics, Intent classification, AEO Q&As, Internal link map | Never fabricate search volume, CPC, or KD numbers; use qualitative tiers (`Low`/`Medium`/`High`) until validated in GSC/Keyword Planner. |
| **Stage 3: Pillar Blog Generator** | Stage 1 + Stage 2 (1 Pillar + its 4 Spokes) | 1,800–2,500 word comprehensive Pillar Guide + SEO metadata + `Article`/`FAQPage` JSON-LD | Include 40–60 word direct answer boxes under question H2/H3s; link to all 4 spokes + commercial money page. |
| **Stage 4: Supporting Spoke Generator** | Stage 1 + Stage 2 (1 Spoke + Parent Pillar URL/title) | 1,100–1,600 word focused cluster blog + metadata + JSON-LD | Link back to parent Pillar within first 25% of body; cross-link 1–2 sibling spokes; avoid repeating Pillar overview verbatim. |
| **Stage 5: Local SEO & GBP Pack Generator** | Stage 1 (`service_areas`, NAP) + Stage 2 (Local Pillar) | Localized service section, 4 GBP Posts, 5 GBP Q&As, `LocalBusiness` JSON-LD | Avoid thin "city-swap" doorway pages; ground every neighborhood mention in authentic local business context. |
| **Stage 6: QA, Fact-Check & Schema Validator** | Drafted Markdown from Stages 3–5 + Stage 1 facts | Pass/Fail audit report + revised clean draft | Verify zero ranking guarantees, zero unverified metrics, accurate NAP, valid JSON-LD, and clean markdown links. |

---

## 4. Non-Negotiable Content Rules Built Into All Prompts

1. **No Fabricated Claims or Guarantees:** Never promise *"Rank #1 on Google in 30 days"* or *"Guaranteed 10x traffic"*. Use realistic educational framing.
2. **AEO & GEO Readiness:** Structure every H2/H3 question with an immediate 40–60 word concise answer, scannable comparison tables, and explicit entity references.
3. **Strict Anti-Cannibalization:** Blog posts target informational, commercial-investigation, and neighborhood/vertical modifiers—passing link equity to commercial service pages.
4. **Placeholder Hygiene:** Whenever a specific client metric, author name, or internal URL slug is not yet confirmed, emit explicit brackets like `[INSERT VERIFIED CASE STUDY LINK]` rather than guessing.
