---
this_file: src_docs/md/models/perplexity-adv-deep-research.md
---

# [perplexity-adv-deep-research](https://poe.com/perplexity-adv-deep-research){ .md-button .md-button--primary }

**Tier 6:** 1,300.5 points · 1,000 tokens (500 input + 500 output)

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type            | Cost                           |
| --------------- | ------------------------------ |
| Input Tokens    | 434 ($0.013) per 1,000 tokens  |
| Output Tokens   | 2167 ($0.066) per 1,000 tokens |
| Web Search Call | 434 ($0.013) per call          |
| Url Fetch Call  | 44 ($0.0013) per call          |

All parsed rates (both currencies):

| Service         | Currency | Amount | Per         |
| --------------- | -------- | ------ | ----------- |
| Input Tokens    | USD      | 0.013  | 1000 tokens |
| Input Tokens    | POINTS   | 434    | 1000 tokens |
| Output Tokens   | USD      | 0.066  | 1000 tokens |
| Output Tokens   | POINTS   | 2167   | 1000 tokens |
| Web Search Call | USD      | 0.013  | 1 call      |
| Web Search Call | POINTS   | 434    | 1 call      |
| URL Fetch Call  | USD      | 0.0013 | 1 call      |
| URL Fetch Call  | POINTS   | 44     | 1 call      |

**Last Checked:** 2026-11-04T16:41:52.646347

## Bot Information

**Creator:** @empiriolabsai

**Description:** Perplexity Advanced Deep Research is designed for institutional-grade inquiry, leveraging the powerful reasoning of Claude Opus 4.6 to deliver sophisticated analysis and maximum depth. With enhanced tool access and extensive source coverage, it is the ideal choice for complex tasks requiring rigorous, comprehensive research.

Supported file types: PNG, JPEG, WEBP, GIF, PDF, DOCX, TXT

Parameter controls available:

1. General

- Reasoning effort \[low/medium/high\]: Level of reasoning depth (default: high)
- Max output tokens \[10000-16000\]: Maximum response length in tokens (default: 10000)
- Max tokens per page \[4096-16384\]: Max tokens extracted per search result page (default: 4096)

2. Search Filters

- Search domain filter \[domains\]: Comma-separated domains to include/exclude. Prefix with '-' to exclude. Max 20. (e.g., "nature.com, arxiv.org, -pinterest.com")
- Search language filter \[codes\]: Comma-separated ISO 639-1 language codes. Max 10. (e.g., "en, fr, de")

3. Date & Recency

- Search after date \[MM/DD/YYYY\]: Only include sources published after this date
- Search before date \[MM/DD/YYYY\]: Only include sources published before this date
- Search recency filter \[none/day/week/month/year\]: Relative time filter (cannot be combined with specific dates)

4. Location

- Country \[code\]: Two-letter ISO 3166-1 country code (e.g., "US", "FR", "JP")
- Region \[name\]: State or province (e.g., "California")
- City \[name\]: City name (e.g., "San Francisco")
- Latitude \[decimal\]: Latitude (must be provided with longitude and country)
- Longitude \[decimal\]: Longitude (must be provided with latitude and country)

**Extra:** Powered by a server managed by @empiriolabsai. Learn more

## Architecture

**Input Modalities:** text

**Output Modalities:** text

**Modality:** text->text

## Technical Details

**Model ID:** `perplexity-adv-deep-research`

**Object Type:** model

**Created:** 1770838387525

**Owned By:** EmpirioLabs AI

**Root:** perplexity-adv-deep-research

**API Last Updated:** 2026-11-04T16:58:23.008255
