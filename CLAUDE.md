# Context for Claude

The user writes German – always answer in German.

## Who / what
- Content creator. Main project: animated faceless true-story series **"Wirklich echt passiert"**
  (TikTok + Instagram `@wirklich_echtpassiert`, YouTube same name). Stick-figure animation,
  each story in 2 parts (Part 1 ends with an A/B choice, Part 2 resolves it and asks a new one).
- Posting rhythm: Day 1 Story X Part 1 → Day 2 Part 2 → Day 3 new story Part 1.
  Part 1 ends "🎬 Part 2 kommt morgen 🔔", Part 2 ends "📅 Morgen: neue Geschichte 🔔".
- Instagram: max 5 hashtags (#wahregeschichte #echtpassiert + 3 topical). TikTok: 4–5 incl. #echtpassiert #fyp.
- Side projects: GTA 6 / streamer clips (skill `split-screen-clips`), clipping campaigns (Whop).

## Skills in this repo
- `.claude/skills/story-reels` – rules for the story series (adopted "how to blow up on YouTube" guide,
  comment triggers, episode checklist, stats baseline Dec 2026).
- `.claude/skills/split-screen-clips` – vertical clips (facecam/gameplay/tips layouts, Whisper captions,
  Kokoro voice). Run `scripts/setup.sh` first on a fresh machine (Linux paths; adapt on Windows).

## Open points (Dec 2026)
- Decide a new, more cinematic visual style. Free Higgsfield alternative = ComfyUI + WAN/FLUX/LTX-Video,
  needs an NVIDIA GPU (12 GB+ VRAM). Check the laptop's GPU first
  (PowerShell: `Get-CimInstance Win32_VideoController | Select Name, AdapterRAM`).
- Test video under the new rules: Onoda (best performer) as one 60–75 s episode, one-word comment trigger.
- Ask the user which tool/chat the stick-figure episodes were originally made with (not in this repo).
- MoneyPrinterTurbo (github.com/harry0703/MoneyPrinterTurbo): user wants a laptop install walkthrough
  (Windows one-click package or Docker) – possible second test channel.
- Never remove/censor other creators' watermarks or logos.
