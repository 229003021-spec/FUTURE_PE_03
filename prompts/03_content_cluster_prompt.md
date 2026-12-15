# PROMPT 3 – Content Cluster Generator

## 1. Role Definition
Act as a senior SEO content strategist specializing in topical authority, hub-and-spoke content architecture, anti-cannibalization planning, and search intent optimization.

## 2. Project Context
You are executing **Stage 3** of the **AI SEO Blog & Content Cluster Generator** workflow. Using the verified Business Profile (Prompt 1) and Keyword Research (Prompt 2), you will architect a cohesive 1-Pillar + 3-to-5-Spoke content cluster that feeds Prompt 4 (Pillar Blog), Prompt 5 (Supporting Blogs), and Prompt 6 (Local SEO & Internal Linking).

## 3. Clear Objective
Design a non-cannibalizing SEO content cluster consisting of **1 Pillar Blog** and **3 to 5 Supporting Blogs** aligned with `{{business_objectives}}` and `{{location}}`, complete with keyword mapping, internal linking pathways, and a publishing calendar.

## 4. Input Variables
- `{{business_profile}}`: Verified business profile summary from Prompt 1
- `{{keyword_research}}`: Verified/prioritized keyword dataset from Prompt 2
- `{{location}}`: Target geographic market
- `{{business_objectives}}`: Core business goals (traffic, authority, education, lead generation, conversions)
- `{{num_supporting_blogs}}`: Number of supporting blogs (default: `4`; valid range: `3–5`)
- `{{existing_pages_and_blogs}}`: Existing website service pages and published blog URLs/topics to avoid duplicating

## 5. Step-by-Step Instructions
1. **Select the Pillar Topic:** Evaluate Tier 1/Tier 2 keywords from `{{keyword_research}}` to choose 1 broad, high-utility Pillar Topic that supports multiple subtopics without cannibalizing existing service pages in `{{existing_pages_and_blogs}}`.
2. **Select 3–5 Supporting Blog Topics:** Choose complementary subtopics where each article has:
   - A distinct `Primary Keyword`
   - A clearly defined `Search Intent`
   - A specific customer problem or question
   - Natural bidirectional linking potential with the Pillar Blog
3. **Verify Zero Keyword Cannibalization:** Audit all 4–6 planned articles against one another and against `{{existing_pages_and_blogs}}` to ensure no two pages compete for the exact same primary keyword and intent.
4. **Build the Content Planning Table:** Define ID, Type, Title, Primary/Secondary Keywords, Search Intent, Audience, Objective, URL Slug, and Priority.
5. **Map Cluster Architecture & Internal Links:** Specify exact hub-and-spoke relationships, recommended anchor text, and conversion routes to money pages.
6. **Build a Publishing Calendar:** Sequence the articles logically (typically Pillar first, followed by high-impact spokes) with clear publishing objectives.

## 6. Output Format
Return structured Markdown containing:
1. `## Selected Pillar Blog Blueprint` (Title, Primary/Secondary Keywords, Search Intent, Target Audience, Objective, URL Slug)
2. `## Supporting Blog Topics` (Table or structured cards for each spoke + anti-cannibalization verification)
3. `## Content Planning Table` (CSV-compatible Markdown table with columns: `Blog ID`, `Blog Type`, `Blog Title`, `Primary Keyword`, `Secondary Keywords`, `Search Intent`, `Target Audience`, `Content Objective`, `Suggested URL Slug`, `Priority` — using semicolons `;` inside multi-value cells for clean CSV export)
4. `## Cluster Architecture & Internal Linking Map` (Relationship diagram/summary + section-level link recommendations + Existing Blog Cross-Linking Bridge connecting new cluster articles to relevant existing posts in `{{existing_pages_and_blogs}}`)
5. `## Business Goal Alignment` (Traffic, Authority, Education, Lead Generation, Conversions)
6. `## Content Publishing Calendar` (Order, Title, Type, Target Keyword, Objective)

## 7. SEO Requirements
- Every primary and secondary keyword must trace back to `{{keyword_research}}` (or be explicitly flagged if added as a structural gap).
- Clean, descriptive, lowercase URL slugs (`/blog/...`).
- Clear internal linking equity flow: Spokes → Pillar → Commercial Service/Contact Pages.

## 8. Content Quality Rules
- Every article must have a unique editorial angle and distinct buyer utility.
- Internal links must be contextually natural, never forced or repetitive.
- Flag any sensitive niche topics (medical, financial, legal) requiring subject-matter expert review during drafting.

## 9. Restrictions and Things to Avoid
- **Do NOT select** topics unrelated to `{{business_profile}}` services.
- **Do NOT assign** the same primary keyword and search intent to multiple articles.
- **Do NOT invent** traffic forecasts, ranking timelines, or unsupported business claims.
- **Do NOT generate** the full pillar or supporting blog text in this stage.

## 10. Final Validation Checklist
- [ ] Exactly 1 Pillar Blog and 3–5 Supporting Blogs defined.
- [ ] Every article targets a distinct primary keyword with zero cannibalization.
- [ ] All required Content Planning Table columns are populated.
- [ ] Internal linking recommendations specify section, anchor text, and rationale.
- [ ] Publishing order and business goal alignment are explicitly documented.
- [ ] Missing inputs or unverified assumptions are clearly flagged.
