# elevation-sources

The DTM sources behind Freemap's elevation API, terrain shading
([`terrain-tiles`](https://github.com/FreemapSlovakia/terrain-tiles)) and
terrain pyramid, one directory per dataset; and in [`dsm/`](#surface-models-dsm)
the surface models only `terrain-tiles` serves.

Deployed to `/fm/storage1/backend.freemap.sk-data/elevation-sources` on fm6,
where it is a checkout of this repository. Edit it here and pull there; a
deploy of [`dem-pyramid`](https://github.com/FreemapSlovakia/dem-pyramid)
refuses to run if that checkout is dirty or behind.

## Layout

```
245-de_by/
  source.json
  source.vrt   -> /fm/storage2/dtm/de_by/all.vrt
  mercator.tif -> /fm/storage2/terrain/de_by.tif
```

One directory per dataset, named `NNN-slug`. Anything without a `source.json`
is ignored, which is how `.git` and this README stay out of the way.

The two symlinks point at rasters on fm6, so they dangle anywhere else:

| Link | Target |
| --- | --- |
| `source.<ext>` | The original raster, which the elevation API reads; `.vrt` or `.tif` after its target. |
| `mercator.tif` | Where one is built: the dataset in EPSG:3857 on the XYZ pixel grid of its zoom, Int32 heights in 2 mm steps, nodata `-2147483648`, average overviews down to z8 — what `terrain-tiles` serves. A dataset with this link is in `dem-pyramid`'s terrain pyramid too. |

GDAL opens a VRT through the link with its relative sources intact.

### Directory name

| Part | Meaning |
| --- | --- |
| `NNN` | Precedence. The first source covering a point answers for it, so a **lower number outranks a higher one**. `990-gedtm30` is the global fallback for land; only its shading bands and their fills, `995-water` and `999-ocean` rank below it. `terrain-tiles` orders its sources by it too. |
| `slug` | Lowercase. The dataset's id downstream, and up to its first `-` or `_` the **model** it belongs to, as the elevation API reports it: an ISO country code for a national model, the model's own id otherwise. `245-de_by` and `249-de_th` are both `de`, `090-es-29` is `es`, `340-sonny-gb` is `sonny`. |

Numbers are spaced so a source can be inserted between two others without
renaming them. They need not be contiguous, but they must be unique.
Renumbering changes only the precedence; renaming the slug changes what the
API reports and renames the pyramid's storage for the dataset, so pick it once.

## source.json

Every field below is required unless marked optional. No other keys are read.

```json
{
  "attributions": [
    {
      "name": "DMR 5.0: ÚGKK SR",
      "url": "https://www.skgeodesy.sk/gku/produkty-sluzby/na-stiahnutie/zbgis.html#lls"
    }
  ]
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `attributions` | array | What to display when this dataset is used. Must hold at least one entry — a dataset with none stops `dem-pyramid` from starting, because serving uncredited data is a licence breach. |
| `attributions[].name` | string | The credit line **verbatim** as the licence asks for it, including any required rights-holder wording. Displayed as given; consumers do not reformat it. |
| `attributions[].url` | string, optional | A page to link the credit to. Omit the key entirely when there is nowhere sensible to point. |
| `shadingOnly` | boolean, optional | `true` for a dataset that only links a `mercator.tif`, its heights being another dataset's `source.<ext>`. The elevation API skips it. |
| `osmSource` | string, optional | The `source=` tag for OSM data derived from this dataset. Set it only where the licence is known to allow use in OpenStreetMap; streamfinder marks data from a dataset without it for the mapper to check. |

Several entries are normal where one dataset merges data from several
providers: `340-sonny-gb` carries eight, one per survey it was compiled from.

## Adding a dataset

1. Add `NNN-slug/source.json` here, with its credit, and the `source.<ext>`
   link to its raster; add `mercator.tif` once it is built for shading. Push.
2. Pull on fm6.
3. Once `mercator.tif` is linked, the dataset is in the pyramid: on the data
   host run `bin/index.sh`, which measures the rasters itself, and restart
   `terrain`, `terrain-tiles` and `freemap`. Leaving out `terrain-tiles` keeps
   serving the old shading. `dem-tool check` says when the index lags the
   source list.

**Removing `mercator.tif` from a dataset the pyramid reads needs the same third
step.** `dem-pyramid` refuses to start while its cache still holds a dataset
that no longer links one, since it then has no credit to show for it — so unlink
it here, then run `bin/index.sh` on the data host. Otherwise the next restart
of a running service is where it surfaces.

This list is the superset. The Sonny datasets have no `mercator.tif`: they are
served by the elevation API only — they bridge the gap between national data and
GEDTM30, and fall back to SRTM where Sonny found no national lidar, which no
field here distinguishes.

`999-ocean` is 0 m over the oceans and nodata on land: the OSM water polygons
(Caspian left out, its surface is −28 m) at z10, built by `terrain-tiles`'
`scripts/build-ocean.sh`. Ranked last, it fills only where no DTM has data. The
elevation API reads it after SRTM, for free reads too. It must
stay out of `dem-pyramid`, whose prominence search takes nodata for the sea.

`990-gedtm30`'s `mercator.tif` covers Europe only, at z13. `991-gedtm30-z12`,
`992-gedtm30-z11` and `993-gedtm30-z10` shade the rest of the world in latitude
bands — up to 62°, 62–77°, north of 77° — each built by `terrain-tiles`'
`scripts/build-gedtm30.sh` at its zoom. They are `shadingOnly`: the global
original is `990-gedtm30`'s `source.tif`.

`996-gedtm30-fill-z12`, `997-gedtm30-fill-z11` and `998-gedtm30-fill-z10`,
also `shadingOnly`, fill each band's gaps that the ocean leaves, north of
60° S: interpolated from the band, the ocean's 0 m and hand-drawn water
polygons at their level, by `terrain-tiles`' `scripts/build-gedtm30-fill.sh`.
`dem-pyramid` leaves them out, as it does `999-ocean`.

`995-water` fills the OSM water areas no DTM covers — lagoons, estuaries and
lakes such as the IJsselmeer — each at one flat level taken from the DTMs on
and around it, built by `terrain-tiles`' `scripts/build-water.sh`. Its
`source.tif` is on GEDTM30's grid in metres, its `mercator.tif` the usual
z13 raster.

The directory name without its number is what identifies a dataset
downstream: `010-sk` becomes `sk`, `090-es-29` becomes `es_29` in the pyramid,
and `terrain-tiles` credits `245-de_by` as `de_by`.

## Surface models (`dsm/`)

`dsm/` holds surface models — ground plus buildings and vegetation — laid out
like the top level: `dsm/NNN-slug/` with `source.json` and `mercator.tif`.
`terrain-tiles` serves them under `/dsm/`, each pixel from the first surface
model with data, by these numbers; and under `/dsm-dtm/`, falling back to the
terrain models above.

Every other consumer reads only the top level and skips a directory without a
`source.json`, so none of them sees `dsm/` or takes a surface for terrain.
Keep it that way: no `source.json` in `dsm/` itself, and no surface model at
the top level. A slug must not repeat one at the top level, as
`terrain-tiles` credits both through one `/licenses`.

## Consumers

- **Freemap's elevation API** (`freemap-v3-api`) — reads the rasters and
  returns these credits.
- **[`streamfinder`](https://github.com/FreemapSlovakia/streamfinder)** —
  derives streams from the rasters in their own CRS, the first source with
  data in the area on top, and tags them from `osmSource` or these credits.
- **[`terrain-tiles`](https://github.com/FreemapSlovakia/terrain-tiles)** —
  serves elevation and shading tiles from the `mercator.tif` rasters, the
  surface models' under `/dsm/` and `/dsm-dtm/`, and credits them from here.
- **[`dem-pyramid`](https://github.com/FreemapSlovakia/dem-pyramid)** — indexes
  the `mercator.tif` of every dataset that links one, in directory order, and
  reports per render which models answered it, with these credits. It holds no
  source list of its own: each raster's zoom and extent are measured by
  `dem-tool index-plan` and cached on the data host.
