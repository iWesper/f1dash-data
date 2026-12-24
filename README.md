# Race replay data

Static race replay files baked from [OpenF1](https://openf1.org) data and
served with GitHub Pages. Start at `v1/index.json`.

Each session directory holds `manifest.json` (timing, events, track),
`positions.bin.gz` (car positions and gaps on a fixed 4 Hz clock) and
`telemetry/{driver}.bin.gz`. `laps.json`, beside the sessions, has every
driver's best qualifying lap, and `v1/{season}/pace.json` how fast every car was in
each race of a season. The binary layout is documented in the
replay format module of the app repository.

## Licence

Derived from OpenF1 data and shared under the same licence,
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Not affiliated with Formula 1. F1 and related marks are trademarks of
Formula One Licensing B.V.
