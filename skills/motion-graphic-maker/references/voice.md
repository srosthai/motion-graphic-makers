# Voice

## Choose the source

| The user | Do this |
| :--- | :--- |
| Has no preference | Use KiriTTS, the default. Name it in the storyboard, so that the user can change it |
| Names another voice service | Use that one. Follow its own docs or skill for voices, limits and cost |
| Supplies a recording | Use it as it is. Do not replace or clone it |
| Wants no voice | Make a silent video, or one with music only |

If KiriTTS is the choice but is not connected, offer these options: connect it, use another service, supply a recording, or continue without a voice.

Sections 3 and 6 apply to every source. Sections 1, 2, 4 and 5 describe KiriTTS. For another source, keep the same principles: check the cost before you generate, keep one voice, make one clip per scene, and keep the original files. If the source gives no word timings, transcribe the audio with `npx hyperframes transcribe` and correct the text against the script.

KiriTTS runs as an MCP server. Tool names can differ by client, so read the tool schemas before the first call.

## 1. Account

Use the account that the user names. If several KiriTTS servers are connected and none was named, ask once. Call `get_usage` first. If the credits do not cover the script, or a call returns a credit error, stop and ask. Never switch accounts on your own.

## 2. Voice

Use the voice that the user names. Otherwise call `list_voices`, suggest one that fits the audience, and name it in the storyboard. Keep one voice, one account and one `instructions` text for the whole video.

`instructions` sets the delivery style in 100 characters or less. It cannot be combined with a changed `speed`, so leave `speed` unset.

## 3. Script

- Write the way people speak, in short sentences with one idea each.
- Keep a greeting in one clip, so that it sounds like one phrase.
- Read the script against the clock. If it is too long, cut words. Do not speed up the voice.
- Finish the script before you generate, because every retake costs credits.

## 4. Generate

Make one clip per scene and send the clips together. Regenerate only the clips that failed or changed. Download each file at once, because links expire in about a day. Save each `speech_id` in the project.

## 5. Timing

Call `get_word_timestamps` with each `speech_id`. It costs no credits. Use it for cuts, captions and word highlights. If you trim or add silence, shift the timings by the same amount.

## 6. Level

Keep the original file. Normalize a copy:

```bash
ffmpeg -i in.mp3 -af loudnorm=I=-16:TP=-2:LRA=9 -ar 48000 out.wav
```

Then check the clip lengths, word timings and levels.
