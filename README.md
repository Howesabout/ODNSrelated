# Jamotron

A Mellotron-style tape-replay keyboard that runs in Chrome (or any modern browser) using the Web Audio API. Everything is one file, `index.html`, with no samples or build step.

Open `index.html` in Chrome, click **Click to switch the tape motor on**, and play.

## Features

- Five synthesised tape banks: strings, flute, choir, cello and brass (keys `1`–`5`)
- 35-key range, G2 to F5, like the classic instrument
- An 8-second tape limit per key, shown as a red fill on the held key (can be turned off)
- Shared wow and flutter pitch modulation, tape hiss, a tape-head bump and soft saturation
- Volume, tone, pitch (±100 cents) and wow/flutter controls
- Keyboard octave buttons (or `Z`/`X`) move the whole keyboard up to two octaves lower or higher
- Mouse and multi-touch play, computer keyboard (`A`–`'` white keys, `W E T Y U O P` black keys), and Web MIDI input
