# Quality bar

These numbers are starting points, not official platform rules. Follow the user's or the platform's own specification when there is one.

## Before the final render

Look at a snapshot of every scene and every transition. All of these must be true:

- **Hook:** the first three seconds make the topic clear, even without sound.
- **One idea:** each scene has one message and one focus point.
- **Background:** a full-size element inside the composition paints the background. The page background alone can be lost and render as black.
- **Text size:** on 1080x1920, body text is at least 48 px and headlines at least 80 px. On 1920x1080, use at least 36 px and 64 px.
- **Contrast:** at least 4.5:1 for text, measured against the real background.
- **Safe area:** on vertical video, key content stays out of the top 15%, the bottom 20% and the right 18%.
- **Reading time:** each text stays long enough to read twice at a normal pace.
- **Captions:** spoken words have captions that match the script, and never cover key content.
- **Consistency:** at most two type families and one small palette.
- **Motion:** nothing moves without a reason, jumps, or stops half-finished at a cut. Scenes are linked by an object or a camera move, not only by fades.
- **Ending:** the last scene has one clear call to action, if the video has a goal, and holds for at least two seconds.

Avoid generic gradients, filler text and effects that do not serve the message.

## Render without libx264

Fallback encoders at default settings can leave specks and wrong colors. Render lossless frames, then encode them with a high bitrate and correct color tags:

```bash
npx hyperframes render . --format png-sequence --fps 60 -o frames
ffmpeg -framerate 60 -i frames/frame_%06d.png \
  -vf "scale=in_range=pc:out_range=tv:out_color_matrix=bt709,format=yuv420p" \
  -c:v libopenh264 -b:v 14M \
  -colorspace bt709 -color_primaries bt709 -color_trc bt709 -color_range tv \
  -movflags +faststart renders/final.mp4
```

This makes a silent file. For a film with sound, add the finished mix as a second input with `-i mix.wav -c:a aac -b:a 192k`. Delete the frames after the checks pass.

## After every render

Run these on the draft and the final file:

```bash
# Size, frame rate, duration and audio stream
ffprobe -v error -show_entries stream=codec_type,codec_name,width,height,r_frame_rate:format=duration -of default=nw=1 final.mp4

# One frame per scene: repeat with a time inside each scene, then view every image
ffmpeg -v error -ss <seconds> -i final.mp4 -frames:v 1 frame-01.png

# Unwanted black sections
ffmpeg -hide_banner -i final.mp4 -vf blackdetect=d=0.2 -an -f null - 2>&1 | grep black_start

# Loudness of the full mix, if the video has sound
ffmpeg -hide_banner -i final.mp4 -af ebur128=peak=true -vn -f null - 2>&1 | tail -n 14
```

- The size, frame rate and duration match the brief.
- `blackdetect` prints nothing when it finds no black section, and `grep` then exits with 1. That is a pass. It does not catch a wrong black background behind bright content, so compare each frame with its snapshot.
- Every viewed frame is complete: no missing font, image or cut text, no wrong colors, and no specks or blocks from the encoder.
- The full mix is near -14 LUFS, with a true peak below -1 dBTP. Keep music clearly below speech.
- If a check fails, fix the project and render again. Do not explain it away.
