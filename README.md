# Motion Graphic Maker

[![Install with the skills CLI](https://img.shields.io/badge/skills.sh-npx%20skills%20add-black)](#install)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Turn a short brief into a finished video. This skill makes your AI coding tool work like a senior motion designer: it plans the concept, writes the script, creates the voiceover, animates the scenes and checks the final file.

It is Khmer first and multilingual.

## Example

| Animation | Opening | Ending |
| :---: | :---: | :---: |
| <img src="docs/kafe-demo.gif" width="240" alt="Animated title card: the camera starts inside a cup of coffee with a Khmer headline, pulls back to show the cup, and the cup becomes a clock at six"> | <img src="docs/kafe-demo-opening.png" width="240" alt="Large Khmer headline above the English line Fresh coffee, every morning, on a dark coffee surface with thin ripples"> | <img src="docs/kafe-demo-ending.png" width="240" alt="Kafe Demo, Open daily 6 AM, under a cup of coffee whose hands show six"> |

This 8-second silent title card uses the skill's [modern, minimal style](skills/motion-graphic-maker/references/style.md): one object, one camera move, three colors. The GIF is reduced. See the [smooth 60 fps version](https://skills.srosthai.me/motion-graphic-maker/). Kafe Demo is not a real shop.

> Make a modern, minimal 8-second silent vertical title card for a coffee shop called Kafe Demo. Khmer headline «កាហ្វេស្រស់ រាល់ព្រឹក» with the English line "Fresh coffee, every morning", and end with "Open daily 6 AM". Go straight ahead.

## Install

```bash
npx skills add srosthai/motion-graphic-makers -g
```

`-g` installs the skill for all your projects.

## What you need

| Tool | Used for | Required |
| :--- | :--- | :--- |
| Node.js 22 or newer, and FFmpeg with `libx264` | Building and checking the video | Yes |
| [HyperFrames skills](https://skills.sh/heygen-com/hyperframes) | Animation and rendering | Yes, unless you use Remotion |
| [KiriTTS](https://www.kiritts.com/docs) MCP server | Default voiceover | No. You can use another voice |
| [Remotion skills](https://skills.sh/remotion-dev/skills) | Alternative to HyperFrames | No |

If something is missing, the skill tells you why it helps and asks before installing it. KiriTTS uses credits from your own account.

## Choose your voice

KiriTTS is the default, but you decide. Say it in your prompt:

- **Default:** "with a friendly Khmer voice" uses KiriTTS.
- **Another service:** "use ElevenLabs for the voice", if it is set up in your tool.
- **Your own voice:** "use my recording `voice.mp3`".
- **No voice:** "make it silent" or "music only".

## Use

Describe the video:

> Make a 30-second vertical promo for my coffee shop, in Khmer, with a friendly voice.

> Create an 8-second silent title card for my product launch.

> Write a storyboard for a video that explains how our app works.

## How it works

1. **Brief:** asks only what would change the result.
2. **Storyboard:** shows the scenes, text and exact voiceover, then **waits for your approval**.
3. **Build:** makes the voice first, then times every cut to it.
4. **Check:** looks at every scene and transition against a [quality bar](skills/motion-graphic-maker/references/quality.md).
5. **Render:** shows you a draft, then renders and checks the final file.

## Safety

- It asks before it uses paid generation, publishes or installs anything. Your approval of a storyboard covers one voiceover.
- It never overwrites an earlier final video.
- It cannot hear audio, so it tells you which words to check by ear.

## Update or remove

```bash
npx skills update motion-graphic-maker -g
npx skills remove motion-graphic-maker -g
```

## License

[MIT](LICENSE). HyperFrames, Remotion and KiriTTS belong to their owners and have their own terms.
