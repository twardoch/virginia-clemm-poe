---
this_file: src_docs/md/models/exa-search.md
---

# [exa-search](https://poe.com/exa-search){ .md-button .md-button--primary }

**Tier 8:** From 40 points · rate: Each Result Above 10

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type                                         | Cost                      |
| -------------------------------------------- | ------------------------- |
| Search, Auto (Up To 10 Results)              | 280 ($0.0085) per search  |
| Search, Lite (Up To 10 Results)              | 160 ($0.0048) per search  |
| Search, Deep Lite Or Deep (Up To 10 Results) | 480 ($0.015) per search   |
| Find Similar (Up To 10 Results)              | 160 ($0.0048) per search  |
| Each Result Above 10                         | 40 ($0.0012) per result   |
| Result Summary                               | 40 ($0.0012) per result   |
| Contents: Text, Highlights Or Summary (Each) | 40 ($0.0012) per page     |
| Code Search                                  | 160 ($0.0048) per request |

All parsed rates (both currencies):

| Service                                      | Currency | Amount | Per       |
| -------------------------------------------- | -------- | ------ | --------- |
| Search, Auto (up to 10 results)              | USD      | 0.0085 | 1 search  |
| Search, Auto (up to 10 results)              | POINTS   | 280    | 1 search  |
| Search, Lite (up to 10 results)              | USD      | 0.0048 | 1 search  |
| Search, Lite (up to 10 results)              | POINTS   | 160    | 1 search  |
| Search, Deep Lite or Deep (up to 10 results) | USD      | 0.015  | 1 search  |
| Search, Deep Lite or Deep (up to 10 results) | POINTS   | 480    | 1 search  |
| Find Similar (up to 10 results)              | USD      | 0.0048 | 1 search  |
| Find Similar (up to 10 results)              | POINTS   | 160    | 1 search  |
| Each Result Above 10                         | USD      | 0.0012 | 1 result  |
| Each Result Above 10                         | POINTS   | 40     | 1 result  |
| Result Summary                               | USD      | 0.0012 | 1 result  |
| Result Summary                               | POINTS   | 40     | 1 result  |
| Contents: Text, Highlights or Summary (each) | USD      | 0.0012 | 1 page    |
| Contents: Text, Highlights or Summary (each) | POINTS   | 40     | 1 page    |
| Code Search                                  | USD      | 0.0048 | 1 message |
| Code Search                                  | POINTS   | 160    | 1 message |

**Last Checked:** 2026-11-04T16:43:05.026873

## Bot Information

**Creator:** @empiriolabsai

**Description:** Exa-Search runs Exa's web search, similar-page search, page contents and code search, and returns the results directly. For a written answer, use https://poe.com/Exa-Answer or https://poe.com/Exa-Research. File upload is not supported.

Operations

- Web Search: Auto, Lite, Deep Lite or Deep, with category, domain and published-date filters
- Find Similar Pages: pages like a URL you send
- Get Page Contents: text, highlights or a summary for the URLs you send, one per line
- Code Search: code examples and documentation for a query

Lite is the fastest and lowest priced search; it takes no summary, page age or subpages.

This bot supports optional parameters for additional customization.

**Extra:** Powered by a server managed by @empiriolabsai. Learn more

## Architecture

**Input Modalities:** text

**Output Modalities:** text

**Modality:** text->text

## Technical Details

**Model ID:** `exa-search`

**Object Type:** model

**Created:** 1764132329592

**Owned By:** EmpirioLabs AI

**Root:** exa-search

**API Last Updated:** 2026-11-04T16:58:23.008457
