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

## Install

One command, for Claude Code, Antigravity, Gemini CLI and other
agents that read the open Agent Skills format:

```bash
npx skills add rklghhfg-bot/zelva-studio-short-maker
```

### Claude

Claude Code (personal, all projects):

```bash
git clone https://github.com/rklghhfg-bot/zelva-studio-short-maker.git ~/.claude/skills/zelva-studio-short-maker
```

Or inside one project: clone into `.claude/skills/zelva-studio-short-maker` instead.
Then type `/skills` in Claude Code to check it loaded.

Claude app (claude.ai / desktop): download this repo as a ZIP
(**Code → Download ZIP** on GitHub), then in Claude go to
**Customize → Skills → + → Create skill → Upload a skill** and
upload the ZIP (code execution must be on in
**Settings → Capabilities**).

### Google Antigravity

Workspace (this project only):

```bash
git clone https://github.com/rklghhfg-bot/zelva-studio-short-maker.git .agents/skills/zelva-studio-short-maker
```

Global (all projects):

```bash
git clone https://github.com/rklghhfg-bot/zelva-studio-short-maker.git ~/.gemini/config/skills/zelva-studio-short-maker
```

Then invoke it with `/zelva-studio-short-maker` or just describe the task and
Antigravity picks it up.

### Gemini

Gemini CLI:

```bash
gemini skills install https://github.com/rklghhfg-bot/zelva-studio-short-maker.git
```

Then run `/skills reload` and `/skills list` inside Gemini CLI to
confirm it loaded. Add `--scope workspace` to install for the
current project only.

Gemini app / AI Studio chat: download this repo as a ZIP
(**Code → Download ZIP** on GitHub), upload the ZIP in the chat and
say "skill attached", then describe your task.

## License

MIT — see [LICENSE](LICENSE).
