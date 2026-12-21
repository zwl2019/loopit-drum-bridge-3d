# DRUM BRIDGE 3D

Hop across the drum bridge on the beat. Every perfect step adds a new drum layer to the song.

话题标签：音乐节奏

## How to play

- **Tap** the left, center, or right lane as each drum stone reaches the glowing pads at your feet.
- **Swipe** left or right to hop sideways onto the next stone.
- Keyboard also works: **← ↓ →** (or A / S / D, J / K / L). Space hits the center lane.
- The first tap on **TAP TO START** starts the music and the hopping at the same time. The speaker button (bottom right) switches sound on/off; the button at bottom left pauses.

## The song

A 90-second crossing in three parts, with the tempo rising as you go:

| Part | Time | Tempo | Feel |
|------|------|-------|------|
| 1 | 0–30s | 92 BPM | One stone per beat, gentle lane changes |
| 2 | 30–60s | 108 BPM | Off-beat stones join in |
| 3 | 60–90s | 124 BPM | Dense off-beats, full-speed finale |

Every **PERFECT** step adds a drum layer — kick, hats, snare and shaker, woodblock and bass, then a pentatonic melody — up to five layers playing at once. A **MISS** drops a layer, breaks your combo, and costs one of your 8 hearts (a 16-combo streak wins a heart back). Lose all hearts and the bridge goes quiet; reach the far shore and the whole band joins in for the finale, with a grade, score, max combo, and accuracy breakdown. **PLAY AGAIN** restarts instantly.

## Tech notes

- Single `index.html`, zero external dependencies or assets — open it in any modern browser.
- Hand-written Canvas perspective projection (no WebGL, no libraries): three-lane drum-stone bridge over a sunset river, far-shore stage, follow-camera feel.
- All music is synthesized live with WebAudio (kick / snare / hats / woodblock / bass / plucked melody). Beat scheduling and hit judgement run on `AudioContext.currentTime`, so there is no timer drift.
- Portrait-first layout (designed for 390×844 and 360×800), DPR capped at 2, particle budget auto-reduces on low-end devices for a smooth 60 fps.
