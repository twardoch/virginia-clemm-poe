---
this_file: src_docs/md/models/gpt-4o-search.md
---

# [gpt-4o-search](https://poe.com/gpt-4o-search){ .md-button .md-button--primary }

**Tier 4:** 187.5 points · 1,000 tokens (500 input + 500 output)

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### API Pricing (USD)

| Type       | Cost                |
| ---------- | ------------------- |
| Prompt     | $0.0000022727/token |
| Completion | $0.0000090909/token |

### Website Pricing

| Type             | Cost                                   |
| ---------------- | -------------------------------------- |
| Input Text       | 75 points/1k tokens                    |
| Output (Text)    | $9.09/1M tokens · 300 points/1k tokens |
| Output (Message) | $0.032/message · 1050 points/message   |
| Output           | $0.023/search · 750 points/search      |

All parsed rates (both currencies):

| Service          | Currency | Amount | Per            |
| ---------------- | -------- | ------ | -------------- |
| Input (text)     | USD      | 2.27   | 1000000 tokens |
| Input (text)     | POINTS   | 75     | 1000 tokens    |
| Output (text)    | USD      | 9.09   | 1000000 tokens |
| Output (text)    | POINTS   | 300    | 1000 tokens    |
| Output (message) | USD      | 0.032  | 1 message      |
| Output (message) | POINTS   | 1050   | 1 message      |
| Output           | USD      | 0.023  | 1 search       |
| Output           | POINTS   | 750    | 1 search       |

**Last Checked:** 2026-11-04T16:46:12.934595

## Bot Information

**Creator:** @openai

**Description:** OpenAI's fine-tuned model for searching the web for real-time information. For less expensive messages, consider https://poe.com/GPT-4o-mini-Search. Uses medium search context size, currently in preview, supports 128k tokens of context. Does not support image search.

**Extra:** Powered by OpenAI: gpt-4o-search-preview. Learn more

## Architecture

**Input Modalities:** text

**Output Modalities:** text

**Modality:** text->text

## Technical Details

**Model ID:** `gpt-4o-search`

**Object Type:** model

**Created:** 1741720622451

**Owned By:** OpenAI

**Root:** gpt-4o-search

**API Last Updated:** 2026-11-04T16:58:23.008619
