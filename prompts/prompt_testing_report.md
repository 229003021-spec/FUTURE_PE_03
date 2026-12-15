# Prompt Testing & Validation Report

**Project:** Future Interns Prompt Engineering Internship – Task 3 (2026)  
**Test Case Business:** DigiMark Agency (`https://www.digimarkagency.com/`), Bangalore, India  
**Test Date:** December 15, 2026  

---

## 1. Testing Scope & Methodology

Three of the six reusable prompts were tested against real, verified inputs from DigiMark Agency (`research/business_profile.md`, `research/keyword_research.csv`, and `research/content_cluster_strategy.md`):
1. **Test 1:** `prompts/02_keyword_research_prompt.md` (Prompt 2 – Keyword Research & Search Intent Generator)
2. **Test 2:** `prompts/03_content_cluster_prompt.md` (Prompt 3 – Content Cluster Generator)
3. **Test 3:** `prompts/06_local_seo_internal_linking_prompt.md` (Prompt 6 – Local SEO & Internal Linking Optimizer)

*Note on Scope:* Prompts 2, 3, and 6 were selected for live Day 4 validation so that the full reusable strategy and optimization chain could be verified without prematurely generating full final pillar/supporting blog articles.

---

## 2. Test 1 — Prompt 2 (`02_keyword_research_prompt.md`)

### A. Test Inputs Supplied
- `{{business_name}}`: `DigiMark Agency`
- `{{business_type}}`: `Digital Marketing Agency`
- `{{location}}`: `Bangalore, Karnataka, India`
- `{{service_area}}`: `BTM Layout, Koramangala, HSR Layout, Jayanagar, Indiranagar, Whitefield, Outer Ring Road (Bengaluru)`
- `{{services}}`: `SEO, Local SEO & GBP Optimization, AEO/GEO, CRO, Google Ads / PPC, Social Media Marketing, Web Design & Content`
- `{{target_audience}}`: `Startups, SMBs, Local Businesses (clinics, retail, real estate), Growing Companies`
- `{{customer_problems}}`: `Low Google Maps visibility, rising paid ad CAC, traffic without leads (CRO leaks), opaque agency reporting`
- `{{observed_search_data}}`: `Live Google Search/PAA/Autocomplete observations from 2026-12-15 (e.g., "digital marketing agency in bangalore cost", "how much do digital marketing agencies charge in Bangalore", "seo services cost in bangalore per month")`
- `{{protected_money_pages}}`: `https://www.digimarkagency.com/, https://www.digimarkagency.com/seo-company-in-bangalore`

### B. Representative Output Excerpt (Observed During Day 2 Execution)
```csv
Keyword,Keyword Type,Search Intent,Target Audience,Related Service,Location,Primary or Secondary,Business Relevance,Research Source,Verification Status
digital marketing services for small businesses in Bangalore,Primary,Commercial,Small Businesses; Local Businesses,Digital Marketing & Local Growth,Bangalore,Primary,High,Google Search & Autocomplete Pattern (2026-12-15),Observed Search Suggestion
how much do digital marketing agencies charge in Bangalore,Long-Tail,Commercial,Small Business Owners; Startup Founders,Full-Service Digital Marketing,Bangalore,Secondary,High,Google People Also Ask (2026-12-15),Observed PAA Question
why is my business website getting traffic but no leads,Long-Tail,Informational,Startups; SMBs,Conversion Rate Optimization (CRO),Bangalore / India,Secondary,High,AI-Generated Keyword Idea (2026-12-15),AI-Generated Keyword Idea (Unverified Volume)
```

### C. Evaluation & Weaknesses Identified
| Criterion | Result | Notes |
| :--- | :---: | :--- |
| Intent classification accuracy (`Commercial` vs. `Transactional`) | **Pass** | Correctly distinguished evaluation queries (*cost*, *how to choose*) from hiring queries (*SEO services in Bangalore*). |
| No fabricated volume/KD/CPC metrics | **Pass** | Marked all proprietary metrics as `Unavailable` pending Google Keyword Planner/GSC export. |
| CSV structural safety | **Weakness Found** | Initial prompt draft did not explicitly prohibit commas inside multi-value cells (`Target Audience`) or clarify how to tag `Navigational` brand keywords under `Primary or Secondary`. |

### D. Prompt Refinement Applied
Updated `prompts/02_keyword_research_prompt.md` Section 6 (`Output Format`) to add:
- Explicit **CSV Formatting Rule** requiring semicolons (`;`) inside multi-value cells.
- Explicit **Navigational Rule** routing brand queries to `Secondary` + brand/GBP protection rather than blog topics.

---

## 3. Test 2 — Prompt 3 (`03_content_cluster_prompt.md`)

### A. Test Inputs Supplied
- `{{business_profile}}`: Summary from `research/business_profile.md` (BTM Layout HQ, starting pricing ₹39,999/mo, Healthcare & Local Clinic proof points)
- `{{keyword_research}}`: 28-keyword output from Test 1 (`research/keyword_research.csv`)
- `{{location}}`: `Bangalore, Karnataka, India`
- `{{business_objectives}}`: `Attract relevant organic visitors, generate qualified enquiries, build topical authority, improve local search visibility`
- `{{num_supporting_blogs}}`: `4`
- `{{existing_pages_and_blogs}}`: `Homepage, /seo-company-in-bangalore, /contact-us, plus existing /blog posts on AEO vs GEO vs SEO and ChatGPT brand mentions (2026)`

### B. Representative Output Excerpt (Observed During Day 3 Execution)
- **Pillar (`PILLAR-01`):** *Digital Marketing Services for Small Businesses & Startups in Bangalore: Complete 2026 Growth Guide* (`/blog/digital-marketing-services-small-businesses-bangalore`, Commercial)
- **Supporting Spokes:**
  - `SPOKE-01`: *How to Optimize Google Business Profile for Clinics & Local Businesses in Bangalore* (Informational)
  - `SPOKE-02`: *Is SEO Better Than Google Ads for Small Businesses & Startups in Bangalore?* (Commercial)
  - `SPOKE-03`: *Why Is My Business Website Getting Traffic But No Leads? (A CRO Fix Guide)* (Informational)
  - `SPOKE-04`: *How Much Do Digital Marketing Agencies Charge in Bangalore? (2026 Pricing & Selection Guide)* (Commercial)

### C. Evaluation & Weaknesses Identified
| Criterion | Result | Notes |
| :--- | :---: | :--- |
| Distinct primary keywords & zero cannibalization | **Pass** | All 5 articles map to unique primary keywords and avoid `/seo-company-in-bangalore` head terms. |
| Integration with existing published blog archive | **Weakness Found** | Initial prompt draft mentioned avoiding duplication of `{{existing_pages_and_blogs}}`, but did not require explicitly listing cross-links back to relevant *already-published* blog posts (such as DigiMark Agency's existing 2026 AEO/GEO articles). |
| CSV table export hygiene | **Weakness Found** | Needed explicit semicolon delimiter guidance for `Secondary Keywords` and `Target Audience` columns. |

### D. Prompt Refinement Applied
Updated `prompts/03_content_cluster_prompt.md` Section 6 (`Output Format`) to mandate:
- Semicolon (`;`) delimiters inside multi-value CSV cells.
- An explicit **Existing Blog Cross-Linking Bridge** inside Section 4 (`Cluster Architecture & Internal Linking Map`).

---

## 4. Test 3 — Prompt 6 (`06_local_seo_internal_linking_prompt.md`)

### A. Test Inputs Supplied
- `{{business_name}}`: `DigiMark Agency`
- `{{location}}`: `Bangalore, Karnataka, India`
- `{{service_area}}`: `BTM Layout (BTM 2nd Stage), Old Madiwala, Outer Ring Road, Koramangala, HSR Layout, Jayanagar, Indiranagar, Whitefield (Bengaluru)`
- `{{verified_nap}}`: `1st Floor, Garuda BHIVE Workspace, BTM Layout Campus, BMTC Complex, Outer Ring Road, Old Madiwala, Kuvempu Nagar, BTM 2nd Stage, Bengaluru – 560076 | +91 91873 75459 / +91 88843 30607 | info@digimarkagency.com | Mon–Sat 9:30 AM – 7:00 PM IST`
- `{{business_services}}`: `SEO, Local SEO & GBP Optimization, AEO/GEO, CRO, Google Ads, Web Design`
- `{{pillar_blog}}` & `{{supporting_blogs}}`: `PILLAR-01` and `SPOKE-01`–`SPOKE-04` from Test 2
- `{{existing_service_pages}}`: `https://www.digimarkagency.com/seo-company-in-bangalore, https://www.digimarkagency.com/contact-us`

### B. Representative Output Excerpt
- **Verified Scope Check:** Accepted only BTM Layout, ORR, Koramangala, HSR Layout, Jayanagar, Indiranagar, and Whitefield; flagged latitude/longitude coordinates and external profile URLs as `[INSERT VERIFIED ...]` rather than guessing.
- **Internal Linking Matrix Excerpt:**
  - *Source:* `SPOKE-01` Intro → *Target:* `PILLAR-01` → *Anchor:* `"complete digital marketing guide for small businesses in Bangalore"` → *Rationale:* Connects clinic GBP optimization to broader SMB acquisition strategy.
  - *Source:* `SPOKE-02` Pre-Launch Section → *Target:* `SPOKE-03` → *Anchor:* `"diagnosing why traffic fails to convert into leads"` → *Rationale:* Prevents startups from sending paid clicks to unconverting landing pages.
- **Local FAQs Excerpt:** Confirmed in-person consultation availability at Garuda BHIVE Workspace (BTM 2nd Stage), ₹39,999/month starting plan scope, and client-owned GA4/Google Ads policy.

### C. Evaluation & Weaknesses Identified
| Criterion | Result | Notes |
| :--- | :---: | :--- |
| Strict adherence to verified service areas & NAP | **Pass** | Zero unverified cities, zero invented coordinates or fake review claims. |
| Non-doorway local recommendations | **Pass** | Recommended neighborhood-relevant guides and GBP alignment instead of doorway city pages. |
| Existing local money-page conflict prevention | **Weakness Found** | Initial prompt did not explicitly check whether proposed local recommendations overlapped with existing local URLs in `{{existing_service_pages}}` (e.g., `/seo-company-in-bangalore`), nor did it separate GBP Update & Q&A syncing cleanly. |

### D. Prompt Refinement Applied
Updated `prompts/06_local_seo_internal_linking_prompt.md` Section 6 (`Output Format`) to add:
- An explicit **Existing Local Page Conflict Check & Keyword Mapping** section before recommending new local URLs or content enhancements.
- Explicit **weekly Google Business Profile post & Q&A sync plan** requirements inside `Location-Specific Content Recommendations`.

---

## 5. Overall System Validation Summary

- **Reusability Verified:** All 6 prompts rely strictly on `{{variable}}` placeholders and shared Markdown/CSV interfaces, allowing rapid adaptation to new industries (e.g., healthcare, SaaS, retail, legal) by updating inputs only.
- **Safety & Anti-Hallucination Verified:** Tested outputs consistently avoided fabricated search volumes, ranking guarantees, and unverified locations while isolating missing data into explicit `[VERIFY/INSERT ...]` flags.
- **Next Stage Readiness:** The prompt engineering system is validated and ready for Day 5+ execution (generating the full final `PILLAR-01` and `SPOKE-01`–`SPOKE-04` blog articles upon approval).
