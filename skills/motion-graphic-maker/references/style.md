# Modern, minimal style

Use this look by default. The user's brand or a different requested style wins.

## 1. One idea, one object

Before the storyboard, find one object from the subject that can carry the whole film. It changes role instead of leaving the screen: the coffee surface becomes a cup, and the cup becomes a clock.

- Link scenes with that object or one camera move. Use a hard cut only on a beat or a real change of topic.
- If every scene is "text fades in, text fades out", the concept is not ready. Go back to the idea.

## 2. Frame

- One ground color, one ink color and one accent. Keep the accent for the single thing that matters most in a scene.
- One focus point, and at least a third of the frame empty.
- One alignment for the whole film. Left-aligned text on one margin looks calmer than centered lines of different lengths.
- Large type with a clear size jump: the headline is at least twice the size of the next text.
- Depth comes from light on a real object: a soft shadow or a rim. No glow, glass panels, neon or decorative gradients.

## 3. Movement

| Move | Duration | GSAP ease |
| :--- | :--- | :--- |
| Text line rises from behind a mask | 0.9-1.1 s, next line 0.10-0.15 s later | `expo.out` |
| Camera pull back, push in or shape change | 1.4-1.8 s | `expo.inOut` |
| Small detail appears | 0.3-0.6 s | `power2.out` |
| Slow drift while the viewer reads | whole hold | `none` or `sine.out`, 3-4% scale at most |

- Overlap moves: start the next one before the last one settles. Never let everything stop at once before the ending.
- Move `transform` and SVG attributes. Fade only to hide a handover, not as the main effect.
- No bounce or elastic on text. No spinning, shaking or glitching without a reason in the brief.
- **Frame rate:** 60 fps for graphics, because fast moves look smoother. Use 30 fps when the film contains camera footage or the platform asks for it.

## 4. Two patterns that work

**Mask reveal.** The parent hides the overflow and the child moves. For Khmer, use a line height of at least 1.6, so that the mask does not cut the marks.

```js
tl.fromTo("#line1", { yPercent: 105 }, { yPercent: 0, duration: 1.1, ease: "expo.out" }, 0);
```

**One camera for two layers.** Draw the world at its final size and start close. Scale the text layer with the same ease and center, so that both move as one.

```js
const near = 7;
tl.fromTo("#world", { scale: near, svgOrigin: "540 690" }, { scale: 1, svgOrigin: "540 690", duration: 1.7, ease: "expo.inOut" }, 2.6);
tl.fromTo("#text", { scale: 1 }, { scale: 1 / near, transformOrigin: "540px 690px", duration: 1.7, ease: "expo.inOut" }, 2.6);
```

Vector shapes stay sharp when the camera is close. Do not scale up bitmaps.

## 5. Test the still frames

Pause at the middle of each move and at each hold. Every frame should look like a poster: one focus, clean edges and nothing half hidden by accident. If a frame looks empty or crowded, fix the layout before the motion.
