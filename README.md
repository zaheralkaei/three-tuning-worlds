# Three Tuning Worlds

The same twelve fifths, three different realities. Compare equal temperament, the historical wolf-fifth tuning, and the comma-drifting pure-fifth spiral — in the browser, in seconds.

Pick a tuning. Pick a style. Listen and watch.

## Run it

Single HTML file, no build, no dependencies. Just open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge). No server needed.

If your browser is fussy about local files, you can also serve the folder with any static server:

```
python -m http.server 5555
# then open http://localhost:5555
```

## The three worlds

**Equal Temperament** — the modern standard. 12 semitone-equal fifths (700¢ each). The circle closes perfectly: 12 × 700¢ = 8400¢ = 7 octaves. Nothing drifts, nothing beats, nothing breathes.

**Natural Fifths / Wolf** — the historical tuning. 11 pure fifths (701.955¢) + 1 wolf fifth (678.5¢, 23.46¢ too narrow). The circle closes only if you squash one fifth. Listen for the harsh narrow fifth in the upper octave.

**Spiral of Fifths** — 12 pure fifths in a row, with no correction. The circle never closes; each revolution drifts by the Pythagorean comma (23.46¢). Notes in the same pitch class across revolutions are labelled with their accumulated comma.

## Two playback styles

- **Succession** — 12 notes ascending one at a time. Equal closes on C9 (= 7 octaves above C2, exactly). Wolf closes on C9 via the wolf squeeze. Spiral continues climbing (in True mode) or wraps in [C3, C4) (in In-range mode).
- **Intervals** — 12 fifths played as simultaneous dyads, one for each step of the Circle of Fifths. Equal plays 12 identical 700¢ fifths. Wolf plays 11 identical 702¢ fifths and one dissonant 678.5¢ wolf. Spiral plays 12 consecutive 702¢ pure-fifth dyads.

## Octave fold toggle

A global toggle that applies to all modes × both play styles:

- **In-range** — every note is octave-folded into [C3, C5) so you hear everything in a comfortable register. This is the default; it's what most demos use.
- **True** — notes play at their mathematical frequencies. Pitches climb (or fall) continuously; some will leave audible range. Use this to hear what each mode *actually* sounds like, including the wolf fifth or the comma-drift.

## Controls

- Tempo: 30–200 bpm
- Play / Stop
- Revolutions: 1–9 (spiral mode only — how many comma-drifts to layer in Succession)
- Click any note on the spiral canvas to play it
- ⓘ button (top right) for the about/credit modal

## Files

```
index.html         # everything: UI, audio, canvas, modes
```

Single file by design. Open the source if you want to see how the spiral is drawn, how the wolf interval is computed, or how the audio is synthesized.

## License

MIT. See [LICENSE](LICENSE).

---

Conceptualized and implemented by [Zaher Alkaei](https://github.com/zaheralkaei).
