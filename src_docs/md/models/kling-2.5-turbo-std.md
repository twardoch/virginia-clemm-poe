---
this_file: src_docs/md/models/kling-2.5-turbo-std.md
---

# [kling-2.5-turbo-std](https://poe.com/kling-2.5-turbo-std){ .md-button .md-button--primary }

**Tier 7:** 14,000 points · per 10 seconds video

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type         | Cost                          |
| ------------ | ----------------------------- |
| Video Output | 1400 points ($0.042) / second |

All parsed rates (both currencies):

| Service      | Currency | Amount | Per      |
| ------------ | -------- | ------ | -------- |
| Video Output | USD      | 0.042  | 1 second |
| Video Output | POINTS   | 1400   | 1 second |

**Last Checked:** 2026-11-04T16:50:51.109170

## Bot Information

**Creator:** @fal

**Description:** Generate high-quality videos from images using Kling 2.5 Turbo Standard.

Optional parameters:

- Negative prompt. Type things to avoid in generated images
- CFG Scale. To send a classifier-free guidance scale between 0.0 and 1.0. This is set to 0.5 as default
- Set Duration. Select from (5 seconds or 10 seconds) to specify video length in seconds. Set to 5 seconds as default

Note: Only Image to Video is supported, aspect ratio is inferred automatically from the image and cannot be set.

Supported image file format: jpeg, png, webp

**Extra:** Powered by a server managed by @fal. Learn more

## Architecture

**Input Modalities:** text, image

**Output Modalities:** text, video

**Modality:** text+image->text+video

## Technical Details

**Model ID:** `kling-2.5-turbo-std`

**Object Type:** model

**Created:** 1761145308745

**Owned By:** fal

**Root:** kling-2.5-turbo-std

**API Last Updated:** 2026-11-04T16:58:23.008814
