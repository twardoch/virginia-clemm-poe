---
this_file: src_docs/md/models/seedance-1.0-lite.md
---

# [seedance-1.0-lite](https://poe.com/seedance-1.0-lite){ .md-button .md-button--primary }

**Tier 7:** ≈ 12,960 points · per 10 seconds video (assumed 720p, 24 fps)

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type         | Cost                                        |
| ------------ | ------------------------------------------- |
| Video Output | 60000 points ($1.82) / million video tokens |

All parsed rates (both currencies):

| Service      | Currency | Amount | Per            |
| ------------ | -------- | ------ | -------------- |
| Video Output | USD      | 1.82   | 1000000 tokens |
| Video Output | POINTS   | 60000  | 1000000 tokens |

**Last Checked:** 2026-11-04T16:50:34.472822

## Bot Information

**Creator:** @Bytedance

**Description:** Seedance is a video generation model with text-to-video and image-to-video capabilities. It achieves breakthroughs in semantic understanding and prompt following.

Optional paremeters:
Aspect ratio (available values:`21:9`, `16:9`, `4:3`, `1:1`, `3:4` and `9:16`).
Resolution (one of `480p`, `720p` and `1080p` to set the video resolution.
Duration (3 to 12) sets the video duration.

Notes: Number of video tokens calculated for pricing is approximately: \`height * width * fps * duration / 1024).

**Extra:** Powered by a server managed by @Bytedance. Learn more

## Architecture

**Input Modalities:** text

**Output Modalities:** video

**Modality:** text->video

## Technical Details

**Model ID:** `seedance-1.0-lite`

**Object Type:** model

**Created:** 1750007728801

**Owned By:** Bytedance

**Root:** seedance-1.0-lite

**API Last Updated:** 2026-11-04T16:58:23.008774
