# Three Tuning Worlds

The same twelve fifths, three different realities. Compare equal temperament, the historical wolf-fifth tuning, and the comma-drifting pure-fifth spiral — in the browser, in seconds.

Pick a tuning. Pick a style. Listen and watch.

## Run it

Single HTML file, no build, no dependencies. Just serve the folder over HTTP and open it.

```
python -m http.server 5555
# then open http://localhost:5555
```

Any static file server works.

## The three worlds

**Equal Temperament** — the modern standard. 12 semitone-equal fifths (700¢ each). The circle closes perfectly. Nothing drifts, nothing beats, nothing breathes.

**Natural Fifths / Wolf** — the historical tuning. 11 pure fifths (702¢) + 1 wolf fifth (678.5¢). The circle closes only if you shrink one fifth. Listen for the harsh narrow fifth in the upper octave.

**Spiral of Fifths** — 12 pure fifths in a row, with no correction. The circle never closes; each revolution drifts by a syntonic comma (~21.5¢). Notes in the same pitch class across revolutions are labelled with their accumulated comma.

## Two playback styles

- **Succession** — 12 ascending notes from C2 to F8, then back to start
- **Intervals** — 12 fifths played as dyads, each a fifth above the last

## Controls

- Tempo: 30–200 bpm
- Play / Stop
- Revolutions: 1–8 (spiral mode only — how many comma-drifts to layer)

## Files

```
index.html         # everything: UI, audio, canvas, modes
```

Single file by design. Open the source if you want to see how the spiral is drawn or how the wolf interval is computed.

## License

MIT. See [LICENSE](LICENSE).
