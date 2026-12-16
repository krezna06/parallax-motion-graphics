<div align="center">

<sub><samp>◈ &nbsp; KREZNA06 &nbsp; / &nbsp; MOTION DESIGN &nbsp; / &nbsp; FIELD GUIDE</samp></sub>

# 2.5D Parallax Motion Graphics

**Create depth from still illustrations. Time the reveal to the beat.**

![Technique: 2.5D](https://img.shields.io/badge/TECHNIQUE-2.5D-22d3ee?style=flat-square&labelColor=172033)
![Prompt: Remotion](https://img.shields.io/badge/PROMPT-Remotion-818cf8?style=flat-square&labelColor=172033)
[![License: MIT](https://img.shields.io/badge/LICENSE-MIT-34d399?style=flat-square&labelColor=172033)](./LICENSE)

[**▶ Watch Kabupaten Trenggalek**](https://www.threads.com/share/BAFy2puLqd) &nbsp; · &nbsp; [**Read the guide ↗**](./2.5D-Parallax-Motion-Graphics-Analysis.md) &nbsp; · &nbsp; [**Copy the prompt ↗**](./2.5D-Parallax-Motion-Graphics-Analysis.md#3-prompt-to-recreate-this-style)

</div>

## `01` Inside the shot

At **00:07** in *Kabupaten Trenggalek*, a fishing boat comes into view at Pantai Prigi. Watch how the distance between the boat and the headlands changes as the camera moves in.

| Layer | Artwork | Motion |
| :--- | :--- | :--- |
| `Z−2` Background | Distant hills and sky | Drift slowly to anchor the horizon. |
| `Z−1` Subject | Fishing boat | Scale up and rock gently with the swell. |
| `Z 0` Foreground | Breaking waves | Sweep across the frame to hide the cut. |

At **00:10**, the wave reveals the Larung Sembonyo offering. The foreground doubles as the transition.

## `02` Configure a render

Open the [Remotion prompt](./2.5D-Parallax-Motion-Graphics-Analysis.md#3-prompt-to-recreate-this-style), describe your subject, and replace the four bracketed values. Give the completed prompt to your coding assistant to generate a React composition.

```text
Duration in seconds: [15]
Resolution in pixels (width x height): [1080x1920]
Aspect ratio (width:height): [auto]
Frame rate in fps: [30]
```

This preset produces **450 frames** in **9:16**. Set the aspect ratio to `auto` to derive it from the pixel dimensions.

<details>
<summary><strong>More presets and framing tips</strong></summary>

| Format | Resolution | Ratio | Framing |
| --- | --- | --- | --- |
| Reels / TikTok | `1080 × 1920` | `9:16` | Stack the title above the subject. |
| Portrait feed | `1080 × 1350` | `4:5` | Leave space for a location label. |
| Square feed | `1080 × 1080` | `1:1` | Center the action and frame it with foliage. |
| Widescreen | `1920 × 1080` | `16:9` | Place the subject and title side by side. |

</details>

## `03` Map the timeline

```mermaid
flowchart LR
    A["Separate layers"] --> B["Animate depth"]
    B --> C["Sync to beats"]
    C --> D["Render MP4"]
    style A fill:#122236,stroke:#22d3ee,color:#e0f2fe
    style B fill:#122236,stroke:#22d3ee,color:#e0f2fe
    style C fill:#211d42,stroke:#a78bfa,color:#ede9fe
    style D fill:#092e29,stroke:#34d399,color:#d1fae5
```

At **150 BPM**, eight beats span **3.2 seconds**, or **96 frames** at 30 fps. For a 15-second edit, four eight-beat scenes leave 2.2 seconds for a closing title.

---

<div align="center">

<sub>Created by <a href="https://github.com/krezna06">@krezna06</a> &nbsp; · &nbsp; <a href="./LICENSE">MIT License</a></sub>

</div>
