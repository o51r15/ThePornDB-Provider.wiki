# Troubleshooting

Start with the two endpoints that tell you where the problem is. Neither
contains your token, so both are safe to paste into an issue.

```bash
curl -s http://your-server:8080/health | python3 -m json.tool
curl -s http://your-server:8080/scenes/selftest | python3 -m json.tool
```

`/selftest` makes a real API call and names the step that broke. `/health`
shows whether the key is set and what the cache is doing.

## Nothing matches, and a rescan doesn't help

**A metadata refresh never re-matches.** This is the single most common cause
of "it still doesn't work" after a fix. When Plex fails to match an item it
stores a `local://` stub, and that stub is permanent — refreshing metadata on
it will never ask the provider again.

Only three things create a new binding:

1. A **fresh scan of a file Plex has not seen before**
2. A manual **Fix Match** on the item
3. The **repair tool**, which drives Fix Match for you in bulk

If you were running a version before 2.0.0, you may have a lot of these: an
upstream outage used to be answered with an empty container, which Plex took
as "this file matches nothing" and recorded permanently. See
[Repairing Unmatched Items](Repairing-Unmatched-Items).

## Everything returns 503

The provider is telling you ThePornDB did not answer, or rejected the request.
This is deliberate — the alternative is an empty container that Plex believes
forever.

```json
{"error": "upstream unavailable", "detail": "ThePornDB did not answer; try again"}
```

Check in this order:

```bash
curl -s http://your-server:8080/health        # apiKeyConfigured, upstreamUnavailable
docker logs tpdb-provider | grep "upstream unavailable" | tail -5
```

The log line carries the status and URL. The usual causes:

| Log says | Cause |
|---|---|
| `upstream 401` | Token wrong, expired, or not set |
| `upstream 422` | A rejected parameter — check `TPDB_OSHASH_ENABLE` is off |
| `upstream 429` | Rate limited; it will clear |
| `giving up on … : HTTP 5xx` | ThePornDB is having problems |
| `giving up on … : Connection refused` | No route out of the container |

Recovery is immediate once the upstream returns — transport failures and 5xx
are deliberately not negative-cached, so a blip does not make a scene look
absent for the next five minutes.

## `upstreamUnavailable` is climbing during a normal scan

That should not happen while ThePornDB is healthy. Something is making a
request it rejects, and the log names it:

```bash
docker logs tpdb-provider | grep "upstream unavailable" | tail
```

A `422` here almost always means `TPDB_OSHASH_ENABLE` is on and Plex's own
hash is being forwarded. Turn it off.

## The agent isn't in the library's dropdown

The agent list is cached by the Plex client. Hard-refresh Plex Web
(<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>).

The server is the source of truth:

```bash
curl -s 'http://your-plex:32400/system/agents?mediaType=1' | grep -i custom
```

If your identifier appears there, the agent exists and the dropdown is stale.
If it does not, re-add the provider under **Settings → Metadata Agents**, and
check the Plex server can actually reach the URL — a container on a different
Docker network, or a `localhost` URL entered while Plex is itself in a
container, both fail here.

Plex rejects any identifier that does not start with
`tv.plex.agents.custom.`.

## The library silently went back to Plex Movie

Plex reverts a library to its built-in agent when the primary provider keeps
returning no results. Check the Plex log for:

```
Primary provider tv.plex.agents.custom.… failed to return a result for item ID …, skipping item
```

Then what the provider actually received and answered:

```bash
docker logs tpdb-provider | tail -50
```

A response of exactly **123 bytes** is an empty container — the provider
answered "no matches". Set `TPDB_LOG_LEVEL=DEBUG` and restart to log the hints
Plex sent, which shows whether the filename arrived at all, and in which key.

## Wrong item matched

Set `TPDB_LOG_LEVEL=DEBUG` and look at the hint Plex sent — it is rarely what
you would guess from the filename.

If the query came through as something very short, that is the likely cause.
ThePornDB does a loose substring search, so a short query returns real but
arbitrary matches and the automatic match takes the top one.
`TPDB_MIN_QUERY_LENGTH` (default 2) blocks the worst of it; raise it if your
library has names that clean down to two or three characters.

A manual **Fix Match** is exact: it sends the item's GUID, which the provider
resolves directly rather than searching. Those are read from `guid`, `guids`
and `Guid` in every shape Plex uses, so a correction sticks.

## Every lookup returns empty

Check the upstream contract first:

```bash
curl -s 'http://your-server:8080/scenes/selftest?q=some+title'
```

If that fails, the problem is the token or ThePornDB itself, not matching.

If `selftest` is fine but lookups are not, confirm `TPDB_OSHASH_ENABLE` is
off, then check whether the filename is reaching the provider at all —
`TPDB_MATCH_BY_FILENAME` and `TPDB_STRIP_PATH` govern what gets searched.

## `failed to parse JSON response: 'object expected' at 1:NN`

A nested container was emitted as an array instead of an object. Plex rejects
the *whole* response, so the item gets nothing. `NN` is the byte offset of the
offending `[` — count to that column in the response body to find the key.
See [Plex Provider API Notes](Plex-Provider-API-Notes).

## A whole site is missing most of its scenes

Raise `TPDB_MAX_SITE_PAGES`. The default of 60 covers 6,000 scenes per site at
`TPDB_SITE_PAGE_SIZE=100`. Do **not** raise the page size above 100 —
ThePornDB returns an empty body for larger values.

If a site walk hits an unanswered page it fails with a 503 rather than
returning a short list, so a partial season is not something you should see.

## Episodes land in `[Unknown Season]`

Plex's TV scanner could not parse a season or episode from the filename, so
there is nothing for the provider to bind to. This is a scanner limitation,
not a provider one, and Plex has stated there is no plan to let providers hook
the scanner. See [TV Provider and Renaming](TV-Provider-and-Renaming), or
switch the library to `/scenes`, which matches on filename alone.

## Episode stills aren't offered under Edit → Poster

Fixed in 2.0.0 — episode art is now announced as `snapshot` rather than
`coverPoster`, which is the type Plex lists for a type-4 item. Items matched
before the upgrade need a metadata refresh to pick it up.

## The API is being hit too hard

Read `/health`:

```json
"cache": {"hits": 10, "misses": 6, "hitRate": 0.739, "upstreamCalls": 3,
          "negativeHits": 7, "coalesced": 0}
```

`upstreamCalls` is the number that matters, judged against your Plex request
count. The measured baseline on a live container is five self-tests costing
two upstream calls, and eight lookups of a missing record costing one.

If `upstreamCalls` tracks Plex's request count instead:

- **More than one gunicorn worker.** The cache is in-process, so a second
  worker is a second cache. The shipped Dockerfile runs `--workers 1
  --threads 8`; if you override the command, keep it that way.
- **Container restarting.** The cache is in memory and starts empty.
- **`TPDB_CACHE_TTL=0`**, which disables every tier.

A cold cache right after a restart legitimately shows a low hit rate.

If `evictions` is high and the site tier is full, raise
`TPDB_CACHE_SITE_ENTRIES` — see [Configuration](Configuration).

## Checking the provider is alive

```bash
curl -s http://your-server:8080/health
curl -s http://your-server:8080/scenes      # should return a MediaProvider document
docker inspect --format '{{.State.Health.Status}}' tpdb-provider
```

## Reporting a bug

Include `/health` and `/scenes/selftest` output (neither contains your token),
your Plex version, the library type and the agent it uses. For a matching
problem, add the `DEBUG` line showing the hint Plex sent.
