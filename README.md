# Yoru Radio

An anime-style lofi station made to run in the background on an iPad (or in any browser). "Yoru" means "night" in Japanese.

## Moods

Each mood has its own animated scene, generated music and ambient sounds:

| Mood | Scene | Sound |
| --- | --- | --- |
| Rainy night | City window in the rain, neon signs, a cat on the sill | Jazzy chords, rain, distant traffic |
| Late-night study | Moonlit window, desk lamp, steaming mug | Mellow piano, night crickets |
| Sunset drive | Hills and power lines rolling past a car window | Upbeat lofi, road hum, wind |
| Snow cabin | Snowy pine forest, firelight flicker | Soft brushes, crackling fire, wind |
| Space drift | Ringed planet through a porthole, shooting stars | Dreamy pads, low drone |
| Rooftop chill | Dusk skyline, clouds, blinking antenna lights | Head-nod lofi, city air |
| Beach night | Moonlit ocean, shimmering moon path, swaying palm | Soft brushes, rolling waves |
| Night train | City lights streaking past, swaying hand straps | Upbeat lofi, track clacks and rumble |
| Rainy café | Rainy street bokeh, pendant lamps, steaming cup | Jazzy chords, café murmur, rain |

## Art styles

Any mood can be shown in any of six styles:

- **Anime**: the original look, with bright skies and glowing lights
- **Cinematic**: a film look, with grain, bloom, letterbox bars and color grading
- **Sketch**: a live pencil drawing on paper, with hatching and a slight line "boil"
- **Watercolor**: soft, bleeding colors on textured paper
- **Pixel**: chunky retro pixel art with a reduced palette
- **Retro VHS**: scanlines, tracking roll, color bleed and a PLAY tag

## Prayer times

- A small card under the clock shows the current prayer, a countdown ring to the next one, and its time
- Times are calculated offline from your location (use your device location or type in coordinates)
- Methods: ISNA, Muslim World League, Egyptian, Karachi, Umm al-Qura; Standard or Hanafi Asr
- At prayer time a full-screen animation appears, the music fades out and the adhan plays
- Load your own adhan audio file once (it's saved in the browser); until then a soft chime plays
- Turn the adhan on or off for each prayer
- The app needs to stay open with the screen on for the adhan to play

## Features

- Lofi beats generated live with the Web Audio API, so they never loop exactly
- Three sound sources: lofi beats, ambience only, or your own songs (stored in the browser)
- Separate music and ambience volume
- "Auto by time" picks a mood for the time of day
- Big clock, 25/5 focus timer with a chime, 30/60/90-minute sleep timer
- Night dimming from 11pm to 6am
- Controls hide themselves; tap the screen to show them
- Works in landscape and portrait

## Run it

It's a single file with no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

On an iPad, open it in Safari, then use Share → Add to Home Screen. Set Auto-Lock to Never so the screen stays on.

## Tech

Plain HTML, CSS and JavaScript. The scenes are drawn on a `<canvas>`, the art styles are applied as post-processing on each frame, and all music and ambience are synthesized in the browser.
