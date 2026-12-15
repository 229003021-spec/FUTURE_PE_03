# Prompt System Usage Guide — AI SEO Blog & Content Cluster Generator

**Project:** Future Interns Prompt Engineering Internship – Task 3 (2026)  
**System Version:** 1.0 (6-Prompt Modular Architecture)  
**Demonstration Business:** DigiMark Agency, Bangalore, India (`https://www.digimarkagency.com/`)  

---

## 1. System Overview: Why Each Prompt Exists & How They Connect

The prompt engineering system replaces ad-hoc, one-off blog prompting ("write me an SEO blog about X") with a **six-stage, variable-driven production pipeline**. Breaking the workflow into six specialized prompts prevents hallucinated business details, eliminates keyword cannibalization, and enforces consistent internal linking.

```mermaid
flowchart TD
    P1["Prompt 1: Business Analysis Generator"] -->|"Verified Business Profile, Pain Points & Opportunities"| P2["Prompt 2: Keyword Research & Search Intent Generator"]
    P1 -->|"Verified Business Profile"| P3["Prompt 3: Content Cluster Generator"]
    P2 -->|"Prioritized Keywords & Intent Map"| P3
    P3 -->|"Pillar Topic & Spoke Map"| P4["Prompt 4: Pillar Blog Generator"]
    P3 -->|"Individual Spoke Specs & Pillar Slug"| P5["Prompt 5: Supporting Blog Generator"]
    P4 -->|"Pillar Outline/Draft"| P6["Prompt 6: Local SEO & Internal Linking Optimizer"]
    P5 -->|"Supporting Outlines/Drafts"| P6
    P1 -->|"Verified Location, Service Area & NAP"| P6
```

### Purpose, Inputs, and Outputs of Each Prompt

| Prompt File | Why It Exists | Required Inputs | Expected Output |
| :--- | :--- | :--- | :--- |
| `01_business_analysis_prompt.md` | Grounds the entire workflow in real business facts and prevents AI from inventing services, prices, or audiences. | `business_name`, `business_type`, `website_url`, `location`, `service_area`, `services`, `target_audience`, `business_goals`, `niche_sensitivity` | Verified Business Profile, Target Audience, Pain Points, SEO & Content Opportunities, Missing Info List |
| `02_keyword_research_prompt.md` | Separates real observed search signals from AI ideas, prevents fake search-volume numbers, and classifies search intent accurately. | Prompt 1 profile + `observed_search_data`, `protected_money_pages` | CSV Keyword Table (20–30 terms), Intent Classification, Long-Tail & Local Lists, Qualitative Prioritization |
| `03_content_cluster_prompt.md` | Architects a non-cannibalizing hub-and-spoke cluster before a single paragraph of blog copy is written. | `business_profile`, `keyword_research`, `location`, `business_objectives`, `existing_pages_and_blogs` | 1 Pillar + 3–5 Supporting Blogs, Content Planning Table, Cluster Relationships, Internal Linking & Calendar |
| `04_pillar_blog_prompt.md` | Generates comprehensive, intent-aligned pillar articles with AEO structure, tables, FAQs, and links to all spokes. | Approved Pillar spec + `business_profile`, `supporting_blogs_list`, `cta_url` | Full SEO Metadata, H1–H3 Pillar Article, FAQs, Conclusion, CTA, Fact-Check Note |
| `05_supporting_blog_prompt.md` | Generates focused supporting blogs that solve narrow buyer questions and pass link equity back to the Pillar Blog. | Approved Spoke spec + `pillar_topic`, `pillar_slug`, `sibling_blogs`, `business_information` | Full SEO Metadata, Deep-Dive Spoke Article, Early Pillar Link, Sibling Cross-Links, FAQs, CTA |
| `06_local_seo_internal_linking_prompt.md` | Adapts content cleanly for verified service areas without doorway spam and finalizes anchor-text architecture. | `location`, `service_area`, `verified_nap`, `business_services`, `pillar_blog`, `supporting_blogs`, `target_keywords` | Local Keyword Map, Location Enhancements, Local FAQs, Internal Linking Matrix, Local SEO Checklist |

---

## 2. How Another Business Can Reuse This System

To deploy this workflow for **any new business** (e.g., a dental clinic in Pune, a B2B SaaS startup in SaaS/Fintech, or an e-commerce store in Mumbai), you **do not rewrite the prompts**. Simply replace the `{{variable}}` placeholders:

### Step-by-Step Reuse Workflow
1. **Gather Verified Business Inputs:** Collect the client's real website URL, exact NAP (Name, Address, Phone), verified service areas, actual services, and any public pricing or case studies.
2. **Run Prompt 1 (`01_business_analysis_prompt.md`):** Paste the business variables. Review the `Missing Information` section with the business owner and fill gaps before continuing.
3. **Run Prompt 2 (`02_keyword_research_prompt.md`):** Run live Google Search / Autocomplete / People Also Ask checks (or export Google Search Console / Keyword Planner data) and pass them into `{{observed_search_data}}`.
4. **Run Prompt 3 (`03_content_cluster_prompt.md`):** Feed Prompt 1 + Prompt 2 outputs and list existing URLs in `{{existing_pages_and_blogs}}` so the AI avoids duplicating existing pages. Approve the 1 Pillar + 3–5 Spokes plan.
5. **Run Prompt 4 (`04_pillar_blog_prompt.md`) & Prompt 5 (`05_supporting_blog_prompt.md`):** Execute Prompt 4 once for the Pillar, then run Prompt 5 once per approved Supporting Blog.
6. **Run Prompt 6 (`06_local_seo_internal_linking_prompt.md`):** Pass all planned/drafted cluster articles and verified `{{service_area}}` details to finalize local FAQs, GBP alignment, and exact anchor links.
7. **Human Fact-Check & Sensitive Niche Review:** Verify every `[VERIFY/INSERT ...]` placeholder, factual claim, and URL slug. If `{{niche_sensitivity}}` is Medical, Financial, or Legal, route drafts to a qualified domain expert before publishing.

### Example Variable Swap (Reusing for a Different Business)
| Variable | Demonstration Business (Current) | Example Reuse Business (Dental Clinic) |
| :--- | :--- | :--- |
| `{{business_name}}` | `DigiMark Agency` | `[Client Dental Clinic Name]` |
| `{{business_type}}` | `Digital Marketing Agency` | `Multi-Specialty Dental Clinic` |
| `{{location}}` | `Bangalore, Karnataka, India` | `Pune, Maharashtra, India` |
| `{{service_area}}` | `BTM Layout, Koramangala, HSR Layout, Bengaluru` | `Kothrud, Karve Nagar, Pune` |
| `{{services}}` | `SEO, Local SEO, AEO/GEO, CRO, Paid Search, Web Design` | `Dental Implants, Root Canal, Orthodontics, Preventive Care` |
| `{{niche_sensitivity}}` | `Standard` | `YMYL / Sensitive (Medical — Dentist Review Required)` |

---

## 3. How This Prompt System Reduces Repetitive Work

- **Eliminates Re-Prompting From Scratch:** Strategists swap structured variables in minutes instead of writing bespoke 500-word instructions for every client or article.
- **Scales Across Entire Clusters Consistently:** Prompt 5 can be executed 3–5 times in sequence (or via an API loop) while maintaining identical tone, business facts, and parent-pillar linking rules.
- **Built-In Quality & Compliance Guardrails:** Every prompt already enforces anti-cannibalization checks, zero fabricated metrics, non-ranking-promise language, and validation checklists—dramatically cutting manual editing time.
- **CMS & Automation Ready:** Consistent Markdown output sections and CSV-compatible tables allow easy ingestion into Notion, Google Sheets, Airtable, or automated Python/LLM content workflows.
