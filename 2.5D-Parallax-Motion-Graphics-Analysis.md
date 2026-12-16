The main technique is **2.5D Parallax Motion Graphics**, combined with digital cutout animation and cinematic transitions.

### 1. Techniques used

| Technique | Example in the video |
|---|---|
| **2.5D Parallax** | Foreground clouds, characters and backgrounds move at different speeds. |
| **Digital cutout animation** | Separately animated illustrations of dancers, masks and puppets. |
| **Radial zoom blur** | Fast camera movements between scenes. |
| **Object wipe transitions** | The ship's sail at 00:10 and flowers at 00:13 cover the screen to reveal the next scene. |
| **Kinetic typography** | Animated cultural titles and regional names. |
| **Beat synchronization** | Scene changes synchronized with the music. |
| **Texture compositing** | Vintage paper, ornamental patterns and golden details. |

### 2. What AI skill might be used?

The creator mentions **GPT 6.3 Astra** in the caption. However, the exact software and skill cannot be verified from the rendered video.

If you want to recreate this using an AI coding agent, I would recommend these tools.

| Tool or skill | Purpose |
|---|---|
| **Remotion — `remotion-best-practices`** | Programmatic video animation using React |
| **AI image generation** | Creating illustrated assets and backgrounds |
| **GSAP** | Smooth motion and complex transition timing |
| **FFmpeg** | Video rendering and audio processing |
| **After Effects** | Alternative for manual motion design |

My first choice for recreating this with **Codex would be Remotion + AI-generated layered illustrations**.

### 3. Prompt to recreate this style

Replace the bracketed values before copying the prompt. Use `auto` for either the resolution or the aspect ratio to calculate it from the other. If you leave both on `auto`, the default is 1920 × 1080 at 16:9.

| Example | Duration in seconds | Resolution (width × height) | Aspect ratio |
|---|---:|---|---|
| Instagram Reels or TikTok | 15 | 1080 × 1920 | 9:16 |
| Portrait feed | 30 | 1080 × 1350 | 4:5 |
| Square feed | 20 | 1080 × 1080 | 1:1 |
| Landscape HD | 40 | 1920 × 1080 | 16:9 |
| Landscape 4K | 60 | 3840 × 2160 | 16:9 |

```text
Create a cinematic 2.5D animated cultural showcase
using Remotion and React.

Duration in seconds: [40]
Resolution in pixels (width x height): [1920x1080]
Aspect ratio (width:height): [auto]
Frame rate in fps: [30]

Visual direction:
- Vintage Indonesian illustrated poster aesthetic
- Intricate traditional ornamental patterns
- Deep emerald green, crimson red and antique gold
- Textured parchment backgrounds
- Elegant serif typography

Animation:
- Multilayer parallax depth
- Independent foreground and background movement
- Cinematic camera push-ins and pull-outs
- Radial zoom blur transitions
- Object-based wipe transitions
- Animated ornamental elements
- Smooth easing and motion blur
- Beat-synchronized scene changes

Generate separate transparent illustration assets
for each subject and decorative element.

Make all four settings editable through Remotion input props.
Use calculateMetadata to set width, height, fps and durationInFrames.
Round duration in seconds times fps to the nearest whole frame.

If only the resolution is specified, derive the aspect ratio.
If only the ratio is specified, use a 1080 px short edge and
calculate the long edge to the nearest even pixel.
If both are auto, use 1920x1080. If the supplied dimensions
and ratio conflict, ask which to keep before rendering.

Fit the opening, scenes, transitions and closing title into
the requested duration. Cut on musical beats where possible.
For shorter videos, use fewer scenes so titles stay readable.
For longer videos, extend camera moves and add detail shots.

Recompose each scene for the selected canvas. Stack titles and
subjects in portrait, balance them side by side in landscape,
and center the focal point in square layouts. Scale artwork
proportionally and keep faces and text clear of the edges.
```

**The key skill here is motion design and layered compositing.** Most subjects retain their original poses throughout each scene. The illusion of movement comes from carefully choreographed layers, camera movements and transitions.
