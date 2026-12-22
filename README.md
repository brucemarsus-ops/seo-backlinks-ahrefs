# seo-backlinks (Ahrefs edition)

Backlink profile analysis skill — profile overview, anchor distribution,
referring-domain quality, toxic-link detection, top pages, competitor gap,
and new/lost links, with a 0-100 Backlink Health Score.

This is a revision of the `seo-backlinks` skill from
[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)
(MIT), with the premium backlink data source switched from DataForSEO to
**Ahrefs**:

- Ahrefs API v3 Site Explorer endpoints (`backlinks-stats`, `domain-rating`,
  `refdomains`, `anchors`, `all-backlinks`, `pages-by-backlinks`,
  `broken-backlinks`, `refdomains-history`) via `AHREFS_API_KEY`
- Ahrefs Site Explorer UI as fallback when no API key is available
- Toxic detection via Ahrefs' `is_spam` flag plus pattern review
  (Ahrefs has no numeric spam score)
- Competitor gap via refdomains set comparison / Link intersect
- Free fallbacks unchanged: Bing Webmaster, Common Crawl, verification crawler

See [SKILL.md](SKILL.md) for the full skill. Version 3.1.0.
