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
| Pink halo | Pink cloud bank, glowing halo ring, birds, leafy silhouettes | Dreamy chords, breeze, crickets |

## Art styles

Any mood can be shown in any of six styles:

- **Anime**: the original look, with bright skies and glowing lights
- **Cinematic**: a film look, with grain, bloom, letterbox bars and color grading
- **Sketch**: a live pencil drawing on paper, with hatching and a slight line "boil"
- **Watercolor**: soft, bleeding colors on textured paper
- **Pixel**: chunky retro pixel art with a reduced palette
- **Retro VHS**: scanlines, tracking roll, color bleed and a PLAY tag

## YouTube on a screen in the scene

- Choose **YouTube** as the sound source and paste a YouTube or YouTube Music link (a song, video or playlist)
- The song plays through YouTube's official player, shown on a screen inside the scene: a laptop on the study desk, a wall TV in the café, a billboard on the rooftop, a hanging monitor on the train, and a retro TV everywhere else
- Recently played songs are saved as quick buttons
- In a group room, everyone switches to the same video, and play, pause and position stay in sync
- Some videos can't be embedded (their owners turned it off); the app tells you when that happens

## Story mode: Kuro's Night

An original ambient story about a little black cat named Kuro, told across one night in eight chapters:
The Rooftop, The Window, The Café, The Last Train, The Sea, The Wish, The Dream and Home.

- Each chapter switches to its mood (with matching music), shows a title card, and adds Kuro to the scene
- Short narration lines fade in at the bottom as the chapter goes on
- Pace: Quick (2 min a chapter), One evening (20 min) or Whole night (1 hour)
- Skip to the next chapter or stop anytime
- In a group room, everyone follows the same chapter at the same time

## Group rooms

Listen together with friends on different devices:

- Tap **Group room**, type your name, and **Create a room** to get a code like `MOON-427`
- **Share invite** sends a link; friends open it (or type the code) and tap **Join**
- Everyone hears the same mood and the same beat, in sync, and shares one focus timer
- Anyone in the room can change the mood or start the timer
- Art style, volume and prayer times stay personal
- Solo mode works exactly as before when you're not in a room

Rooms use [Supabase Realtime](https://supabase.com/docs/guides/realtime) broadcast and presence. No accounts and no database tables; nothing is stored after everyone leaves. The music stays in sync because every device generates the same beat from a shared seed and start time.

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
- Sound sources: lofi beats, ambience only, YouTube, or **My songs**, a saved list that mixes audio files from your device with YouTube Music song links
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

Plain HTML, CSS and JavaScript, plus a pinned copy of `supabase-js` in `vendor/` for group rooms. The scenes are drawn on a `<canvas>`, the art styles are applied as post-processing on each frame, and all music and ambience are synthesized in the browser.
