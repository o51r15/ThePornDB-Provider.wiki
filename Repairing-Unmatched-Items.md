# Repairing Unmatched Items

Before 2.0.0, an upstream failure was answered with an empty container. Plex
took that as authoritative — this file matches nothing — and wrote a
`local://` stub. Those stubs are permanent: a refresh re-fetches metadata for
items already matched and never re-runs matching.

So upgrading stops new ones appearing. It repairs none of the ones already
there. On a scene library that can be thousands of files.

`tools/rematch_unmatched.py` is the repair pass. It finds every item still on
a `local://` id in the libraries using your agent, asks Plex to match it again
— which asks the provider, now answering properly — and applies the result
when it is unambiguous.

## Running it

It ships inside the image, so there is nothing to check out:

```bash
docker exec tpdb-provider python3 tools/rematch_unmatched.py \
    --plex http://your-plex:32400 --token <your-token>
```

That lists what it would change and **changes nothing**. When the list looks
right:

```bash
docker exec tpdb-provider python3 tools/rematch_unmatched.py \
    --plex http://your-plex:32400 --token <your-token> --apply
```

The token can come from `PLEX_TOKEN` in the environment instead of `--token`.
It is never printed.

Standard library only, Python 3.9+, so it also runs from a checkout without
installing anything.

## What it does, and does not, touch

It only looks at libraries whose agent starts with the provider's identifier
prefix, so other libraries are never scanned. `--library "XXX Scenes"` narrows
it further, and can also point it at a library on a different agent if you
know what you are doing.

Items that already carry a real GUID are left alone. Only placeholders are
candidates.

## Why it refuses things

The tool applies a match only when the best candidate scores at least
`--min-score` (default 85) **and** beats the runner-up by `--margin`
(default 5). Anything closer is listed for you to settle by hand:

```
left alone, settle these with Fix Match (3):
  Some Site - 2019-04-05 - Sauna            too close: 92 vs 90
  Another Scene                             best score 61 below 85
  Third One                                 no candidates
```

That caution is deliberate. A stub is visible and recoverable — you can see
at a glance that an item never matched. A file bound to the *wrong* scene
looks finished, and nobody ever looks at it again. When in doubt the tool
leaves the obvious problem in place rather than creating a hidden one.

Lower `--min-score` if your library produces consistently weaker scores, but
raise `--margin` at the same time: the margin is what protects you from
same-site, same-day scenes that legitimately score alike.

## Options

| Flag | Default | What it does |
|---|---|---|
| `--plex` | `http://127.0.0.1:32400` | Plex base URL |
| `--token` | `$PLEX_TOKEN` | Plex token; never printed |
| `--agent` | `tv.plex.agents.custom.theporndb` | Agent prefix identifying your libraries |
| `--library` | — | Library name; repeatable |
| `--apply` | off | Actually re-match. Without it, nothing changes |
| `--min-score` | `85` | Lowest score worth applying |
| `--margin` | `5` | How far the best must beat the runner-up |
| `--limit` | `0` | Stop after this many items; `0` means all |
| `--pause` | `0.5` | Seconds between applied matches |

`--limit 20` is a good way to try it on a handful first and look at the result
in Plex before letting it run through a few thousand.

## What it cannot fix

- **Files Plex's scanner never indexed.** If an item is in `[Unknown Season]`
  on the `/tv` provider, there is no season or episode for anything to bind
  to. That is a scanner problem — see
  [TV Provider and Renaming](TV-Provider-and-Renaming).
- **Items ThePornDB genuinely does not have.** If the match comes back empty,
  it comes back empty.
- **Anything while the upstream is down.** Run it when `/health` is clean,
  otherwise every lookup is a 503 and the tool reports failures rather than
  repairs.

## Afterwards

Check a few items in Plex before running it over a large library. If something
bound wrongly, Fix Match corrects it — and because a Fix Match sends the
item's GUID, the correction is exact rather than another search.

---

See also: [Troubleshooting](Troubleshooting) ·
[Plex Provider API Notes](Plex-Provider-API-Notes)
