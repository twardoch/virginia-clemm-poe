---
this_file: src_docs/md/models/elevenlabs-v3.md
---

# [elevenlabs-v3](https://poe.com/elevenlabs-v3){ .md-button .md-button--primary }

**Tier 7:** 10,000 points · per 4,000 characters

[Comparison method and assumptions](../pricing-method.md).

## Pricing

### Website Pricing

| Type       | Cost                   |
| ---------- | ---------------------- |
| Input Text | 2.5 points / character |

All parsed rates (both currencies):

| Service      | Currency | Amount | Per             |
| ------------ | -------- | ------ | --------------- |
| Input (text) | USD      | 0.22   | 1000 characters |
| Input (text) | USD      | 0.075  | 1000 characters |
| Input (text) | POINTS   | 2.5    | 1 characters    |

**Last Checked:** 2026-11-04T16:42:19.250716

## Bot Information

**Creator:** @elevenlabsco

**Description:** ElevenLabs v3 is a cutting-edge text-to-speech model that brings scripts to life with remarkable realism and performance-level control. Unlike traditional TTS systems, it allows creators to shape the emotional tone, pacing, and soundscape of their audio through the use of inline audio tags. These tags are enclosed in square brackets and act as stage directions—guiding how a line is spoken or what sound effects are inserted—without being spoken aloud. This enables rich, expressive narration and dialogue for applications like audiobooks, games, podcasts, and interactive media. Whether you’re aiming for a tense whisper, a sarcastic remark, or a dramatic soundscape full of explosions and ambient effects, v3 gives you granular control directly in the text prompt. This bot will also run text-to-speech on PDF attachments / URL links.

Examples of voice delivery tags include:

- [whispers] I have to tell you a secret.
- [angry] That was *never* the plan.
- [sarcastic] Oh, sure. That’ll totally work.
- and [laughs] You're hilarious.

Examples of sound effect tags are:

- [gunshot] Get down!
- [applause] Thank you, everyone.
- and [explosion] What was that?!

These can also be combined.

Multiple speakers can be supported via the parameter control. Dialogue for multiple speakers must follow the format, e.g. for 3 speakers:

Speaker 1: [dialogue]
Speaker 2: [dialogue]
Speaker 3: [dialogue]
Speaker 1: [dialogue]
Speaker 2: [dialogue]

The following voices are supported:
Alexandra - Conversational & Real
Amy - Young & Natural
Arabella - Mature Female Narrator
Austin - Good Ol' Texas Boy
Blondie - Warm & Conversational
Bradford - British Male Storyteller
Callum - Gravelly Yet Unsettling
Charlotte - Raspy & Sensual
Chris - Down-to-Earth
Coco Li - Shanghainese Female
Gaming - Unreal Tonemanagement 2003
Harry - Animated Warrior
Hayato - Soothing Zen Male
Hope - Upbeat & Clear
James - Husky & Engaging
James Gao - Calm Chinese Voice
Jane - Professional Audiobook Reader
Jessica - Playful American Female
Juniper - Grounded Female Professional
Karo Yang - Youthful Asian Male
Kuon - Acute Fantastic Female
Laura - Quirky Female Voice
Liam - Warm, Energetic Youth
Monika Sogam - Indian-English Accent
Nichalia Schwartz - Engaging Female American
Priyanka Sogam - Late-Night Radio
Reginald - Brooding, Intense Villain
ShanShan - Young, Energetic Female
Xiao Bai - Shrill & Annoying

Prompt input cannot exceed 5,000 characters.

**Extra:** Powered by a server managed by @elevenlabsco. Learn more

## Architecture

**Input Modalities:** text

**Output Modalities:** text

**Modality:** text->text

## Technical Details

**Model ID:** `elevenlabs-v3`

**Object Type:** model

**Created:** 1749151405074

**Owned By:** ElevenLabs

**Root:** elevenlabs-v3

**API Last Updated:** 2026-11-04T16:58:23.008333
