# Tape Loop Deck

A virtual tape loop player that runs entirely in the browser (Web Audio API).

- **Deck:** upload sounds and each becomes a tape loop. Loop the clip at its own length, or pad it with silence to a set tape length and drag the clip to where it should start. Varispeed, reverse, and spinning reels. Drag a tape's grip (the dots by its number) to reorder the tapes and keep similar loops together; the mixer strips have the same grip, and both stay in the same order. With the grip focused, the arrow keys move a tape one place.
- **Scenes:** built-in sets (Studio demo, Nature, Microhouse, Empty deck), all synthesized in the browser. Save your current set as a named scene and recall it later; saved scenes, audio included, are kept in your browser. **Download loops (.zip)** saves every tape on the deck as its own WAV, in one .zip named after the scene: one full turn of each tape as it plays dry (trim, fades, tape length and placement, reverse and varispeed applied; the mixer's EQ, effects, sends, level and pan left off), numbered in deck order.
- **Patterns:** store which tapes play, and their levels, on pads A–H, then switch between them on the next grid line or chain them to change after set counts of bars or seconds. See [Patterns and transitions](#patterns-and-transitions).
- **Deck Link:** Axis Stack can pick any tape and play a copy of it in time with the deck, through its XY effects. See [Tapes in Axis Stack](#tapes-in-axis-stack).
- **Sound design:** generate microhouse-flavoured sounds — chord stabs, house piano and organ, synth-pop polysynths and arpeggios, melodies, basslines, drones, clicks, percussion, hats and textures — at a length in bars or seconds, and add them to the deck. See [Sound design](#sound-design).
- **Mixer:** a performance console with one strip per tape: gain, 3-band EQ with sweepable mid, an effects bus (tape drive, echo, reverb), tape speed, balance, volume fader, mute and solo.
- **Crossfader:** a DJ-style crossfader under the console. Put one tape on side A and one on side B and sweep between them. See [Crossfader](#crossfader).
- **Tape-head lamps:** a row of square lamps, one per tape, stays pinned under the top bar on the Mixer tab. A lamp is white while silence is under the head. Over the three seconds before the clip arrives, deep blue falls into it from the top until it is full, and it pulses as the clip starts; over the clip's last three seconds, white falls in from the top the same way, and it pulses as the clip ends. Timing follows tape speed, and the ramps shorten for clips or gaps under six seconds.
- **Strip layout:** every strip section (gain, EQ, effects bus, pan, fader) folds on its own from its title; Shift-click folds it on every strip. The Strip layout bar folds a section across the whole console and reorders sections by drag or arrows, with Console order and Faders first presets. The layout is remembered in the browser.
- **MIDI:** every major control is mappable. Each strip gets its own MIDI channel with a default CC layout, and MIDI learn remaps anything. Needs a browser with Web MIDI (Chrome, Edge, Opera).
- **Capture:** record bar-exact clips straight from Logic Rhythm, Boolean Melody Machine, Choir, Pocket Grains, Pocket Mouse and Padfield running in other tabs. See [Capture from apps](#capture-from-apps).
- **Save & export:** projects save as a .json file with the audio included. Export the mix as WAV or MP3, or a MIDI file with one track per tape.
- Dark and light themes.

Nothing is uploaded; all audio stays in your browser.

## Sound design

The **Sound design** tab makes new sounds from scratch with a small modular synth, all rendered in the browser.

- **Generate:** pick a **Sound** (Chord stab, Electric piano, House piano, House organ, Synth poly, Arpeggio, Melody, Vibes & mallets, Bassline, Drone, Orchestral haze, Fragments, Soft kick, Clap, Clicks, Percussion, Hats & shakers, Texture), a **Style**, a **Length** (¼ bar to 16 bars, or 1 to 30 seconds), a **Key** and mode (or leave them to chance) and a **BPM** (**Deck tempo** copies the pattern grid's), then press **Generate**. - **Style** reshapes the patch and sometimes the notes:
  - **Microhouse:** clean and swung, with dub echoes and tight filters.
  - **Shellac:** muffled, crackly, warbling tones, as if lifted from a worn record, cut into tiny stuttering loops.
  - **Afterhours:** soft FM electric pianos, round bass, lush width, gentle tape saturation.
  - **Hairline:** soft washes broken up by CD skips, buzzing repeats, dropouts and digital grit.
  - **Elastic:** squelchy FM, randomly bending pitches, ratcheting notes, bit-crushing.
  - **Loft:** classic house: bright piano and organ, lightly swung, clean and punchy with a little warmth; basslines sometimes turn into short organ basses.
  - **Neon:** synth pop: straight time, chorused and wide, glossy echoes; basslines often become octave eighths.
  - **Surprise me** picks one of these each time you generate.
- **Orchestral haze** loops strings and horns into a slow, blurred, beatless fog: long swells, wide voicings, vibrato, worn tape and gentle micro-looping.
- **House piano** and **House organ** comp jazzy ninth, eleventh and stacked-fourth voicings on syncopated two-bar rhythms: stabs in the last 16th or two before a change take the next chord, the top voice is led smoothly from chord to chord, some stabs add a left-hand root, and some slide in from a half step below. **Synth poly** uses the same voicing engine for triads, add9s and sus chords on straight eighths, stabs or held changes. A **Major** mode is now in the Key menu too.
- **Generate set** makes six tapes at once, all in one key, tempo, length and style: a soft kick, a clap, hats or clicks, a bassline, a harmony layer (chords, electric piano, house piano, drone or orchestral haze) and one more color (melody, mallets, fragments, percussion, texture or arpeggio). Loft sets lean on house piano and organ; Neon sets lean on synth poly and arpeggios. They arrive levelled and panned. **Set: add to deck** puts them alongside what's there and sets the grid to their tempo; **Set: replace deck** clears the deck first and adds four patterns (Intro, Groove, Full, Break) plus a chain you can switch on. Every tape in a set has **Edit sound**.
- **Ending:** **Loop · ends in silence** brings every note, tail and echo down to silence before the loop point, so the sound repeats without a click. A note that starts too close to the end to sound properly (less than half its natural length and under a quarter second of room) is left out rather than squeezed into a blip, and shows as an outline in the note view; vinyl hiss fades back in at the top of the loop. **Free running** lets notes and echoes run straight off the end. Ending, Length and BPM also change the current sound in place.
- **Audition** loops the sound (in time with the deck if it's playing). **Re-roll notes** keeps the sound and writes new notes; **Re-roll sound** keeps the notes and makes a new patch.
- **Add to deck** puts it on a new tape. Tapes made here have an **Edit sound** button that brings the sound back to this tab, where **Update tape** replaces the tape's audio in place.
- **Details** opens the full patch: sequence (swing, gate, transpose), VCO 1 and VCO 2 (wave, octave, semitone, fine, level, FM from VCO 2 into VCO 1, and unison: up to five detuned, stereo-spread copies of each), sub, noise, stereo width and scatter, a pitch envelope, the VCF (LP/BP/HP/notch, cutoff, resonance, key tracking, envelope amount, per-note random) with its own ADSR, the VCA with its ADSR, level and velocity, two LFOs (seven shapes, tempo-synced or free, to pitch, cutoff, level, pan or FM), an envelope filter (a follower sweeping a resonant filter), drive, a tempo-synced ping-pong echo, **Chop** (slice-by-slice micro-loops, CD skips, reversals and tape-speed jumps), and **Tape · vinyl · lo-fi** (wow, flutter, vinyl hiss and crackle, a top-end roll-off, bit depth and sample rate). VCO 2 also has an FM envelope for electric-piano bark and squelch, and the pitch envelope has a per-note random amount for rubbery bends. Every change re-renders.
- The recipe is saved with the tape in projects and saved scenes, so it stays editable.

## Patterns and transitions

The **Patterns** bar on the Deck tab holds eight patterns, A–H. A pattern is a snapshot of the deck: which tapes play (mute) and each tape's volume.

- **Store:** set the deck how you want it and tap an empty pad, or press **Store** and then a pad to overwrite it. **Clear** then a pad empties it. Double-click a pad to name it.
- **Switch on the fly:** tap a stored pad. While the deck plays, the switch waits for the next grid line set under **Switch** (right away, ¼ bar up to 16 bars); the pad's light blinks until it lands. Stopped, it switches straight away.
- **Grid:** bars of **BPM** × **Beats/bar**, counted from the moment you press play, or plain **Seconds**. **From tapes** picks a tempo that makes the longest tape a whole number of bars.
- **Fade:** cut, or ramp the levels over ¼ bar up to 8 bars (or seconds).
- **Chain:** add steps (a pattern and how many bars or seconds it lasts) and turn **Chain** on. Play starts at step 1; each step hands over to the next exactly on time. **At the end** loops the chain or stays on the last pattern. Tapping a pad while the chain runs jumps to that pattern's step; tapping one that isn't in the chain turns the chain off.
- Switches are scheduled on the audio clock just ahead of the line, so they land on the sample.
- **MIDI:** patterns A–H are notes 36–43 on channel 16 and Chain on/off is CC 23, all remappable with MIDI learn or the MIDI map.
- Patterns, grid and chain save with projects and saved scenes. The **Microhouse** scene comes with four patterns and a chain to try.

## Crossfader

The **Crossfader** panel sits under the console on the Mixer tab.

- **Sides:** pick a tape for **Side A** and one for **Side B**, or tap the **X-fade** tag on a strip to cycle it through A, B and off. A strip on a side gets a colored bar along its top. Tapes on neither side play as normal.
- **Fader:** drag the cap, tap the track to jump there, double-click to center. Arrow keys nudge it (Shift for fine), Home and End throw it fully to A or B. The readout shows each side's level.
- **Curve:** **Full middle** (default) keeps both sides at full level across the center, so halfway is the whole mix of both and each side fades out over its half of the travel. **Smooth** is a constant-power blend. **Sharp cut** holds both open until the last few percent at each end, for quick cuts.
- **Glide:** **Glide to A**, **Glide to B** and **Center** move the fader on their own over the **Glide** length, in bars of the pattern grid's tempo (or seconds when the grid is in seconds). Touching the fader stops a glide.
- **Swap sides** trades the two tapes and mirrors the fader, so what you hear doesn't change.
- The crossfader sits after the strip's pan and effects returns, so a faded-out tape's echo and reverb fade with it. Matrix sends leave ahead of the fader and aren't affected.
- **MIDI:** crossfader is CC 24, Glide to A CC 25 and Glide to B CC 26 on channel 16, all remappable.
- Sides, position, curve and glide length save with projects and saved scenes, and exports render at the current fader position.

## Tapes in Axis Stack

Open the deck and [Axis Stack](https://aaronvandorn.github.io/Axis-Stack/) in tabs of the same browser. In Axis Stack choose **Source → Deck** and pick a tape. Axis Stack gets the tape's loop once and plays its own copy locked to the deck's playback (within a millisecond or so), through its axis chains, while the deck keeps playing the tape as usual. The tape's card on the deck shows **↗ Axis Stack** while it's in use.

The copy follows the deck: it starts and stops with it, follows the tape's speed, picks up edits (trim, reverse, placement), and goes quiet while the deck has the tape muted, including pattern switches, which reach Axis Stack a moment early so both change on the same line.

This uses the shared `deck-link.js` module (embedded between `DECK-LINK` markers in both apps), a BroadcastChannel on the shared clock. Same browser and same site only.

## Capture from apps

Tape Loop Deck can record clips straight from Logic Rhythm, Boolean Melody Machine, Choir, Pocket Grains, Pocket Mouse and Padfield (Finger Drums, while its click is running). Axis Stack is listed too but has no bar grid, so use its own Export bar for it.

1. Open the deck and one or more of those apps in tabs or windows of the **same browser**.
2. Press play in the app. In the deck's **Capture from** bar (under the scenes), pick the app and a length (1 to 16 bars).
3. Press **Grab last N bars** to take the bars that have just played, or **Record next N bars** to record from the next bar line. While it records, the button turns into **Cancel**.

Each clip arrives as a new tape that loops at exactly its length, cut on the app's own bar lines, so a 4-bar clip of a 120 bpm pattern is exactly 8.000 seconds and loops seamlessly. It is named after the app, its bar count and its tempo, and saves with the project like any other tape.

- While the deck is open, each app keeps the last 48 seconds of its own sound, so you can grab after the fact. If the app has only just started, Grab gives you the full bars it has so far and says so.
- Clips are recorded from each app's own output, before the speakers, so other tabs' sound never leaks in.
- It works between tabs of one browser on one computer, not across computers.

How it works: the shared `jam-clips.js` module (embedded in every app between `JAM-CLIPS` markers) talks over a BroadcastChannel. The apps record through an AudioWorklet that counts audio frames, and the bar lines come from each app's own clock in the same frames, which is why clips are sample-exact.

## Discobot guest

Tape Loop Deck can be a unit in the rack of [Discobot](https://iw978599.github.io/discobot/), a browser sequencer and drum machine. In Discobot choose **Project → Add Guest Instrument** and paste `https://aaronvandorn.github.io/Tape-Loop-Deck/`. The unit should read **Connected**. Then:

- **Play All** starts every tape from the top on Discobot's first beat, and **Stop All** stops them. The deck's own play button is hidden while it is hosted. The tapes keep their own speeds, so Discobot's tempo changes leave them alone.
- The mix goes into Discobot's mixer instead of the page's speakers, played a fixed amount early (currently 120 ms) so it lands on the beat after Discobot holds it back.
- Discobot saves the deck's settings with its project, per scene: the tapes, their placement, trims, speed and reverse, the mixer, sends and master volume. **The tapes' audio is kept by Discobot too**, through its `files` feature: each recording, captured clip or loaded file is handed to Discobot once, and the settings name it by the id Discobot gives back. Original files go as they are when they fit in 8 MB; anything else goes as 16-bit WAV at its own sample rate, in 8 MB parts that are joined again sample for sample. The demo tapes are rebuilt here, so only their names are kept.
- Reloading Discobot, switching scenes (even while playing) and importing an exported project bring the tapes back with their audio. Switching scenes never stops the tapes or fetches audio twice; a tape whose audio is still on its way is silent until it arrives and then joins in time.
- A project shared by link, published, or opened on another device comes without the audio (only Discobot's **Export Project** file carries it). Those tapes keep their names, place and settings and say **Recording missing**: record them again or use **Replace sound**. If Discobot can't keep a recording (its space in the browser is full), the tape says so and keeps playing for the session; **Save project** still makes a file with all the audio.

Opened on its own, the deck is unchanged. To try a local copy, serve the folder (`python -m http.server 8000`) and add `http://localhost:8000/` as a guest.
