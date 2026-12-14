---
this_file: src_docs/md/models/mistral-small-4.md
---

# [mistral-small-4](https://poe.com/mistral-small-4){ .md-button .md-button--primary }

**Tier 7:** 9,333 points · per image

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type                | Cost                                  |
| ------------------- | ------------------------------------- |
| Input Text          | 5 points/1K tokens                    |
| Output (Text)       | $0.60/1M tokens · 20 points/1K tokens |
| Standard Web Search | $0.084/call · 2800 points/call        |
| Premium Web Search  | $0.140/call · 4667 points/call        |
| Code Interpreter    | $0.084/call · 2800 points/call        |
| Image Generation    | $0.280/image · 9333 points/image      |

All parsed rates (both currencies):

| Service             | Currency | Amount | Per            |
| ------------------- | -------- | ------ | -------------- |
| Input               | USD      | 0.15   | 1000000 tokens |
| Input               | POINTS   | 5      | 1000 tokens    |
| Output              | USD      | 0.60   | 1000000 tokens |
| Output              | POINTS   | 20     | 1000 tokens    |
| Standard Web Search | USD      | 0.084  | 1 call         |
| Standard Web Search | POINTS   | 2800   | 1 call         |
| Premium Web Search  | USD      | 0.140  | 1 call         |
| Premium Web Search  | POINTS   | 4667   | 1 call         |
| Code Interpreter    | USD      | 0.084  | 1 call         |
| Code Interpreter    | POINTS   | 2800   | 1 call         |
| Image Generation    | USD      | 0.280  | 1 image        |
| Image Generation    | POINTS   | 9333   | 1 image        |

**Last Checked:** 2026-11-04T16:46:11.539607

## Bot Information

**Creator:** @empiriolabsai

**Description:** Mistral Small 4 is a powerful hybrid model capable of acting as both a general instruction model and a reasoning model. It unifies the capabilities of three different model families—Instruct, Reasoning (previously called Magistral), and Devstral—into a single, unified model.

With its multimodal capabilities, efficient architecture, and flexible mode switching, it is a powerful general-purpose model for any task. In a latency-optimized setup, Mistral Small 4 achieves a 40% reduction in end-to-end completion time, and in a throughput-optimized setup, it handles 3x more requests per second compared to Mistral Small 3.

Notes:

- Context Window: 256k
- Supported input modalities: Text, Image, Documents

This bot supports optional parameters for additional customization.

**Extra:** Powered by a server managed by @empiriolabsai. Learn more

## Architecture

**Input Modalities:** text

**Output Modalities:** image, text

**Modality:** text->image+text

## Technical Details

**Model ID:** `mistral-small-4`

**Object Type:** model

**Created:** 1773801727930

**Owned By:** EmpirioLabs AI

**Root:** mistral-small-4

**API Last Updated:** 2026-11-04T16:58:23.007238
