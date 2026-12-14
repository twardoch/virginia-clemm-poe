---
this_file: src_docs/md/models/gemini-3-flash.md
---

# [gemini-3-flash](https://poe.com/gemini-3-flash){ .md-button .md-button--primary }

**Tier 3:** 47 points · 1,000 tokens (500 input + 500 output)

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### API Pricing (USD)

| Type       | Cost                |
| ---------- | ------------------- |
| Prompt     | $4.04E-7/token      |
| Completion | $0.0000024242/token |

### Website Pricing

| Type          | Cost                                  |
| ------------- | ------------------------------------- |
| Input Text    | 14 points/1k tokens                   |
| Input Image   | 14 points/1k tokens                   |
| Input (Video) | $0.000028/second · 1 point/second     |
| Input (Audio) | $0.000013/second · 1 point/second     |
| Output (Text) | $2.42/1M tokens · 80 points/1k tokens |
| Output        | $0.014/search · 467 points/search     |

All parsed rates (both currencies):

| Service       | Currency | Amount   | Per            |
| ------------- | -------- | -------- | -------------- |
| Input (text)  | USD      | 0.40     | 1000000 tokens |
| Input (text)  | POINTS   | 14       | 1000 tokens    |
| Input (image) | USD      | 0.40     | 1000000 tokens |
| Input (image) | POINTS   | 14       | 1000 tokens    |
| Input (video) | USD      | 0.000028 | 1 second       |
| Input (video) | POINTS   | 1        | 1 second       |
| Input (audio) | USD      | 0.000013 | 1 second       |
| Input (audio) | POINTS   | 1        | 1 second       |
| Output (text) | USD      | 2.42     | 1000000 tokens |
| Output (text) | POINTS   | 80       | 1000 tokens    |
| Output        | USD      | 0.014    | 1 search       |
| Output        | POINTS   | 467      | 1 search       |

**Last Checked:** 2026-11-04T16:41:32.322351

## Bot Information

**Creator:** @google

**Description:** Building on the reasoning capabilities of Gemini 3 Pro, Gemini 3 Flash is a powerful but affordable and performant model. It has exceptional world knowledge, multimodal understanding and reasoning capabilities at a fraction of the cost of equivalent models (as of December 2025).

This bot supports optional parameters for additional customization.

**Extra:** Powered by Google: gemini-3-flash-preview. Learn more

## Architecture

**Input Modalities:** text, image, video, audio

**Output Modalities:** text

**Modality:** text,image,video,audio->text

## Technical Details

**Model ID:** `gemini-3-flash`

**Object Type:** model

**Created:** 1759803302884

**Owned By:** Google

**Root:** gemini-3-flash

**API Last Updated:** 2026-11-04T16:58:23.008214
