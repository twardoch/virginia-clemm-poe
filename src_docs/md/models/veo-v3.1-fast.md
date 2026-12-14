---
this_file: src_docs/md/models/veo-v3.1-fast.md
---

# [veo-v3.1-fast](https://poe.com/veo-v3.1-fast){ .md-button .md-button--primary }

**Tier 7:** 33,340 points · per 10 seconds video

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type                 | Cost                    |
| -------------------- | ----------------------- |
| Video Output         | 3334 points ($0.10) / s |
| Audio + Video Output | 5000 points ($0.15) / s |

All parsed rates (both currencies):

| Service              | Currency | Amount | Per      |
| -------------------- | -------- | ------ | -------- |
| Video Output         | USD      | 0.10   | 1 second |
| Video Output         | POINTS   | 3334   | 1 second |
| Audio + Video Output | USD      | 0.15   | 1 second |
| Audio + Video Output | POINTS   | 5000   | 1 second |

**Last Checked:** 2026-11-04T16:47:59.958691

## Bot Information

**Creator:** @fal

**Description:** Google's Veo 3.1 Fast is a fast version of Veo 3.1.

Optional parameters:
Set the aspect ratio of the generated image (one of `16:9`, `9:16`).
Silent to generate a silent video at a lower cost.
Set negative prompt option `blur`, `low resolution`, `poor quality`. (only for T2V).
Set the duration `4s`, `6s`, `8s`, default `8s`. `4s` and `6s` are only supported for text-to-video generation

Note: Pass a single image for image to video tasks. Pass two images for a first-frame-to-last-frame video generation task.

**Extra:** Powered by a server managed by @fal. Learn more

## Architecture

**Input Modalities:** text, image

**Output Modalities:** video

**Modality:** text,image->video

## Technical Details

**Model ID:** `veo-v3.1-fast`

**Object Type:** model

**Created:** 1760650990090

**Owned By:** fal

**Root:** veo-v3.1-fast

**API Last Updated:** 2026-11-04T16:58:23.008885
