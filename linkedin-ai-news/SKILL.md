---
name: linkedin-ai-news
description: Find recent AI news, rank the most impactful stories, draft high-engagement LinkedIn posts, and publish the strongest post using Composio Tavily search and Composio LinkedIn tools. Use when asked to create LinkedIn content from fresh AI news, especially SpaceX/xAI, Nvidia, Chinese AI models, benchmarks, or open-source model releases.
---

# LinkedIn AI News

Use this skill to turn breaking AI news from the last 24-48 hours into professional LinkedIn content and publish the best post through Composio.

## Required tools

Use Composio only:

- Search: `TAVILY_MCP_TAVILY_SEARCH`
- Verification extraction: `TAVILY_MCP_TAVILY_EXTRACT` or `COMPOSIO_SEARCH_FETCH_URL_CONTENT`
- LinkedIn author lookup: `LINKEDIN_GET_MY_INFO`
- LinkedIn publishing: `LINKEDIN_CREATE_LINKED_IN_POST`

Do not use browser automation, manual LinkedIn UI steps, non-Composio posting paths, or unsourced claims.

## Research workflow

Step 1: Check the current date before searching using `TAVILY_MCP_TAVILY_SEARCH` only. Search for the current date, use the date returned by Tavily for freshness filtering, and state that date in the research notes.

Search for news from the last 24-48 hours relative to the checked current date. Prefer explicit date filters:

- Set `start_date` to current date minus 2 days and `end_date` to current date when supported.
- Otherwise set `time_range: "day"` and manually filter freshness from article timestamps.
- Use `search_depth: "advanced"` and `max_results: 5` for each focused query.

Run focused Tavily searches for these topic clusters:

1. `SpaceX xAI Grok AI integration IPO latest news`
2. `Nvidia AI chips Nemotron stock Cerebras latest news`
3. `Chinese AI models DeepSeek Qwen Kimi GLM latest news`
4. `AI benchmark open source model release latest news`

Normalize results by title, URL, snippet, source, publication date, and score. Remove duplicates by canonical URL and normalized title.

Shortlist credible stories. Prefer primary sources, company blogs, reputable technology outlets, financial outlets, research labs, and benchmark maintainers. Avoid low-signal aggregators when a better source exists.

## Fact-check rules

Verify before drafting whenever a claim includes:

- Model names or versions, such as `GLM-5.2`, `Kimi`, `Qwen`, `DeepSeek`, `Grok`, or `Nemotron`
- Stock prices, market caps, funding amounts, revenue, or valuation numbers
- Benchmark names, benchmark scores, launch dates, release dates, or IPO claims
- Claims about integrations, partnerships, open-source status, or availability

Use `TAVILY_MCP_TAVILY_EXTRACT` on shortlisted URLs when snippets are insufficient. Use `COMPOSIO_SEARCH_FETCH_URL_CONTENT` as a fallback for readable page text.

Do not publish if:

- No strong story is verifiably from the last 48 hours.
- The top story cannot be verified from search or extracted page content.
- A required number, version, date, or source conflicts across results.
- The final post is over 3000 characters.
- LinkedIn author lookup fails.

If blocked, report the reason and provide unpublished drafts only when safe.

## Story ranking

Rank shortlisted stories using this order:

1. Recency: published or materially updated within the last 24-48 hours.
2. Credibility: source quality and availability of corroborating details.
3. Novelty: new model, benchmark, hardware, launch, financial move, partnership, or strategic shift.
4. Business impact: implications for builders, founders, investors, developers, or enterprise AI teams.
5. LinkedIn engagement potential: clear tension, surprising number, strategic implication, or industry disagreement.

Select the top 3 stories and draft one post for each. Choose the highest-ranked draft for publishing.

## Post format

Write every draft in this structure:

```text
[Hook: 1-2 punchy lines]

[Context/agitation: 2-3 sparse lines]

[Value: 3-5 short lines or numbered points]

[Takeaway: 1 decisive line]

[CTA: 1-2 lines with a specific question]

[Specific hashtags]
```

Use frequent line breaks and one idea per paragraph.

The hook must state a conflict, surprise, misconception, or massive number. Good patterns:

- `Everyone is watching [obvious trend]. The real signal is [specific shift].`
- `[Company/model] just made [market/technical shift] impossible to ignore.`
- `This is not a [category] story. It is a [deeper implication] story.`

The value section must explain why the story matters, not just summarize it. Use practical implications for builders, operators, investors, or technical leaders.

End with a specific CTA. Avoid vague engagement bait. Prefer questions like:

- `Which matters more here: distribution, compute, or model quality?`
- `Would you treat this as a product shift or an infrastructure shift?`
- `What would this change in your AI roadmap?`

## Tone and formatting

Use a professional, urgent voice. Be direct and analytical.

Do not use:

- `Hey guys`
- Generic hype
- Unsupported certainty
- Clickbait that overstates the source
- Generic hashtags such as `#AI` or `#Future`
- Markdown bold syntax, because LinkedIn may render the asterisks literally

Use plain-text emphasis through sentence structure, labels, numbers, and whitespace.

Use specific hashtags only, such as:

- `#Nvidia`
- `#xAI`
- `#Grok`
- `#DeepSeek`
- `#Qwen`
- `#LLM`
- `#OpenSourceAI`
- `#AIInfrastructure`

## Publishing workflow

After drafting 3 ranked posts:

1. Select the single best draft.
2. Confirm it is under 3000 characters.
3. Call `LINKEDIN_GET_MY_INFO` to derive the person author URN.
4. Publish with `LINKEDIN_CREATE_LINKED_IN_POST`.

Use these LinkedIn settings unless the user specifies otherwise:

- `author`: `urn:li:person:<id from LINKEDIN_GET_MY_INFO>`
- `commentary`: final selected post text
- `visibility`: `PUBLIC`
- `lifecycleState`: `PUBLISHED`

Retry once only if LinkedIn returns a rate-limit response and retry guidance is available. Do not repeatedly post or publish multiple drafts.

## Completion report

After publishing, report:

- The published story headline.
- The LinkedIn post identifier or URL if the tool returns one.
- The other 2 draft headlines.
- The source URLs used for verification.

If publishing is blocked, report:

- The blocking reason.
- The top verified draft if available.
- The source URLs checked.
