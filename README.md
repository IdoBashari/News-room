# News Room

An automated content pipeline built with n8n that collects news from RSS feeds, processes them through AI-powered research, writing, and editing stages, and publishes to WordPress.

## Architecture

The system uses a **Supervisor-Worker pattern** with 8 workflows:

```
┌──────────────────┐
│ Content Collector │  (Weekly - collects from RSS feeds)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│    Supervisor    │  (Daily - orchestrates all workers)
└────────┬─────────┘
         │
    ┌────┴────┬──────────┬──────────┬──────────┐
    ▼         ▼          ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Researcher│ │ Writer │ │ Editor │ │Designer│ │Publisher│
└────────┘ └───┬────┘ └───┬────┘ └────────┘ └────────┘
               │          │
               └────┬─────┘
                    ▼
              Quality Loop
             (max 3 drafts)
                    │
                    ▼
            ┌─────────────┐
            │ Data Manager │  (Updates Google Sheets, sends notifications)
            └─────────────┘
```

---

## Workflows

### 1. Content Collector
**Nodes:** 31 | **Trigger:** Schedule (Weekly)

Collects and summarizes news from 4 RSS sources:
- `boston.com/tag/real-estate-news/feed`
- `news.google.com/rss/search?q=site:brooklinema.gov`
- `brookline.news/feed`
- `news.google.com/rss/search?q=site:bankerandtradesman.com`

**Process:**
1. Pulls articles from all RSS feeds
2. Merges and filters by date (last 7 days)
3. Removes internal duplicates
4. Checks against existing URLs in Google Sheets
5. Fetches full article HTML from each URL
6. Cleans HTML and extracts text
7. **AI Summarization:** Sends cleaned text to GPT-4o-mini with prompt:
   - "Summarize in ONE paragraph (3-5 sentences)"
   - Focus on Brookline/Coolidge Corner/Chestnut Hill facts
   - Real estate relevance
   - No marketing language
8. Calculates summarization cost (GPT-4o-mini: $0.15/1M input, $0.60/1M output)
9. Writes to Google Sheets: headline, summary, URL, cost

**Error Handling:** Checks HTTP success before processing, skips failed fetches.

---

### 2. Supervisor
**Nodes:** 43 | **Trigger:** Schedule (Daily)

Central orchestrator that manages the entire pipeline.

**Process:**
1. Reads all rows from Google Sheets
2. Filters for ready topics:
   - `contentCollector` = "done"
   - `researcher` = empty
3. Adds row numbers and sorts by date (FIFO)
4. Selects first topic
5. Updates status to "in-progress"
6. Executes workers in sequence:
   - Researcher → Data Manager (update)
   - Writer → Editor → (loop if score < 85, max 3 drafts)
   - Designer → Data Manager (update)
   - Publisher → Data Manager (final update + email)
7. Accumulates costs from all stages
8. Handles success/failure paths for each stage

**Quality Loop Logic:**
```
Draft 1 → Editor scores → If < 85 and drafts < 3 → Writer revises → Draft 2 → ...
```

**Error Handling:** Each worker call has success/failure branch with Data Manager update.

---

### 3. Researcher
**Nodes:** 7 | **Trigger:** Sub-workflow

**Model:** `perplexity/sonar-deep-research` via OpenRouter

**Research Prompt Structure:**
```
Conduct comprehensive research on: [Topic]
Original Source: [URL]

Research Objectives:
1. Analyze core facts from original source
2. Find related Brookline/Boston real estate developments
3. Identify broader trends
4. Provide market implications
5. Include specific data: numbers, dates, percentages

Output Sections:
- EXECUTIVE SUMMARY (3-4 sentences)
- MAIN FINDINGS (500-700 words)
- KEY DATA POINTS (7-10 facts)
- MARKET ANALYSIS (200-300 words)
- RELATED DEVELOPMENTS
```

**Output:** Full research report with parsed sections, source count, estimated cost.

**Cost Calculation:** Estimates tokens from response length × $0.000008/token (Deep Research pricing).

**Error Handling:** Returns `success: false` with error message if API fails.

---

### 4. Writer
**Nodes:** 8 | **Trigger:** Sub-workflow

**Model:** `claude-sonnet-4-5-20250929` (Anthropic)

**Output Format:**
```json
{
  "title": "50-70 characters with primary keyword",
  "excerpt": "150-160 characters exactly",
  "content": "HTML, 400-600 words, 2-4 H2 sections with H3 subsections",
  "category": "One of 9 categories",
  "keywords": ["5-7 keywords mixing custom + fixed SEO terms"]
}
```

**Categories:**
- Brookline Real Estate News
- Buyer & Seller Guides
- Development & Construction
- Landlord & Tenant Guides
- Legislation & Policy
- Lifestyle & Community
- Market Updates
- Relocation & Moving
- Schools & Education

**Fixed SEO Keywords:**
- Brookline real estate
- Brookline MA homes for sale
- Brookline condos
- Coolidge Corner real estate
- Brookline public schools
- Brookline property tax
- Brookline market update
- living in Brookline MA
- Brookline neighborhoods
- Brookline realtor

**Required Elements:**
- 8-12 `<strong>` tags for key terms
- 1-2% keyword density
- Source attribution: `Originally reported by <a href="...">Source</a>`
- CTA: `Looking to buy in Brookline? Contact us today.`

**Draft Modes:**
- **Draft 1:** Full writing instructions with research report
- **Draft 2-3:** Revision mode with parsed editor feedback, surgical fixes only

**Cost Calculation:** Estimates from output length × Claude Sonnet pricing ($3/1M input, $15/1M output).

**Error Handling:** Returns `success: false` with empty fields if JSON parsing fails.

---

### 5. Editor
**Nodes:** 10 | **Trigger:** Sub-workflow

**Model:** `claude-sonnet-4-5-20250929` (Anthropic)

**Quality Threshold:** 85/100 points

Performs **18 quality checks** across 4 categories:

**SEO (35 points):**
| Check | Points | Criteria |
|-------|--------|----------|
| Title contains keyword | 8 | Any keyword appears in title |
| Keywords in first 150 words | 8 | 2+ keywords in intro |
| Keywords in H2 headers | 8 | At least 1 H2 contains keyword |
| Keyword density | 6 | Between 1-2% |
| Excerpt length | 5 | 150-160 characters |

**Structure (25 points):**
| Check | Points | Criteria |
|-------|--------|----------|
| Word count | 7 | 400-600 words |
| H2 sections | 6 | 2-4 sections |
| H3 subsections | 5 | 2+ subsections |
| Proper HTML tags | 4 | Matching open/close tags |
| Paragraph length | 3 | Max 6 lines per paragraph |

**Quality (25 points) - AI Evaluated:**
| Check | Points | Criteria |
|-------|--------|----------|
| Professional tone | 6 | No hype, clear factual language |
| No AI clichés | 6 | None of 50+ banned phrases |
| Factual accuracy | 5 | Claims align with source |
| Local focus | 4 | "Brookline" mentioned 3+ times |
| Clear & readable | 4 | Good flow, natural language |

**Required (15 points):**
| Check | Points | Criteria |
|-------|--------|----------|
| Source attribution | 5 | "Originally reported by" present |
| CTA at end | 5 | "Looking to buy in Brookline?" present |
| Bold usage | 5 | 5-15 `<strong>` tags |

**AI Clichés Detected (50+):**
delve, dive deep, furthermore, moreover, cutting-edge, revolutionary, seamlessly, holistic, robust, in today's fast-paced world, needless to say, paramount, leverage, realm, testament, synergy, game-changer, paradigm shift, utilize, facilitate, comprehensive, innovative, transformative, unparalleled, unprecedented, optimal, unlock the potential, push the envelope, win-win situation, agile mindset...

**Output:**
- `approved: true/false`
- `score: 0-100`
- `breakdown: {seo, structure, quality, required}`
- `feedback: JSON with top 7 issues sorted by priority`

**Cost Calculation:** Estimates from prompt + response length.

**Error Handling:** Returns `score: 0, approved: false` with error message if parsing fails.

---

### 6. Designer
**Nodes:** 10 | **Trigger:** Sub-workflow

**Models:**
- Scene Description: `gemini-2.5-flash`
- Image Generation: `gemini-2.5-flash-image`

**Process:**
1. **Analyze Content:**
   - Extracts locations from text (Brookline, Coolidge Corner, Brookline Village, Washington Square, Chestnut Hill, Pill Hill, Emerald Necklace, Larz Anderson Park, Brookline Reservoir)
   - Extracts themes from keywords and H2 headers
   - Maps category to visual tone (professional_market, helpful_inviting, progressive_modern, etc.)

2. **Generate Scene Description:**
   - Sends analysis to Gemini to create a scene description

3. **Build Image Prompt:**
   ```
   A photorealistic wide-angle photograph of [scene description]
   
   The scene is set in Brookline, Massachusetts. Captured with a 24-35mm lens 
   at eye level, bright natural daylight, professional composition.
   
   Style: High-end architectural and real estate photography, sharp focus, 
   balanced exposure.
   No text, typography, or words in the image.
   ```

4. **Generate Image:** Gemini creates the image

5. **Convert:** Resize to 1200×800 JPEG, encode as base64

**Output:** Base64-encoded JPEG image with metadata.

**Cost Calculation:** Fixed 1290 tokens × $30/1M tokens = ~$0.0387 per image.

**Error Handling:** Returns `success: false` if image generation fails.

---

### 7. Publisher
**Nodes:** 11 | **Trigger:** Sub-workflow

**Target:** WordPress REST API (`/wp-json/wp/v2/`)

**Process:**
1. **Map Category:** Converts category name to WordPress category ID
2. **Fetch Tags:** Gets all existing WordPress tags via API
3. **Filter Tags:** Matches article keywords to existing tags (case-insensitive)
4. **Upload Image:** If base64 image exists:
   - Converts base64 to binary
   - POSTs to `/wp-json/wp/v2/media`
   - Extracts returned media ID
5. **Create Post:** POSTs to `/wp-json/wp/v2/posts` with:
   - title, content, excerpt
   - status: "publish"
   - categories: [category_id]
   - tags: [matching_tag_ids]
   - featured_media: media_id (if image uploaded)
6. **Return:** WordPress URL and post ID

**Error Handling:** Checks HTTP response for each API call, returns `success: false` if post creation fails.

---

### 8. Data Manager
**Nodes:** 20 | **Trigger:** Sub-workflow

**Integrations:** Google Sheets, Gmail

**Input:** Receives stage name, status (done/failed), and stage-specific data from Supervisor.

**Stage Updates:**

| Stage | On Success | On Failure |
|-------|------------|------------|
| Researcher | researcher="done", researcherCost=cost | researcher="failed" |
| Writer/Editor | writer="done", writerCost, editor="done", editorCost, articleRating=score | writer="failed", editor="done" |
| Designer | designer="done", designerCost=cost | designer="failed" |
| Publisher | date, publisher="done", publisherCost, WordPressURL, totalCost + **sends email** | publisher="failed" |

**Total Cost Calculation:**
```javascript
totalCost = contentCollectorCost + researcherCost + writerCost + 
            editorCost + designerCost + publisherCost
```

**Email Notification (on publish success):**
- Sends via Gmail
- Contains: article title, WordPress URL, total cost, all stage costs

**Error Handling:** Switch node routes to appropriate update based on stage and status.

---

## Cost Tracking

Every workflow tracks AI costs:

| Workflow | Model | Pricing |
|----------|-------|---------|
| Content Collector | GPT-4o-mini | $0.15/1M input, $0.60/1M output |
| Researcher | Perplexity Deep Research | ~$0.008/1K tokens |
| Writer | Claude Sonnet 4.5 | $3/1M input, $15/1M output |
| Editor | Claude Sonnet 4.5 | $3/1M input, $15/1M output |
| Designer | Gemini 2.5 Flash | ~$0.0387 per image (fixed) |

Costs are estimated from token counts (or text length ÷ 4 when not available from API).

All costs flow to Data Manager and are summed in `totalCost` column on publish.

---

## Error Handling

Every worker workflow implements consistent error handling:

1. **Input Validation:** Checks for required fields before processing
2. **API Response Check:** Validates AI/HTTP responses
3. **JSON Parsing:** Try-catch blocks for parsing AI output
4. **Error Response Node:** Returns standardized error object:
   ```json
   {
     "success": false,
     "error": "Descriptive error message",
     "cost": 0
   }
   ```
5. **Supervisor Routing:** IF nodes check `success` flag and route to:
   - Success path → next worker
   - Failure path → Data Manager (update status to "failed")

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Automation | n8n |
| Summarization | GPT-4o-mini (OpenAI) |
| Research | Perplexity Deep Research (OpenRouter) |
| Writing | Claude Sonnet 4.5 (Anthropic) |
| Editing | Claude Sonnet 4.5 (Anthropic) |
| Images | Google Gemini 2.5 Flash |
| CMS | WordPress REST API |
| Database | Google Sheets |
| Notifications | Gmail |

---

## Credentials Required

- Google Sheets OAuth2
- Gmail OAuth2
- Anthropic API
- OpenRouter API
- Google Gemini API
- OpenAI API
- WordPress Header Auth

---

## Activation

Only 2 workflows need to be active:

| Workflow | Active | Reason |
|----------|--------|--------|
| Content Collector | ✅ Yes | Has Schedule Trigger |
| Supervisor | ✅ Yes | Has Schedule Trigger |
| Researcher | ❌ No | Called via Execute Sub-workflow |
| Writer | ❌ No | Called via Execute Sub-workflow |
| Editor | ❌ No | Called via Execute Sub-workflow |
| Designer | ❌ No | Called via Execute Sub-workflow |
| Publisher | ❌ No | Called via Execute Sub-workflow |
| Data Manager | ❌ No | Called via Execute Sub-workflow |

---

## Author

Ido Bashari
