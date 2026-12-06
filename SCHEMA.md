# The Library: brand record schema (v1)

One JSON file per brand: `brands/<slug>.json`. Slug = lowercase, hyphens (e.g. `ya-kun-kaya-toast`).
Plain, confident English. Short sentences. Numbers over adjectives. No hype words.
State only facts you verified from a source you can link. If a fact can't be traced, leave it out or put it in `evidence.openQuestions`.
Cover the business, not private individuals: founders and family appear only in their public business role. No home addresses, no personal phone numbers, no gossip.

```json
{
  "slug": "ya-kun-kaya-toast",
  "name": "Ya Kun Kaya Toast",
  "added": "YYYY-MM-DD",
  "updated": "YYYY-MM-DD",
  "oneLine": "max 20 words: who they are and why they matter",

  "basics": {
    "legalName": "registered name if verifiable, else \"\"",
    "uen": "UEN if verifiable from a public source, else \"\"",
    "founded": "year (and place if not Singapore)",
    "founders": [{"name": "", "role": "founder"}],
    "ledBy": "who runs it now, public role only",
    "sector": "e.g. Food and beverage: coffee and toast",
    "neighbourhood": "where it began / its home base",
    "outlets": "scale today, e.g. '70+ outlets in Singapore, plus overseas franchises' with the year of the figure",
    "ownership": "family | heritage family | founder-led | listed | venture-backed | franchise | acquired",
    "website": "https://...",
    "socials": [{"label": "Instagram", "url": "https://..."}]
  },

  "history": {
    "origin": "80-120 words: why it started, where, with what",
    "timeline": [{"year": "1944", "event": "one sentence", "source": "https://..."}],
    "pivots": "40-80 words: crises survived, reinventions, generational handovers",
    "recognition": [{"what": "award / feature", "year": "", "source": "https://..."}]
  },

  "story": {
    "asTold": "60-100 words: the founding story as the brand tells it (its own site, ads, packaging)",
    "onRecord": "60-100 words: what newspapers, archives and records show",
    "gap": "30-60 words: where the two differ or what the told version leaves out. Usually the best content.",
    "signatures": [{"name": "signature product, ritual or object", "why": "one sentence"}],
    "place": "40-80 words: the physical places that carry the story (first shop, street, factory)",
    "language": [{"term": "a word/phrase from the brand's world (Hokkien, Malay, Singlish, trade term)", "meaning": ""}],
    "quotes": [{"quote": "verbatim", "who": "name, role", "source": "https://..."}]
  },

  "brand": {
    "purpose": {"text": "", "source": "https://... or \"\"", "status": "stated | inferred"},
    "values": [{"value": "", "inTheirWords": "verbatim if stated, else \"\"", "source": "", "evidence": "what shows it is lived", "status": "evidenced | claimed | inferred"}],
    "promise": {"text": "", "source": "", "proof": "what shows it is kept (or not)", "status": "evidenced | claimed | inferred"},
    "audience": "30-60 words",
    "positioning": "30-60 words: against whom, on what",
    "voice": {"description": "30-60 words", "samples": ["real lines they use, verbatim"]},
    "visual": {
      "description": "60-100 words: logo, colour, type, packaging, signage, interiors",
      "colours": [{"hex": "#rrggbb", "name": "sampled from real images"}],
      "type": "what lettering they use / its character",
      "logo": "what the mark is and how it has changed"
    }
  },

  "future": {
    "stated": [{"plan": "what they've said publicly", "year": "when said", "source": "https://..."}],
    "tensions": ["short lines: rents, succession, a dated look, competition..."],
    "ourRead": "60-90 words: Folklore's view of the opportunity. Clearly opinion."
  },

  "content": {
    "hooks": [{"hook": "a headline-able story angle", "angle": "why it works, 1 sentence"}],
    "pillars": ["3 content pillars"],
    "formats": ["specific formats: e.g. '60s vertical film at the 5am kaya cook'"],
    "calendar": [{"moment": "e.g. Chinese New Year / anniversary year / National Day", "idea": "one line"}],
    "care": ["things to handle carefully or avoid: religious elements, family disputes, staff privacy, trademark use"]
  },

  "evidence": {
    "sources": [{"label": "", "url": "https://...", "type": "primary | secondary"}],
    "confidence": "high | medium | low",
    "lastChecked": "YYYY-MM-DD",
    "openQuestions": ["what to ask the business directly"]
  },

  "images": [{
    "file": "img/<slug>-1.jpg (local working file)",
    "asset": "",
    "title": "what it shows",
    "maker": "photographer / brand / archive",
    "date": "",
    "holder": "where it lives (brand site, NLB, Wikimedia...)",
    "licence": "Public domain | CC BY-SA 4.0 | © <holder>",
    "rights": "open | reference",
    "source": "https://page the image came from",
    "look": "1 sentence: what to notice"
  }]
}
```

Counts: timeline 6-10, signatures 3-5, language 2-5, quotes 1-3, values 3-5, colours 4-5, hooks 4-5, pillars 3, formats 3-4, calendar 3-4, care 2-4, sources 5+, images 3-5.
Primary sources: the brand's own site and packaging, NLB Infopedia, NewspaperSG, Roots.sg, ACRA/BizFile, company annual reports, interviews with founders in reputable press. Secondary: news features, blogs, reviews.
