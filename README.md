# zelva-studio-short-maker

An open-source agent skill for making **hand-drawn 2D animated
true-story YouTube Shorts** in the Zelva Studio style — from idea to
finished vertical video, inside a single chat.

## What it does

The skill runs a 4-stage production workflow:

1. **10 viral topics** — high-curiosity true-story ideas (weird
   history, insane survival, bizarre crimes, unbelievable gambles).
   You reply with a topic number, duration, and language
   (Hindi, Hinglish, or English).
2. **Voiceover-ready script** — exact word count for your duration,
   a mid-action hook in the first 2 seconds, fast escalation beats,
   and a loopable twist ending. Delivered as one clean copy-paste
   block, ready for Cartesia AI or Google AI Studio TTS.
3. **Audio-synced video render** — upload your voiceover MP3/WAV and
   the skill renders a **1080×1920 (9:16), 30 fps MP4**: cinematic
   hand-drawn retro 2D scenes with ink outlines, warm earth-tone
   palette, consistent characters, Ken Burns camera motion, film
   grain, a bold opening title, and Shorts-safe subtitles synced to
   your audio.
4. **YouTube SEO pack** — 3 high-CTR titles, a 2-line description
   with hashtags, comma-separated tags, and a pinned-comment
   question, delivered with the finished video.

## How to use

This repo is an [agent skill](SKILL.md): clone it into your agent's
skills folder, or upload `SKILL.md` to your AI chat and say "Start".

Rendering uses Python (`Pillow` + `numpy`) and `ffmpeg` in the
agent's sandbox.

## Note

Unofficial and style-inspired only — not affiliated with or endorsed
by Zelva Studio. Make original stories; do not copy another
creator's scripts or videos.

## License

MIT — see [LICENSE](LICENSE).
