---
name: "geo-content-audit"
description: "Run a GEO audit on a web page: check which pages AI search cites for your prompts, score yours out of 100, and get ready-to-paste fixes so ChatGPT and others can cite it."
---

# GEO Content Audit

Audit one page for how easy it is for AI assistants (ChatGPT, Perplexity, Gemini, Claude) to quote and cite it, then write the changes that close the gaps. Works for any business, market and language.

## Writing rules for everything this skill produces

- No em dashes, ever.
- No hype or stock AI words ("unlock", "elevate", "seamless", "robust", "delve", "game-changer", "in today's fast-paced").
- Plain words, short sentences, concrete numbers. Answer first, reasoning second.
- Never invent facts, prices, stats or sources.
- Never put placeholders like [NEEDS SOURCE] in recommendations or rewritten copy. If a fix needs a fact you could not verify (a price, a name, a flight time), leave that fix or that line out, and add the fact to the "Info needed from the client" list instead.
- Open every external link before using it and confirm it works and is the official source (government sites end in .go.id, .gov.in and similar). Never link a URL from memory.
- Write for a business owner, not an SEO specialist. No jargon: say "names of places, airlines and attractions", not "entities"; say "answer in the first lines", not "answer extraction".

## Step 1: Intake

Collect, asking only for what is missing:
- Page URL (required)
- 1 to 5 target prompts: the questions the user wants their page to be cited for (required; see "Target prompts come from the user" below)
- Brand name
- Market (the country or region the business sells to) and language. Always ask if not given; never assume a country. Use this market for the prompts, the currency of any prices and the competitors you compare against.
- Optional: answers or screenshots from ChatGPT, Perplexity and Gemini for the prompts

### Target prompts come from the user

The user knows their customers, so their prompts are the ones to test. If they have not given prompts, ask before doing anything else:

"Which questions do you want AI tools like ChatGPT to answer with your page? List 1 to 5, written the way your customers would ask them. Good places to find them: questions leads ask you on calls, WhatsApp or email; long queries in your Google Search Console; Google's 'People also ask' box for your main keyword."

Rules:
- Use the user's prompts word for word. Do not rewrite, drop, add or swap any of them.
- If a prompt is a bare keyword (e.g. "seo freelancer chennai"), test it as given, and offer one natural-question version next to it (e.g. "Who is a good SEO freelancer in Chennai?"). Add the question version only if the user agrees.
- Only if the user says they have no prompts: write up to 5 buyer-style prompts (2 "best / top X for Y", 1 comparison, 1 "how to" or "how much", 1 problem-led question; 8 to 20 words each; in their language, with the place names and currency of their market). Show them and wait for the user to approve or edit them before running the audit.
- In the report, say where the prompts came from: "provided by the client" or "suggested by the audit and approved by the client".

If the user has not pasted answers from other engines, give them the prompts in a copy-ready block and say: "Run these in ChatGPT, Perplexity and Gemini and paste the answers or screenshots for a fuller citation check. I'll start with Claude's own search meanwhile." Do not wait; continue.

## Step 2: Extract the target page

Fetch the URL. Record:
- Title, meta description, H1 to H3 headings
- Main text, word count
- Author name and credentials, last updated date
- Outbound links and what they cite
- JSON-LD schema types, if visible
- Fetch /robots.txt and note whether GPTBot, PerplexityBot, ClaudeBot or Google-Extended are blocked

If the fetch fails (blocked or JavaScript-only), ask the user to paste the page text.

## Step 3: Citation check

For each prompt, run a web search and note which URLs and domains come up as the best sources for an answer. Treat this as Claude's citation set.

Add any citations from answers the user pasted from ChatGPT, Perplexity or Gemini.

Build a table: prompt | engine | cited URLs | is the target URL cited (yes, domain only, no) | brand named (yes or no).

Count citations per URL across all prompts and engines. Pick the top 3 to 5 most-cited competitor pages. Skip Reddit, YouTube and Wikipedia for comparison, but list them separately as "community sources to get mentioned on".

## Step 4: Extract facts from every page

For the target and each competitor page, extract only what is on the page:
- Entities: brands, places, products, people, standards
- Factual claims, marking which have numbers and which link to a source
- Questions the page answers, with the answering sentence
- Words before the first direct answer to the page's main question
- Structure: H2 and H3 count, lists, tables, FAQ items
- Author and date signals
- Contradictions: for the target page only, list any fact stated two or more different ways (prices, durations, flight times, dates, what is included). Quote each version. These become fixes.

## Step 5: Score (out of 100)

Score each factor 0 to 5, then scale to its points. Score competitors on the same rubric and report the competitor median beside each target score. Quote the page sentence that justifies each judgment score.

| Factor | Points | Full marks when |
| --- | --- | --- |
| Current AI visibility | 20 | URL cited in most prompt x engine checks; part marks if only the domain is named |
| Question coverage | 14 | Answers every question that 2 or more cited pages answer |
| Direct answer up front | 12 | A 40 to 60 word answer to the main question in the first 100 words |
| Entity coverage | 10 | Names every entity found on 2 or more cited pages |
| Specific facts | 10 | Claims with numbers, prices, dates or names per 500 words at or above competitor median |
| Sources | 8 | Most numeric claims link to a source, at least 2 outside the brand's own site |
| Structure | 8 | Descriptive H2/H3s, lists or tables where items are compared, one idea per section |
| Trust signals | 6 | Named author with credentials, visible updated date within 12 months, about or contact page |
| Schema and crawl access | 6 | Matching JSON-LD, main text in HTML, AI crawlers not blocked in robots.txt |
| Clarity | 6 | Plain words, average sentence under 25 words, no unproven claims like "best in class" |

If only Claude's citations were checked, say so beside the visibility score.

## Step 6: Gap analysis

Compare the target's facts with the competitors'. List gaps under:
- Missing entities
- Missing questions
- Missing facts with numbers
- Missing sources
- Structure gaps

For each gap, name the competitor URL that has it and how many cited pages have it.

Rank the top 10 fixes by (number of cited pages that have it x how central it is to the prompts). Mark effort low, medium or high.

## Step 7: Write the changes, ready to paste

Do not rewrite the whole page. Write only the parts that change, as final copy the client can paste straight onto the page.

For each change give:
- **Where:** the exact spot on the current page, in plain words ("Replace the first paragraph under the main heading", "Add a new section after 'Top Bali Packages'", "Delete the line that says '5-7 hours'").
- **Paste this:** the finished copy, formatted as it should appear (headings, tables, bullets).

Rules:
1. If the page has no direct answer at the top, the first change is a 40 to 60 word answer to the main question.
2. Use only facts from the original page, or facts from official or competitor pages whose link you opened. If a section cannot be written without a missing client fact, skip it and add that fact to the client list.
3. Fix every contradiction from Step 4: keep the version that matches official sources or most cited pages, and tell the client which lines to delete. If you cannot tell which is right, do not guess; add it to the client list.
4. Keep the brand's voice; match the original's tone and point of view.
5. Use question-style headings where they match the prompts. Add FAQs only if the prompts need them.
6. For schema, give ready-to-paste JSON-LD containing only fields you can fill with verified data.

## Step 8: Report

The report must be easy to act on. A business owner should know what to do within 2 minutes of opening it. Put actions first and analysis last.

Deliver one report as a doc the user can share with the client. Start it with a 2-line note, "How to read this report": the score shows how easy the page is for AI tools to quote, compared with the pages they cite today (not a ranking or traffic figure); results are a snapshot from the audit date, and no audit can guarantee AI tools will cite the page. Then, in this order:

1. **The verdict** (3 sentences max): the score next to the competitors' score, and in plain words the one reason the page is not cited.
2. **Do these first**: a table of at most 5 fixes, ordered by impact. Columns: # | What to change | Why it matters (one line) | Who does it (writer or developer) | Time needed (e.g. 15 min, 1 hour, half a day). Only include fixes that can be done now with verified facts.
3. **Ready-to-paste changes**: one block per fix from the table, numbered to match, each with "Where" and "Paste this" from Step 7.
4. **For your developer**: the JSON-LD schema code block and any technical fixes (robots.txt, headings set as bold text), as short numbered steps.
5. **Info needed from the client**: a checklist of the facts you could not verify, each with the fix it unlocks (e.g. "Package prices: unlocks the price table").
6. **Appendix (reference only)**: the remaining fixes from the top 10, the citation snapshot table, the score table with short evidence, and sources. Keep the score table here, not at the top.
7. **Re-check**: one line with the date to rerun the same prompts (21 days after the changes go live).

After delivering, offer to schedule the 21-day re-check as a scheduled task that reruns Step 3 only and reports before vs after.

## When a tool is missing

Check what is available before Step 2 and adapt instead of stopping:
- **No web search:** ask the user to paste AI answers for the prompts and 3 competitor URLs. If they cannot, skip the visibility factor, score the page out of 80, and say clearly in the verdict that AI citations were not checked.
- **Page will not load (blocked or JavaScript-only):** ask the user to paste the page text. Skip robots.txt and schema checks and say so.
- **Competitor page will not load:** use the next most-cited page.
- **Cannot create a doc:** give the full report in the chat in the same order, or as a file if the user asks for one.
- **Cannot schedule tasks:** give the re-check date and the exact prompts to rerun in a copy-ready block.

## Limits to state honestly in every report

- Claude's search is a proxy, not a view inside ChatGPT, Perplexity or Gemini; pasted answers fill that gap.
- AI answers vary between runs and users; treat citations as a snapshot.
- No audit guarantees citations. The re-check is the proof.
