# HappyWan AI Video Skill

English | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

> 👉 See also [AI Video Generator Skill](https://github.com/beatra-ai/ai-video-generator-skill)

Make videos with HappyWan, Alibaba's AI video model: start from text, a photo, first and last frames, or references and get 2 to 45 seconds with sound, up to 1080p, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Make HappyWan AI videos from text, a photo, first and last frames, or references: 2 to 45 seconds with sound, up to 1080p, for stories, ads, and social posts. |
| **Models** | HappyWan, HappyWan Prime |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. New Beatra accounts include 600 starter credits (no card required, non-expiring). One-time purchases with no auto-renewal: Starter $9.90 (17,000 credits, 30 days) or non-expiring top-up packs from $5 (7,500 credits). Paid steps run only when you ask for that render or approve its price card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="Four frames from one 45-second HappyWan clip about a fictional noodle shop in the mountains: stretching the dough, adding chili oil, serving a full room, and tea at sunset. AI-generated with Beatra."></p>

*Four frames from one 45-second HappyWan clip about a fictional noodle shop in the mountains: stretching the dough, adding chili oil, serving a full room, and tea at sunset. AI-generated with Beatra.*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`happywan-ai-video`](skills/happywan-ai-video) | [SKILL.md](skills/happywan-ai-video/SKILL.md) | 0.1.2 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/happywan-ai-video). Report issues there.

## Install

Connect Beatra's remote MCP server directly (browser sign-in with standard MCP OAuth, or [device authorization](https://docs.beatra.ai/en/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill) on SSH/containers):

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/happywan-ai-video-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/happywan-ai-video-skill
claude plugin install happywan-ai-video@happywan-ai-video-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/happywan-ai-video-skill
codex plugin add happywan-ai-video@happywan-ai-video-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/happywan-ai-video-skill
copilot plugin install happywan-ai-video@happywan-ai-video-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/happywan-ai-video-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/happywan-ai-video-skill happywan-ai-video
```

Or clone this repository and copy `skills/happywan-ai-video` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the happywan-ai-video skill from https://github.com/beatra-ai/happywan-ai-video-skill (folder skills/happywan-ai-video), then follow its SKILL.md to connect my Beatra account.
```

## Examples

<p align="center"><img src="assets/preview-1.webp" width="800" alt="A 45-second text-to-video story made in one render: a day at a fictional noodle shop, from opening the door before dawn to tea at sunset. AI-generated with Beatra."></p>

[▶ Watch the full video (MP4)](assets/full-1.mp4)

*Full 45-second 480p text-to-video clip of the noodle shop, made from the Chinese prompt below, with model-generated sound. AI-generated with Beatra.*

Ask your agent:

```text
Make one 45-second documentary-style video about a noodle shop owner in a mountain town: opening the door before dawn, working the dough, pouring chili oil over a bowl, a room full of guests, and tea outside at sunset. Keep the owner and the shop the same throughout, with natural sound.
```

Prompt:

```text
纪录片质感，暖色自然光。一位五十多岁的面馆老板和他的山间小店，人物、服装和店面前后一致。
0-8秒：天没亮的小镇石板街，薄雾，老板推开木门，点亮门口的灯，全景缓慢推进。木门吱呀声，远处鸡鸣。
8-17秒：后厨近景，老板揉面、拉面，面粉在光柱里飞起。案板拍打声。
17-26秒：大锅热气腾起，面条下锅，捞起入碗，浇上红油，特写。沸水声，热油滋啦声。
26-36秒：客人坐满小店，大家低头吃面，一位年轻客人抬头笑，老板在柜台后也笑了，中景横移。人声和碗筷声。
36-45秒：傍晚，老板坐在门口竹椅上喝茶，夕阳照着石板街，镜头缓缓升起看到整条街。轻柔吉他，画面渐暗。
```

<p align="center"><img src="assets/preview-2.webp" width="800" alt="A 5-second text-to-video close-up: steam rises from a white coffee cup by a window as the camera slowly pushes in. AI-generated with Beatra."></p>

[▶ Watch the full video (MP4)](assets/full-2.mp4)

*Full 5-second 480p text-to-video clip of the coffee cup in morning light, made from the Chinese prompt below, with model-generated ambient sound. AI-generated with Beatra.*

Ask your agent:

```text
Make a 5-second close-up of a white ceramic coffee cup by a window in the early morning: steam rising, a slow push-in, and a ray of sun passing over the rim, with distant birdsong.
```

Prompt:

```text
清晨窗边，一只白色陶瓷咖啡杯的特写，热气缓缓升起，镜头慢慢推近，一道阳光掠过杯沿。环境声：远处鸟鸣，一声清脆的杯碟轻响。
```

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Text — A text prompt, script, or change to make | — | — |
| **Input** | Image — A photo to animate, first and last frames, or reference images (optional) | JPG, PNG, WEBP | up to 50 images per request; up to 30 MB each |
| **Input** | Video — A video to edit or extend, or reference videos (optional) | MP4, MOV | up to 10 videos per request; up to 45 s; up to 50 MB each |
| **Input** | Audio — Reference audio (optional) | MP3, WAV | up to 10 audio clips per request; up to 45 s; up to 15 MB each |
| **Output** | Video — One video with sound | MP4, MOV | 1 video per request; 2–45 s; 480p, 720p, 1080p; aspect ratios 16:9, 9:16, 1:1, 4:3, 3:4, 21:9 |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Uploads** — up to 100 MB per file; the per-model input limits below also apply
- **Text to video** — 2 models (HappyWan, HappyWan Prime); 480p to 1080p; 2–45 s; aspect ratios 16:9, 1:1, 21:9, 3:4, 4:3, 9:16; MOV, MP4
- **Image to video** — 2 models (HappyWan, HappyWan Prime); 480p to 1080p; 2–45 s; MOV, MP4
- **First and last frames to video** — 2 models (HappyWan, HappyWan Prime); 480p to 1080p; 2–45 s; MOV, MP4
- **Reference to video** — 2 models (HappyWan, HappyWan Prime); 480p to 1080p; 2–45 s; aspect ratios 16:9, 1:1, 21:9, 3:4, 4:3, 9:16; MOV, MP4
- **Video editing** — 2 models (HappyWan, HappyWan Prime); 480p to 1080p; 2–45 s; MOV, MP4
- **Video extension** — 2 models (HappyWan, HappyWan Prime); 480p to 1080p; 2–45 s; MOV, MP4

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Text to video 2; Image to video 2; First and last frames to video 2; Reference to video 2; Video editing 2; Video extension 2 (HappyWan, HappyWan Prime) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## What you get

- **Up to 45 seconds in one clip** — Fit a setup, a twist, and an ending into one continuous video.
- **Sound comes with the picture** — Dialogue, ambience, effects, and music are made together with the scene.
- **Direct it with your own material** — Show it a character, a product, a style, a camera move, or a rhythm: up to 50 images, 10 videos, and 10 audio clips.

## Use cases

- **Short drama and story scenes** — Write out the beats and get one clip with a setup, a twist, and an ending.
- **Product and brand films** — Start from a product photo and show it in use, in the light and setting your brand needs.
- **Social clips** — Make vertical clips for TikTok, Reels, and Shorts with the sound already in place.
- **Footage you already have** — Change the weather, clothes, or style of a clip, or add a new opening or ending.

## FAQ

### How long can a HappyWan video be?

A HappyWan video can be any length from 2 to 45 seconds. Five seconds suits one action or one shot, and 45 seconds has room for a short story with several shots.

### What can I start a HappyWan video from?

There are six ways to start: a text prompt, one photo, a first and last frame, a set of references, a video to edit, or a video to extend.

### Do HappyWan videos have sound?

Yes, sound is made together with the picture. Describe the dialogue, ambience, effects, or music you want, or ask for a silent clip.

### Which shapes and resolutions can I choose?

HappyWan makes 480p, 720p, and 1080p video in 16:9, 9:16, 1:1, 4:3, 3:4, and 21:9. A video that opens on your photo, or edits or extends your clip, keeps the shape of the original.

### How many references can one video use?

One video can use up to 70 reference files, with at most 50 images, 10 videos, and 10 audio clips.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update happywan-ai-video` or `gh skill update happywan-ai-video`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill).

## Links

- Skill page — https://beatra.ai/skills/happywan-ai-video?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=happywan-ai-video-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)
