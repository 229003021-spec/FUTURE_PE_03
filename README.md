# AI SEO Blog & Content Cluster Generator

## Project Overview

The **AI SEO Blog & Content Cluster Generator** is a structured, prompt-engineered workflow designed to take a real business from initial market/competitor discovery through keyword research, search-intent classification, hub-and-spoke topic mapping, and full publication-ready SEO content generation—complete with local SEO optimization, internal linking verification, and a scored SEO quality audit.

It solves a common problem with generic AI writing: ad-hoc prompts often invent business claims, fabricate SEO metrics, cannibalize core service pages, or produce isolated articles without internal link equity. By splitting the workflow into six parameterized prompt templates grounded in verified research, the system produces consistent, intent-aligned content clusters adaptable to any business website.

---

## Internship Context

This project was developed as part of the **Future Interns Prompt Engineering Internship – Task 3 (2026)**, following a structured ten-day progression from initial business analysis to final SEO auditing and GitHub documentation.

---

## Objectives

- Conduct verified business, audience, competitor, and SEO opportunity research for a real local business.
- Build a transparent keyword universe separating observed Google Search/People Also Ask signals from AI-generated keyword ideas—without fabricating search volume, KD, or CPC metrics.
- Architect a non-cannibalizing **1 Pillar + 4 Supporting Blogs** content cluster aligned with commercial and informational buyer intents.
- Engineer a reusable, variable-driven **six-prompt SEO framework** tested on the demonstration business.
- Produce complete, readable, locally grounded SEO articles with metadata, FAQs, internal links, and factual verification flags.
- Perform a comprehensive internal linking, keyword, heading, local SEO, metadata, and quality audit across all generated content.

---

## Business Profile (Demonstration Case Study)

- **Selected Business:** **DigiMark Agency** *(Sample Demonstration Business)*
- **Website:** https://www.digimarkagency.com/
- **Industry:** Digital Marketing & SEO Agency (Founded in 2015)
- **Headquarters:** 1st Floor, Garuda BHIVE Workspace, BTM Layout Campus, BMTC Complex, Outer Ring Road, Old Madiwala, Kuvempu Nagar, BTM 2nd Stage, Bengaluru, Karnataka – 560076, India
- **Core Services (Verified):** Search Engine Optimization (SEO), Local SEO & Google Business Profile optimization, AI Search Optimization (AEO & GEO), Conversion Rate Optimization (CRO), Paid Search / PPC (Google Ads), Social Media Marketing, Website Design & Development, SEO Content Writing, Video Production, Branding, and GA4/Looker Studio Analytics.
- **Target Audience:** Startups, small and medium businesses (SMBs), local businesses (such as clinics, retail, and real estate), and growing companies in Bangalore and broader India.
- **Published Pricing Baseline:** Integrated growth packages cited from ₹39,999/month following consultation/audit (general sector range noted on-site as ₹25,000–₹2,00,000+/month).

---

## Tools Used

- **Antigravity:** Agentic development workspace used to author, organize, edit, and audit all Markdown and CSV deliverables.
- **Google Search (Web Research):** Used for live verification of DigiMark Agency, competing Bangalore agencies (**First Launch**, **Ralecon**, **BrandStory**), observed autocomplete patterns, and People Also Ask (PAA) questions (`December 15, 2026`).
- **Markdown & CSV:** Structured documentation, planning tables, and prompt templates.
- **GitHub (Repository Preparation):** Directory structuring, README documentation, and submission readiness checks *(not uploaded or published unless authorized)*.

---

## Project Workflow (10-Day Progression)

1. **Day 1 — Business Analysis:** Shortlisted Bangalore digital marketing agencies, selected DigiMark Agency, profiled target audiences, benchmarked 3 competitors, and identified SEO opportunities.
2. **Day 2 — Keyword Research & Intent Analysis:** Built a 28-keyword dataset (`keyword_research.csv`), classified search intents, documented long-tail/local terms, and prioritized targets qualitatively.
3. **Day 3 — Content Cluster Planning:** Selected 1 Pillar topic + 4 complementary Supporting topics with zero primary-keyword cannibalization, internal linking plan, and 5-week publishing calendar.
4. **Day 4 — Prompt System Development:** Built 6 modular prompt templates (`01`–`06`), usage documentation, and ran validation tests on Prompts 2, 3, and 6 with documented refinements.
5. **Day 5 — Pillar Blog Outline:** Created a detailed SEO/AEO outline, keyword placement plan, and relative link map for the Pillar Blog.
6. **Day 6 — Complete Pillar Blog:** Drafted `content/pillar_blog.md` following the approved outline with metadata, FAQs, verified business context, and references.
7. **Day 7 — Supporting Blogs 1 and 2:** Drafted `supporting_blog_1.md` (Local GBP for Bangalore Clinics) and `supporting_blog_2.md` (SEO vs. Google Ads for Bangalore Startups), plus a cross-article audit.
8. **Day 8 — Supporting Blogs 3 and 4 + Local SEO:** Drafted `supporting_blog_3.md` (Website Traffic With No Leads / CRO) and `supporting_blog_4.md` (Bangalore Agency Pricing & Selection) alongside `seo_strategy/local_seo_strategy.md`.
9. **Day 9 — Internal Linking & Complete SEO Audit:** Verified bidirectional links, fixed missing Day 7→Day 8 sibling cross-links and oversized meta descriptions, and scored all 5 articles in `seo_strategy/seo_quality_audit.md`.
10. **Day 10 — Documentation & Submission Prep:** Organized final deliverables, verified consistency, updated `README.md`, and produced `FINAL_PROJECT_REPORT.md`.

---

## Content Cluster

| Blog ID | Type | Title | Primary Keyword | Search Intent | File |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PILLAR-01** | Pillar Blog | Digital Marketing Services for Small Businesses & Startups in Bangalore: A Practical Growth Guide | `digital marketing services for small businesses in Bangalore` | Commercial | [pillar_blog.md](content/pillar_blog.md) |
| **SPOKE-01** | Supporting Blog 1 | How to Optimize Google Business Profile for Clinics & Local Businesses in Bangalore | `how to optimize Google Business Profile for clinics in Bangalore` | Informational | [supporting_blog_1.md](content/supporting_blog_1.md) |
| **SPOKE-02** | Supporting Blog 2 | Is SEO Better Than Google Ads for Small Businesses & Startups in Bangalore? | `is SEO better than Google Ads for small business in Bangalore` | Commercial | [supporting_blog_2.md](content/supporting_blog_2.md) |
| **SPOKE-03** | Supporting Blog 3 | Why Is My Business Website Getting Traffic But No Leads? (A CRO Fix Guide) | `why is my business website getting traffic but no leads` | Informational | [supporting_blog_3.md](content/supporting_blog_3.md) |
| **SPOKE-04** | Supporting Blog 4 | How Much Do Digital Marketing Agencies Charge in Bangalore? (2026 Pricing & Selection Guide) | `how much do digital marketing agencies charge in Bangalore` | Commercial | [supporting_blog_4.md](content/supporting_blog_4.md) |

---

## Prompt Engineering System

The `prompts/` directory provides six independent yet interconnected prompt templates designed for reuse across any business niche without rewriting prompt logic:

- **Prompts:** Business Analysis (`01`) → Keyword Research (`02`) → Content Cluster (`03`) → Pillar Blog (`04`) & Supporting Blog (`05`) → Local SEO & Internal Linking Optimizer (`06`).
- **Customizable Variables:** `{{business_name}}`, `{{business_type}}`, `{{website_url}}`, `{{location}}`, `{{service_area}}`, `{{services}}`, `{{target_audience}}`, `{{business_goals}}`, `{{primary_keyword}}`, `{{secondary_keywords}}`, `{{search_intent}}`, `{{pillar_topic}}`, and `{{niche_sensitivity}}`.
- **Built-In Guardrails:** Prohibits fabricated stats/testimonials, keyword stuffing, doorway city pages, and ranking guarantees; enforces missing-input flags and expert review notices for medical, financial, or legal niches. See [prompts/prompt_usage_guide.md](prompts/prompt_usage_guide.md) and [prompts/prompt_testing_report.md](prompts/prompt_testing_report.md).

---

## SEO Strategy

- **Keyword & Anti-Cannibalization Strategy:** Commercial head terms (`SEO services in Bangalore`, `digital marketing agency in Bangalore`) remain protected on existing commercial pages (`/seo-company-in-bangalore`), while the 5 cluster blogs target distinct commercial-investigation, informational, diagnostic, and local-vertical modifiers.
- **Search Intent & Heading Structure:** Every article uses one clear `H1`, logical `H2`–`H3` subheadings, scannable tables/checklists, concise direct answers for AI/Featured Snippet extraction, and intent-matched FAQs.
- **Internal Linking:** Hub-and-spoke links connect `pillar_blog.md` bidirectionally with `supporting_blog_1.md`–`supporting_blog_4.md`, link contextually between sibling spokes, and route ready buyers to commercial service/contact pages.
- **Local SEO:** Bounded strictly to DigiMark Agency's verified Bengaluru footprint (BTM 2nd Stage, Outer Ring Road, Koramangala, HSR Layout, Jayanagar, Indiranagar, Whitefield) without thin doorway pages.

---

## Quality Assurance

- **Factual Verification:** External business claims cite verified public sources; unconfirmed items (exact live case study URLs, primary NAP phone preference, healthcare ad compliance review) are explicitly flagged.
- **Day 9 Complete Audit (`seo_strategy/seo_quality_audit.md`):** Scored all five articles against a weighted 100-point rubric (`88`–`92/100`), added missing Day 7→Day 8 sibling links in `supporting_blog_1.md` and `supporting_blog_2.md`, trimmed oversized meta descriptions, and logged title-shortening recommendations requiring approval.

---

## Folder Structure

```text
FUTURE_PE_03/
|-- prompts/
|   |-- 01_business_analysis_prompt.md
|   |-- 02_keyword_research_prompt.md
|   |-- 03_content_cluster_prompt.md
|   |-- 04_pillar_blog_prompt.md
|   |-- 05_supporting_blog_prompt.md
|   |-- 06_local_seo_internal_linking_prompt.md
|   |-- prompt_usage_guide.md
|   |-- prompt_testing_report.md
|
|-- research/
|   |-- business_profile.md
|   |-- target_audience_analysis.md
|   |-- competitor_analysis.md
|   |-- seo_opportunities.md
|   |-- keyword_research.csv
|   |-- search_intent_analysis.md
|   |-- long_tail_keywords.md
|   |-- local_seo_keywords.md
|   |-- keyword_prioritization.md
|   |-- content_cluster_strategy.md
|   |-- content_planning_table.csv
|   |-- internal_linking_plan.md
|   |-- content_calendar.md
|
|-- content/
|   |-- pillar_blog_outline.md
|   |-- pillar_blog.md
|   |-- supporting_blog_1.md
|   |-- supporting_blog_2.md
|   |-- supporting_blog_3.md
|   |-- supporting_blog_4.md
|
|-- seo_strategy/
|   |-- local_seo_strategy.md
|   |-- internal_linking_map.md
|   |-- seo_quality_audit.md
|
|-- README.md
|-- FINAL_PROJECT_REPORT.md
```

*(Note: Early exploratory prototype files created prior to Days 2–10 detailed specifications remain in `strategy/` and alongside older draft filenames in `content/` / `prompts/` and should be archived or removed manually before pushing to a clean production repository.)*

---

## Limitations

- **No Proprietary Keyword Metrics:** Exact monthly search volume (MSV), Keyword Difficulty (KD), and CPC values were not retrieved from paid SEO tools (Google Keyword Planner, Ahrefs, or Semrush) and are marked `Unavailable`.
- **No Live Ranking, Traffic, or Conversion Data:** Articles are pre-publication Markdown drafts and have not been published, indexed by Google, or measured in live Google Search Console / GA4 accounts.
- **Pending Human Sign-Offs:** Business-owner confirmations (case study URLs, starter retainer scope, primary phone preference, shortened SERP SEO titles, and healthcare ad compliance on `supporting_blog_1.md`) are required prior to live publishing.

---

## Conclusion

This project demonstrates a complete, disciplined **Prompt Engineering + Technical SEO Workflow**—transforming raw business research into a validated keyword universe, a non-cannibalizing five-article content cluster, a reusable six-prompt generation system, and an audited local SEO package ready for human review and CMS deployment.
