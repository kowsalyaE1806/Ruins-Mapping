# Audio Assets

This folder contains generated 16-bit PCM `.wav` sound cues for **Ruins Mapping**:

- `fragment_collect.wav` — Ancient golden map fragment pickup chime
- `switch_activate.wav` — Carved stone lever / rune switch resonance
- `secret_found.wav` — Hidden passage discovery arpeggio
- `trap_hit.wav` — Trap impact cue
- `victory_fanfare.wav` — Level and expedition victory fanfare

In addition, `js/audio.js` uses a zero-dependency Web Audio API synthesizer for dynamic pentatonic ruins background music and low-latency sound effects so the game runs cleanly offline and over `file://` without browser CORS restrictions.
