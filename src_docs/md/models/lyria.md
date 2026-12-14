---
this_file: src_docs/md/models/lyria.md
---

# [lyria](https://poe.com/lyria){ .md-button .md-button--primary }

**Tier 8:** 1,400 points · rate: Input (text)

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type       | Cost                           |
| ---------- | ------------------------------ |
| Input Text | 1400 points per generated song |

All parsed rates (both currencies):

| Service      | Currency | Amount | Per              |
| ------------ | -------- | ------ | ---------------- |
| Input (text) | POINTS   | 1400   | 1 generated song |

**Last Checked:** 2026-11-04T16:47:54.704425

## Bot Information

**Creator:** @google

**Description:** Google DeepMind's Lyria 2 delivers high-quality audio generation, capable of creating diverse soundscapes and musical pieces from text prompts.

Optional parameters:
Negative prompt. Allows users to specify elements to exclude in the audio.
Seed for deterministic generation. e.g. "An energetic electronic dance track `no vocals`, slow tempo 1seed 123\`".

Notes:
Lyria blocks prompts that name specific artists or songs (artist-intent and recitation checks)
This bot does not support attachments.
This bot accepts input prompts of up to 480 tokens.

**Extra:** Powered by a server managed by @google. Learn more

## Architecture

**Input Modalities:** text

**Output Modalities:** audio

**Modality:** text->audio

## Technical Details

**Model ID:** `lyria`

**Object Type:** model

**Created:** 1749063911995

**Owned By:** Google

**Root:** lyria

**API Last Updated:** 2026-11-04T16:58:23.008875
