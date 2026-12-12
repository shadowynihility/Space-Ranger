# IPD v3 Data Rows

> Scope: the repeated data-record format only. Header/metadata rows are not
> described here; see `docs/IPD_V3_FORMAT.md` for the full specification.

## Record syntax

Each data row is one whitespace-separated line with **12 columns**:

```text
 y  x  area  L  W  ang  sum_raw  bkg  sat_frac  catalog_id  track_id  te
```

**Example (single row):**

```text
  1504.7038   7661.9980   1440.0     8.53     2.76   131.823   2660.5   454.62   0.0000            0       22   61365.4422169222
```

Parse by splitting on whitespace, **not** by fixed character offsets.

## Columns

| Col | Name | Unit | Meaning |
|---:|---|---|---|
| 1 | `y` | px | Centroid row coordinate |
| 2 | `x` | px | Centroid column coordinate |
| 3 | `area` | px | Connected-component area (minimum 1) |
| 4 | `L` | px | Major axis (minimum 1) |
| 5 | `W` | px | Minor axis (minimum 1; `1` = unresolved) |
| 6 | `ang` | deg | Major-axis position angle, 0–180 |
| 7 | `sum_raw` | DN | Raw component sum, **including sky background** |
| 8 | `bkg` | DN/px | Local background median |
| 9 | `sat_frac` | 0–1 | Fraction of saturated pixels |
| 10 | `catalog_id` | int | Star-catalog ID; `0` = unknown/unmatched; targets always `0` |
| 11 | `track_id` | int | Anchor number or target-track number; `0` for ordinary stars |
| 12 | `te` | MJD | Effective time of the row (includes rolling-shutter offset) |

> **Column order:** column 1 is `y`, column 2 is `x` — **not** `(x, y)`.

## Derived quantities

```text
net_flux = sum_raw - bkg * area
SNR      = net_flux / (noise * sqrt(area))
```

`sum_raw` is **not** a net flux; `bkg` is a per-pixel level, not a flux.

## Row order and types

Rows are written in four contiguous segments, in this order:

```text
1. anchors        (n_anchor rows)
2. targets        (n_target rows; slow / fast / pair)
3. ordinary stars (remaining rows, ascending net flux)
4. artifacts      (n_artifact rows, at the end)
```

The segment determines the type; v3 has **no flag column**:

```text
flag = -1  anchors
flag = +1  targets
flag = +2  artifacts
flag =  0  ordinary stars
```

The three counts are written in the file header (`C ANC`, header `TGT`,
`C ART`); consumers need them to split the segments.

## Identifiers

| Column | Anchors | Targets | Ordinary stars |
|---|---|---|---|
| `catalog_id` | catalog ID, else 0 | always 0 | catalog ID, else 0 |
| `track_id` | persistent anchor number (1, 2, ...) | local track number (convention ≥ 2001) | 0 |

- Anchor numbers persist from frame to frame; do **not** renumber or re-rank them.
- Target numbers are local to the producer, **not NORAD IDs**.
- Group target rows by column 11; do **not** assume one contiguous block per track.

## Pixel and timing notes

- Pixels are full-resolution, 0-based **raw detector pixels**; no distortion
  correction has been applied.
- For stellar rows, `te` is the frame epoch plus the rolling-shutter offset
  computed from the **row** coordinate `y`.
- Target rows may carry a producer-measured time (e.g. streak midpoint);
  column 12 is always authoritative.
- `area`, `L`, `W` are never 0; `1` means degenerate/unresolved.
