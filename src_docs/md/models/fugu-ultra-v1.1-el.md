---
this_file: src_docs/md/models/fugu-ultra-v1.1-el.md
---

# [fugu-ultra-v1.1-el](https://poe.com/fugu-ultra-v1.1-el){ .md-button .md-button--primary }

**Tier 5:** 583.5 points · 1,000 tokens (500 input + 500 output)

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### API Pricing (USD)

| Type       | Cost                |
| ---------- | ------------------- |
| Prompt     | $0.0000050505/token |
| Completion | $0.000030303/token  |

### Website Pricing

| Type          | Cost                                     |
| ------------- | ---------------------------------------- |
| Input Text    | 167 points/1k tokens                     |
| Output (Text) | $30.30/1M tokens · 1000 points/1k tokens |

All parsed rates (both currencies):

| Service       | Currency | Amount | Per            |
| ------------- | -------- | ------ | -------------- |
| Input (text)  | USD      | 5.05   | 1000000 tokens |
| Input (text)  | POINTS   | 167    | 1000 tokens    |
| Output (text) | USD      | 30.30  | 1000000 tokens |
| Output (text) | POINTS   | 1000   | 1000 tokens    |

**Last Checked:** 2026-11-04T16:56:23.525673

## Bot Information

**Creator:** @empiriolabsai

**Description:** Fugu Ultra v1.1 is Sakana AI's multi-agent conductor with a 1M token context window, built for hard reasoning, coding, and research. It accepts text and image input and coordinates expert agents to produce one answer.

Notes:

- Responses can take from a few seconds to a few minutes to complete.
- The full answer arrives at once rather than token by token (ie. streaming is not available), because the model finishes its internal work before it replies.

This bot supports optional parameters for additional customization.

**Extra:** Powered by a server managed by @empiriolabsai. Learn more

## Architecture

**Input Modalities:** text, image

**Output Modalities:** text

**Modality:** text,image->text

## Technical Details

**Model ID:** `fugu-ultra-v1.1-el`

**Object Type:** model

**Created:** 1784875218982

**Owned By:** EmpirioLabs AI

**Root:** fugu-ultra-v1.1-el

**API Last Updated:** 2026-11-04T16:58:23.009269
