# 7 Free Caption Styles for Claude

Free animated captions for Instagram Reels, TikTok and YouTube Shorts, made inside Claude Code. Drop your video into Claude, type `/captions` and a style. You get your video back with animated captions, timed to your voice.

Made by [@vibha.in.progress](https://instagram.com/vibha.in.progress) 💛

> **Want more?** These 7 are free starters from **[Hop](https://hopstudio.app/?source=captions-repo)**, the AI reels editor I'm building: drop in your raw talking-head clip and it cuts it, captions it and adds effects on the right words. Browse **[219 video effects, each with a free prompt for Claude](https://hopstudio.app/effects/?source=captions-repo)**, or join the Hop waitlist.

![The 7 caption styles](assets/preview.jpg)

## Install (one line)

Open the Terminal app (or the terminal inside Claude Code) and paste:

```bash
git clone https://github.com/Vibha-Ramprakash/claude-caption-styles ~/.claude/skills/captions
```

On Windows (PowerShell), use `$HOME\.claude\skills\captions` instead of `~/.claude/skills/captions`.

Then restart Claude Code.

> Not sure how? Open Claude Code and paste: **"Install the skill from github.com/Vibha-Ramprakash/claude-caption-styles into ~/.claude/skills/captions"**. Claude will do it for you.

## Use it

1. Open Claude Code.
2. Drag your video into the chat.
3. Type the style you want:

```
/captions pop-sticker
/captions smoke-exit with coral highlights
/captions retro-typer, a bit higher on screen
```

Claude finds every word you say, picks one key word per line to highlight, shows you a few check frames, then saves `yourvideo_pop-sticker.mp4` next to your original. Your video and audio stay exactly as they were.

The first time, Claude sets itself up (a couple of minutes). It needs ffmpeg, Node, Python and Google Chrome, and it installs what's missing.

## The 7 styles

| Type this | What happens |
|---|---|
| `editorial-highlight` | Magazine serif, the key word lands on a red paper strip |
| `pop-sticker` | Bold colour blocks with stickers popping around them |
| `paper-plane` | A paper plane flies across and pulls your words in |
| `smoke-exit` | Chunky words that dissolve into smoke at the end of each line |
| `explosive-breakup` | Big caps that blast apart, the key word in sparks |
| `rolodex-flip` | Each new word flips down like a rolodex card |
| `retro-typer` | Typewriter letters typed in time with your voice |

## See them on your own video first

Open `index.html` in Chrome. All 7 play side by side. Click **Choose video** and **Choose words file** to try each style on you before you render. (No words file yet? Type `/captions words my-video.mp4` in Claude.)

## Good to know

- This is the starter pack: captions sit on top of your video. Words behind your head, liquid glass and text on the walls of your room are coming to **[Hop](https://hopstudio.app/?source=captions-repo)**. Join the waitlist to get them first.
- iPhone HDR videos can look washed out. Export as SDR first, or set Settings > Camera > Formats > Most Compatible.
- Free for your own personal videos. Not for client, brand or other commercial work, and not for resale (see Licence below). A tag when you post is always appreciated 💛

## Edit videos with Claude: free tools from Hop

**[Hop, the AI reels editor](https://hopstudio.app/?source=caption-styles-repo)**: drop in your raw talking-head clip and Hop cuts it, captions it and adds effects on the right words, for Instagram Reels, TikTok and YouTube Shorts. Join the waitlist.

Free tools:
- **[219 video effects, each with a free prompt](https://hopstudio.app/effects/?source=caption-styles-repo)**: watch each one on a real reel, copy the prompt into Claude
- **[How to edit videos with Claude](https://hopstudio.app/resources/claude-video-editing/?source=caption-styles-repo)**: the free step-by-step guide
- **[51 free video effects for Claude](https://github.com/Vibha-Ramprakash/claude-video-effects)**: orbit, spotlight, glass widgets and more. Type `/effects orbit`
- **[7 motion style prompts for Claude Code](https://github.com/Vibha-Ramprakash/claude-motion-styles)**: copy-paste starters for motion graphics
- **[The Claude video editor setup](https://github.com/Vibha-Ramprakash/claude-video-editor-setup)**: the exact 7 steps and 4 prompts
- **[Free masterclass guide](https://github.com/Vibha-Ramprakash/masterclass)**: edit your videos with Claude, step by step
- **[Fable 5.2 video editing prompts](https://github.com/Vibha-Ramprakash/fable-video-editing-guide)**: the 4 prompts from the reel
- **[Remotion cinematic product video skill](https://github.com/Vibha-Ramprakash/remotion-cinematic-skill)**: kinetic product videos in code

New effects every week on Instagram: [@vibha.in.progress](https://instagram.com/vibha.in.progress)

## Licence: personal use only

- ✅ Use the caption styles in your own personal, non-commercial videos
- ✅ Change them for your own edits
- ❌ No commercial use: not for paid client or brand work
- ❌ Don't sell them, repackage them, republish them as your own, or put them inside a product, course, template pack, plugin or app

This covers every caption style in this repo, including the ones published earlier.

Licence: [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0), full text in [`LICENSE`](LICENSE) (the licence text is what counts). Want to use the styles in paid work or inside something you sell? Message me on Instagram first: [@vibha.in.progress](https://instagram.com/vibha.in.progress)
