---
name: get-found
description: Help a Bernard website get found on Google and by AI assistants. Use when the person asks about SEO, ranking, search traffic, page titles, or why people can't find their Bernard site.
---

# Help a Bernard site get found

Check first, then fix the few things that matter most.

1. **Read the facts.**
   - `getFindability`: whether search engines and AI assistants can reach and read the site.
   - `getSeoFacts`: titles, descriptions, headings and image descriptions for each page.
   - `auditStructuredData`: labels that help Google understand a page.
   - `getSiteAnalytics`: what people search for and which pages they visit, if data is connected.
2. **Pick the top three to five.** Order them by likely effect. For each, say what is wrong, why it matters and what you would change. Use plain words and explain any technical term.
3. **Agree, then fix in the draft.**
   - Titles and descriptions: `setMeta`. Write each one for its own page.
   - Questions and answers: `scaffoldFaq`, using answers the person has confirmed.
   - Structured data: `setStructuredData`, using only facts shown on the page. Do this after other edits to that page.
   - Sitemap and AI map: `generateSitemap`.
4. **Check** with `verifyDraft`, then share the preview.
5. **After the person publishes**, offer `pingSearchEngines`. It tells Bing and some others. It does not tell Google.

## Be honest

- Never promise a ranking or a date. Search engines decide, and changes can take weeks to show.
- If there is no search data, say so. Do not estimate it.
- Never add made-up reviews, ratings, awards or addresses.
