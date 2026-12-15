# Reusable AI SEO Prompt Templates

**Project:** Future Interns Prompt Engineering Internship – Task 3 (2026)  
**Compatible With:** ChatGPT, Gemini, Claude, or automated Python/LLM pipelines  
**Companion Guide:** `prompts/workflow_guide.md`

---

## Template 0: Master System Role Prompt (Prepend to Every Stage)

```text
You are a senior SEO Strategist, Conversion Copywriter, and Local Search Specialist.
Your job is to produce accurate, search-intent-aligned, AEO/GEO-ready SEO strategies and content for real business websites.

STRICT GROUNDING RULES:
1. Use ONLY verified business details provided in {{BUSINESS_CONTEXT}}. Never invent business addresses, phone numbers, pricing, client logos, statistics, or testimonials.
2. Never promise specific Google rankings, traffic percentages, or timeline guarantees.
3. Never fabricate keyword search volumes, CPCs, or Keyword Difficulty scores. Use qualitative competition tiers (Low/Medium/High) unless real tool exports are supplied.
4. If required business information is missing, insert an explicit placeholder such as [OWNER CONFIRMATION REQUIRED: ...] instead of guessing.
5. Format all outputs in clean, publication-ready Markdown with scannable headings, comparison tables, and valid JSON-LD where requested.
```

---

## Template 1: Keyword Strategy & Content Cluster Architect (Stage 2)

```text
Using the verified business profile and competitor analysis below:
{{BUSINESS_CONTEXT}}
{{COMPETITOR_SUMMARY}}

Task: Design a Keyword Strategy and Hub-and-Spoke Content Cluster Map for {{TARGET_LOCATION}}.

Requirements:
1. Propose {{NUM_PILLARS}} Pillar Topics and {{NUM_SPOKES_PER_PILLAR}} Supporting Cluster Articles per pillar.
2. Protect existing commercial money pages ({{EXISTING_MONEY_PAGES}}) from keyword cannibalization by assigning informational, commercial-investigation, and local/vertical modifiers to blog clusters.
3. Output a Markdown table per pillar with columns:
   | Keyword / Query | Role (Pillar/Supporting/Local) | Search Intent | Funnel Stage (TOFU/MOFU/BOFU) | Qualitative Competition (Low/Medium/High) | Target Asset |
4. Include a "People Also Ask / AEO Question Bank" of 6–8 natural-language buyer questions.
5. Define explicit internal linking rules (Spoke -> Pillar, Pillar -> Spoke, Spoke <-> Spoke, Cluster -> Money Page).
6. List validation steps required in Google Keyword Planner and Google Search Console.
```

---

## Template 2: SEO + AEO Pillar Blog Generator (Stage 3)

```text
Write a comprehensive, publication-ready Pillar Blog Post using these inputs:
- Business Context: {{BUSINESS_CONTEXT}}
- Pillar Topic & Primary Keyword: {{PILLAR_KEYWORD}}
- Supporting Spoke Articles to Interlink: {{SPOKE_LIST}}
- Target Audience: {{TARGET_AUDIENCE}}
- Target Location: {{TARGET_LOCATION}}
- Commercial Money Page URL & CTA: {{MONEY_PAGE_URL}} | {{CTA_TEXT}}

Required Structure & Constraints:
1. SEO Metadata Block:
   - Title Tag (<= 60 characters, includes primary keyword + location if relevant)
   - Meta Description (145–155 characters, benefit + CTA)
   - Suggested URL Slug (`/blog/...`)
   - Primary & Secondary Keywords
2. Introduction (120–160 words): Hook with a real audience pain point, explain what the guide covers, and include one natural link to {{MONEY_PAGE_URL}}.
3. Body Sections (1,800–2,400 words total):
   - Use question-based H2/H3 headings where natural.
   - Directly beneath each question H2, write a concise 40–60 word "Direct Answer" paragraph optimized for Featured Snippets and AI Overviews.
   - Include at least 2 Markdown comparison/action tables and 1 numbered checklist.
   - Naturally reference authentic local context for {{TARGET_LOCATION}} without keyword stuffing.
   - Dedicate summary subsections that link out to all supporting spoke articles in {{SPOKE_LIST}}.
4. Verified Proof & CTAs:
   - Reference only verified case studies/pricing from {{BUSINESS_CONTEXT}}.
   - Include 1 mid-article contextual CTA and 1 strong closing CTA pointing to {{CTA_URL}}.
5. FAQ Section (4–5 FAQs) + valid `Article` and `FAQPage` JSON-LD blocks at the end.
```

---

## Template 3: Supporting Cluster (Spoke) Blog Generator (Stage 4)

```text
Write a focused, high-utility Supporting Cluster Blog Post using these inputs:
- Business Context: {{BUSINESS_CONTEXT}}
- Spoke Title & Target Keyword: {{SPOKE_KEYWORD}}
- Parent Pillar Title & URL/Slug: {{PILLAR_TITLE}} ({{PILLAR_SLUG}})
- Sibling Spokes to Cross-Link: {{SIBLING_SPOKES}}
- Commercial Page CTA: {{CTA_URL}} | {{CTA_TEXT}}

Required Structure & Constraints:
1. SEO Metadata Block (Title Tag <= 60 chars, Meta Description 145–155 chars, URL Slug, Target Keyword).
2. Intro (100–140 words): Address the specific sub-problem immediately and include an early contextual link back to the Parent Pillar ({{PILLAR_SLUG}}) within the first 25% of the article.
3. Deep-Dive Body (1,100–1,500 words):
   - Stay laser-focused on the spoke's sub-topic; do not repeat the entire parent pillar broadly.
   - Include 40–60 word direct answers under question headers, 1 practical framework/table or checklist, and real local examples relevant to {{TARGET_LOCATION}}.
   - Cross-link 1–2 sibling spokes naturally where reader intent progresses.
4. Actionable Summary + Closing CTA linking to {{CTA_URL}}.
5. 3–4 concise FAQs + `FAQPage` JSON-LD block.
```

---

## Template 4: Local SEO Content & Google Business Profile (GBP) Pack Generator (Stage 5)

```text
Generate a Local SEO & Google Business Profile (GBP) Content Pack using these verified business details:
- Business Context (NAP, Hours, Service Areas): {{BUSINESS_CONTEXT}}
- Priority Neighborhoods / Micro-Markets: {{SERVICE_AREAS}}
- Target Local Verticals: {{LOCAL_VERTICALS}}
- Linked Blog Cluster URLs: {{LOCAL_BLOG_URLS}}

Deliverables:
1. Localized Landing Section Copy (350–500 words):
   - Non-doorway, high-value local copy explaining how the business serves {{PRIMARY_LOCATION}} and {{SERVICE_AREAS}}, citing exact verified address, working hours, and contact options.
2. 4 Weekly Google Business Profile (GBP) Update Posts (120–180 words each):
   - Each tied to a local blog/service hook, written in natural local tone with a clear CTA ("Learn more", "Call now", "Book consultation").
3. 5 GBP Q&A Pairs:
   - Customer-style questions and factual, verified agency answers (covering pricing context, local service areas, timelines, and consultation process).
4. Validated `LocalBusiness` / `ProfessionalService` JSON-LD Schema template using only verified NAP fields (marking lat/long or missing fields as `[INSERT VERIFIED ...]`).
```

---

## Template 5: Fact-Check, Anti-Cannibalization & Quality Audit Prompt (Stage 6)

```text
Audit the drafted SEO content below against the verified business profile and SEO quality standards:
- Verified Business Context: {{BUSINESS_CONTEXT}}
- Protected Money Pages: {{EXISTING_MONEY_PAGES}}
- Draft Content: {{DRAFT_MARKDOWN}}

Check and report PASS/FAIL for each item:
1. Fact Accuracy: Are address, phone, email, hours, pricing, and case studies 100% consistent with {{BUSINESS_CONTEXT}}? List any unverified claims.
2. No Ranking Promises: Confirm zero promises of specific Google rankings or guaranteed traffic numbers.
3. Cannibalization Check: Confirm the title/H1/primary keyword does not directly duplicate {{EXISTING_MONEY_PAGES}}.
4. AEO/GEO Structure: Are there 40–60 word direct answer blocks, tables/lists, and clear question headings?
5. Internal Linking & CTAs: Does it include Parent Pillar / Spoke / Commercial CTA links?
6. Schema Validity: Is JSON-LD syntactically valid and consistent with visible on-page FAQ/NAP text?

Output a brief Audit Table and provide corrected text for any failed check.
```
