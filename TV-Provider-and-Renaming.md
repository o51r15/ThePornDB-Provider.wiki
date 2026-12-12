# TV Provider

Register `/tv` against a **TV Shows** library and each site becomes a show, each release year a season, each scene an episode.

**Read this before committing to it.** TPDB scenes have no episode number, so `/tv` derives one from the air date: `2019-01-25` becomes **S2019E0125**. Stable, ordered, unique within a site-year; two scenes from the same site on the same day share an index but stay distinct by GUID.

The catch is Plex's side, and it is by design, not an oversight: the old Python plug-ins could hook the scanner, and Plex has stated there is "no plan currently" to offer that in the new API. So **Plex's TV scanner will not number typical scene filenames** — it reads the date but assigns no season or episode, so they land in `[Unknown Season]` and can never bind:

| Filename | Plex scanner result |
|---|---|
| `Show - 2019-01-18 - Title [WEBDL-1080p].mkv` | no index, no season |
| `Show.24.06.27.performer.XXX.mkv` | season 1, arbitrary episode |
| `Show - S2019E0118 - Title.mkv` | **index 118, season 2019** |

The included renamer converts a library to the third form, looking each file up in TPDB so the title is authoritative rather than parsed:

```bash
python3 tools/rename_for_plex.py '/path/to/Scenes'              # dry run + TSV report
python3 tools/rename_for_plex.py '/path/to/Scenes' --apply
python3 tools/rename_for_plex.py '/path/to/Scenes' --only 'Baby Got Boobs'
```

It handles ISO dates, `YY.MM.DD` release style and `DD.MM.YYYY`, skips names already in `S##E##` form, and refuses to guess — same-day collisions it can't resolve from the filename are reported as `AMBIGUOUS` and left alone.

**If renaming isn't something you want to do, use `/scenes`.** It matches on filename alone and has none of this constraint, which is why it's the drop-in replacement for the old Scenes bundle.

## Artwork

Each scene's poster is served as the episode still. It is announced as an
`Image` entry of type `snapshot`, which is the type Plex lists and selects
under **Edit → Poster** for a type-4 item — a `coverPoster` entry on an
episode is not offered there at all. Same picture, correct announcement.

`/tv` also answers `/library/metadata/<key>/images` for shows, seasons and
episodes. Plex asks for that route whether or not the manifest mentions it,
and retries a 404 hard.

---

See also: [Configuration](Configuration) ·
[Endpoints](Endpoints) ·
[Repairing Unmatched Items](Repairing-Unmatched-Items) ·
[Troubleshooting](Troubleshooting)
