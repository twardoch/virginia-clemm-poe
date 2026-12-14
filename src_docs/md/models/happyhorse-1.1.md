---
this_file: src_docs/md/models/happyhorse-1.1.md
---

# [happyhorse-1.1](https://poe.com/happyhorse-1.1){ .md-button .md-button--primary }

**Tier 7:** From 46,670 points · per 10 seconds video

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type  | Cost                      |
| ----- | ------------------------- |
| 720P  | $0.14/sec · 4,667 pts/sec |
| 1080P | $0.18/sec · 6,000 pts/sec |

All parsed rates (both currencies):

| Service | Currency | Amount | Per      |
| ------- | -------- | ------ | -------- |
| 720P    | USD      | 0.14   | 1 second |
| 720P    | POINTS   | 4667   | 1 second |
| 1080P   | USD      | 0.18   | 1 second |
| 1080P   | POINTS   | 6000   | 1 second |

**Last Checked:** 2026-11-04T16:50:51.496713

## Bot Information

**Creator:** @empiriolabsai

**Description:** HappyHorse 1.1, from Alibaba, supports text-to-video, image-to-video, and reference-to-video from up to nine images, all with synchronized native audio. It has sharper visual quality, smoother motion, and stronger character consistency across clips, at 720p or 1080p for 3 to 15 seconds.

Modes (auto-detected)

- Text-to-Video: send a prompt only.
- Image-to-Video: attach one image to animate it. The output follows the image's aspect ratio.
- Reference-to-Video: attach 2 to 9 reference images and name them in your prompt as character1, character2, and so on for consistent subjects, scenes, and styles.

Input limits

- Prompt up to 2,500 characters.
- Images: JPEG, PNG, BMP, or WEBP. One image for image-to-video, up to nine for reference-to-video.
- No video or audio input.

This bot supports optional parameters for additional customization.

**Extra:** Powered by a server managed by @empiriolabsai. Learn more

## Architecture

**Input Modalities:** text

**Output Modalities:** text, video

**Modality:** text->text+video

## Technical Details

**Model ID:** `happyhorse-1.1`

**Object Type:** model

**Created:** 1782146034033

**Owned By:** EmpirioLabs AI

**Root:** happyhorse-1.1

**API Last Updated:** 2026-11-04T16:58:23.009212
