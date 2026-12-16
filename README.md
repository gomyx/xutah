# xutah

xutah handles datum shift for geographic coordinates with no configuration and no third-party packages.

xutah - datum shift for geographic coordinates, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about datum shift
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/xutah/releases) and [wiki](https://github.com/gomyx/xutah/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/xutah
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xutah sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
xutah [note] point #1: ring winding order matters in GeoJSON RFC 7946
xutah [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
xutah [note] point #3: GeoJSON puts longitude before latitude, the reverse of most 
xutah [note] point #4: WGS84 and web mercator coordinates look alike but are not in
xutah [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
xutah [note] point #6: polygons that cross the antimeridian need special handling
xutah [note] point #7: ring winding order matters in GeoJSON RFC 7946
xutah [pass] point #8: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
