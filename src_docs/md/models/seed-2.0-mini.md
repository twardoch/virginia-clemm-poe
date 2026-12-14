---
this_file: src_docs/md/models/seed-2.0-mini.md
---

# [seed-2.0-mini](https://poe.com/seed-2.0-mini){ .md-button .md-button--primary }

**Tier 2:** 11 points · 1,000 tokens (500 input + 500 output)

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### API Pricing (USD)

| Type       | Cost            |
| ---------- | --------------- |
| Prompt     | $1.263E-7/token |
| Completion | $5.051E-7/token |

### Website Pricing

| Type          | Cost                                  |
| ------------- | ------------------------------------- |
| Input Text    | 5 points/1k tokens                    |
| Output (Text) | $0.51/1M tokens · 17 points/1k tokens |

All parsed rates (both currencies):

| Service       | Currency | Amount | Per            |
| ------------- | -------- | ------ | -------------- |
| Input (text)  | USD      | 0.13   | 1000000 tokens |
| Input (text)  | POINTS   | 5      | 1000 tokens    |
| Output (text) | USD      | 0.51   | 1000000 tokens |
| Output (text) | POINTS   | 17     | 1000 tokens    |

**Last Checked:** 2026-11-04T16:43:14.366442

## Bot Information

**Creator:** @empiriolabsai

**Description:** Seed-2.0-Mini from Bytedance targets latency-sensitive, high-concurrency, and cost-sensitive scenarios, emphasizing fast response and flexible inference deployment. It supports 256k context, four reasoning effort modes, and multimodal understanding (including image and video), and is optimized for lightweight tasks where cost and speed take priority.
This model is served from Malaysia.

Note: Pricing is 2x when input tokens >128k

Parameter controls available:

1. Reasoning

- Default: Thinking enabled
- Reasoning effort \[low, medium, high\]: How deeply the model thinks. Low=fast, Medium=balanced, High=thorough (default: medium). Only applies if thinking is enabled.

2. Search & Vision

- Web Search: Enable real-time web search for up-to-date information (default: false).
- Image Detail \[low, high, xhigh\]: Quality for image understanding. Higher = more accurate but uses more tokens (default: high).
- Video FPS \[0.2-5\]: Frame sampling rate for video input. Higher = more frames analyzed, more accurate, more tokens (default: 1).

**Extra:** Powered by a server managed by @empiriolabsai. Learn more

## Architecture

**Input Modalities:** text, image, video

**Output Modalities:** text

**Modality:** text,image,video->text

## Technical Details

**Model ID:** `seed-2.0-mini`

**Object Type:** model

**Created:** 1771632981140

**Owned By:** EmpirioLabs AI

**Root:** seed-2.0-mini

**API Last Updated:** 2026-11-04T16:58:23.007299
