---
this_file: src_docs/md/models/qwen3.5-omni-plus.md
---

# [qwen3.5-omni-plus](https://poe.com/qwen3.5-omni-plus){ .md-button .md-button--primary }

**Tier 6:** ≈ 2,722.24 points · per 10 seconds video (assumed 5,792 tokens/s, 720p)

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type                 | Cost                                     |
| -------------------- | ---------------------------------------- |
| Audio                | $11.00/1M tokens · 367 points/1K tokens  |
| Text / Image / Video | $1.40/1M tokens · 47 points/1K tokens    |
| Text + Audio         | $44.00/1M tokens · 1467 points/1K tokens |
| Text Only            | $8.30/1M tokens · 277 points/1K tokens   |
| Web Search           | $0.015/request · 500 points/request      |

All parsed rates (both currencies):

| Service              | Currency | Amount | Per            |
| -------------------- | -------- | ------ | -------------- |
| Audio                | USD      | 11.00  | 1000000 tokens |
| Audio                | POINTS   | 367    | 1000 tokens    |
| Text / Image / Video | USD      | 1.40   | 1000000 tokens |
| Text / Image / Video | POINTS   | 47     | 1000 tokens    |
| Text + Audio         | USD      | 44.00  | 1000000 tokens |
| Text + Audio         | POINTS   | 1467   | 1000 tokens    |
| Text Only            | USD      | 8.30   | 1000000 tokens |
| Text Only            | POINTS   | 277    | 1000 tokens    |
| Web Search           | USD      | 0.015  | 1 message      |
| Web Search           | POINTS   | 500    | 1 message      |

**Last Checked:** 2026-11-04T16:43:03.151751

## Bot Information

**Creator:** @empiriolabsai

**Description:** Qwen3.5-Omni Plus is the flagship variant of Qwen's latest omni-modal model, supporting text, image, audio, and video understanding and interaction. It handles up to 3 hours of audio and 1 hour of video input, with audio input in 90+ languages and speech output in 30+ languages across 55 voice timbres.
This model is served by Alibaba Cloud Int. from Singapore.

Notes:

- Context Window: 256K
- Recommended: instruct the model to avoid markdown formatting in Text + Audio mode

Input limits:

- Images: up to 2,048 files, ≤20 MB each, min 10×10 px, aspect ratio ≤200:1
- Audio: up to 2,048 files, ≤2 GB each, up to 3 hrs
- Video: up to 512 files, ≤2 GB each, up to 1 hr
- Formats — Image: JPG, JPEG, JPE, PNG, WebP, BMP, TIF, TIFF, HEIC, GIF | Audio: AMR, WAV, 3GP, 3GPP, AAC, MP3 | Video: MP4, AVI, MKV, MOV, FLV, WMV
- Audio Input: 92 languages, 21 dialects

Output:

- Modalities: text only, or text + audio (audio-only not available)
- 55 voice timbres (default: Tina)
- Audio output: 29 languages, 7 dialects

This bot supports optional parameters for additional customization.

**Extra:** Powered by a server managed by @empiriolabsai. Learn more

## Architecture

**Input Modalities:** text, video, audio

**Output Modalities:** image, text, video

**Modality:** text+video+audio->image+text+video

## Technical Details

**Model ID:** `qwen3.5-omni-plus`

**Object Type:** model

**Created:** 1774889310984

**Owned By:** EmpirioLabs AI

**Root:** qwen3.5-omni-plus

**API Last Updated:** 2026-11-04T16:58:23.007267
