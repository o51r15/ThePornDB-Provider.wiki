# Endpoints

The service listens on **8080**. Each provider path — `/scenes`, `/movies`,
`/jav`, `/tv` — exposes the same shape under its own prefix. The operator
endpoints sit at the root.

The sample output below is real, captured from a running instance.

## Operator endpoints

### `GET /health`

Liveness, plus a live picture of the cache. No credentials in the output —
only whether the key is *set* — so it is safe to paste into an issue.

```json
{
  "status": "ok",
  "apiKeyConfigured": true,
  "providers": {"scenes": "/scenes", "movies": "/movies", "tv": "/tv"},
  "selftest": "/scenes/selftest?q=<title>",
  "cache": {
    "entries": 3,
    "maxEntries": 1000,
    "tiers": {
      "search":   {"entries": 1, "maxEntries": 300},
      "record":   {"entries": 1, "maxEntries": 300},
      "site":     {"entries": 0, "maxEntries": 200},
      "negative": {"entries": 1, "maxEntries": 200}
    },
    "hits": 10,
    "misses": 6,
    "negativeHits": 7,
    "hitRate": 0.739,
    "evictions": 0,
    "upstreamCalls": 3,
    "upstreamErrors": 0,
    "upstreamUnavailable": 0,
    "coalesced": 0,
    "ttl": 3600,
    "searchTtl": 600,
    "siteTtl": 604800,
    "negativeTtl": 300
  }
}
```

The numbers worth watching:

- **`upstreamCalls`** against your Plex request count. During a warm scan it
  should sit far below. The measured baseline on a live container is five
  self-tests costing two upstream calls, and eight lookups of a missing record
  costing one.
- **`upstreamUnavailable`** should stay at zero in normal use. If it climbs
  while ThePornDB is up, something is making a request it rejects — check the
  logs for the status and URL.
- **`negativeHits`** rising during a scan is the cache doing its job: Plex
  retries a failed lookup hard, and each remembered miss is an upstream call
  that did not happen.
- **`tiers`** shows each budget separately. See
  [Configuration](Configuration) for why they are separate.
- **`coalesced`** counts requests that waited on an in-flight call for the same
  key instead of making their own.

A cold cache right after a restart legitimately shows a low hit rate and a
high call count. Judge it once it has been running a while.

### `GET /{provider}/selftest?q=<title>`

Makes a real API call and reports exactly which upstream fields came back
present, missing or empty. This is the first thing to run after a config
change: it fails at the step that is actually wrong, rather than leaving you
reading Plex's logs to guess.

```json
{
  "status": "ok",
  "identifier": "tv.plex.agents.custom.theporndb.scenes",
  "apiKeyConfigured": true,
  "query": "Brazzers",
  "search": {"resultCount": 20},
  "mapped": {
    "match": {
      "ratingKey": "49fc853b-069f-471f-a661-3048a6617c73",
      "guid": "tv.plex.agents.custom.theporndb.scenes://movie/49fc853b-…",
      "title": "Brazzers Exxtra Brazzers Beach",
      "studio": "Brazzers Exxtra",
      "originallyAvailableAt": "2025-07-15",
      "year": 2025,
      "score": 100,
      "type": "movie"
    },
    "metadata": {
      "Collection": [{"tag": "Brazzers Exxtra"}, {"tag": "Brazzers"},
                     {"tag": "MindGeek (Aylo)"}],
      "Genre": [{"tag": "All Sex"}],
      "Role": [{"tag": "Angela White", "thumb": "…"}],
      "Extras": {"size": 1, "Metadata": [{"type": "trailer", "url": "…"}]}
    }
  }
}
```

Returns `200` when the chain is healthy and `503` when it is not, so it works
as a container healthcheck as well as a diagnostic.

If ThePornDB cannot be reached, the report names that rather than letting the
generic 503 handler answer:

```json
{"status": "error", "error": "upstream unavailable: giving up on … "}
```

## Plex-facing endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/{provider}` | Provider manifest |
| `POST` | `/{provider}/library/metadata/matches` | Match candidates |
| `GET` | `/{provider}/library/metadata/{ratingKey}` | One item; `?includeChildren=1` embeds children |
| `GET` | `/{provider}/library/metadata/{ratingKey}/children` | Seasons of a show, or episodes of a season |
| `GET` | `/{provider}/library/metadata/{ratingKey}/grandchildren` | Every episode of a show |
| `GET` | `/{provider}/library/metadata/{ratingKey}/images` | Artwork |
| `GET` | `/{provider}/library/metadata/{ratingKey}/extras` | Trailers |

`/children`, `/grandchildren` and `/extras` exist on the movie providers too,
and answer with an empty container. A movie has no children, but omitting the
route makes Plex log 404s for every item.

### `GET /{provider}`

The manifest Plex fetches when you add the URL under
**Settings → Metadata Agents → Add Provider**. The identifier it carries is
what the agent list then offers.

```json
{"MediaProvider": {
  "identifier": "tv.plex.agents.custom.theporndb.scenes",
  "title": "ThePornDB Scenes",
  "version": "2.0.0",
  "Feature": [
    {"type": "metadata", "key": "/library/metadata"},
    {"type": "match", "key": "/library/metadata/matches"}
  ],
  "Types": [{"type": 1, "Scheme": [{"scheme": "tv.plex.agents.custom.theporndb.scenes"}]}]
}}
```

Only `match` and `metadata` features exist in the Plex provider API. There is
no scanner hook, which is the whole reason `/tv` needs renamed files and
`/scenes` does not — see
[TV Provider and Renaming](TV-Provider-and-Renaming).

`Types` is `1` (movie) for `/scenes`, `/movies` and `/jav`, and `2`, `3`, `4`
(show, season, episode) for `/tv`.

### `POST /{provider}/library/metadata/matches`

Plex posts hints — a title, a filename, sometimes a year or a hash. The
provider pulls its own GUID out first if one is present, and otherwise builds
a query from the filename and throws it at ThePornDB's `parse` endpoint.

```json
{"MediaContainer": {
  "identifier": "tv.plex.agents.custom.theporndb.scenes",
  "size": 1, "totalSize": 1, "offset": 0,
  "Metadata": [{
    "ratingKey": "49fc853b-069f-471f-a661-3048a6617c73",
    "guid": "tv.plex.agents.custom.theporndb.scenes://movie/49fc853b-…",
    "key": "/library/metadata/49fc853b-069f-471f-a661-3048a6617c73",
    "title": "Brazzers Exxtra Brazzers Beach",
    "studio": "Brazzers Exxtra",
    "originallyAvailableAt": "2025-07-15",
    "year": 2025,
    "score": 100,
    "type": "movie",
    "thumb": "…", "art": "…"
  }]
}}
```

An automatic match is truncated to `TPDB_MAX_RESULTS` **before** paging, and
`totalSize` reports the true size of what is on offer. Getting that order
wrong made every page after the first come back empty while `totalSize`
reported the truncated count.

GUIDs are read from `guid`, `guids` and `Guid`, including lists of strings and
lists of `{"id": …}` — Plex does not use one shape consistently, and a GUID is
exact where a filename search is not.

### `GET /{provider}/library/metadata/{ratingKey}`

One item, fully populated: title, studio, summary, release date, runtime,
content rating, genres, cast with face images, poster, background, trailer and
collections.

Rating keys:

| Provider | Key | Type |
|---|---|---|
| `/scenes`, `/movies`, `/jav` | the TPDB scene or movie UUID | movie (1) |
| `/tv` | `show-<siteId>` | show (2) |
| `/tv` | `season-<siteId>-<year>` | season (3) |
| `/tv` | `ep-<sceneUuid>` | episode (4) |

GUIDs follow `<identifier>://<type>/<ratingKey>`.

A rating key that does not parse returns `404`, not an empty container. An
empty container tells Plex the item exists and has nothing in it, which it
takes as final.

## Paging

Plex sends paging as **query parameters** — `X-Plex-Container-Start` and
`X-Plex-Container-Size` — at least as often as it sends the headers of the
same name. Both are read, query parameters first.

```
GET /tv/library/metadata/season-92-2019/children?X-Plex-Container-Start=0&X-Plex-Container-Size=3
GET /tv/library/metadata/season-92-2019/children?X-Plex-Container-Start=3&X-Plex-Container-Size=3
```

A provider that reads only the headers returns the same slice every time, and
Plex walks offsets 0 → 580 receiving identical bodies.

`Size=0` is a cheap probe for `totalSize` and must return no items — clamping
it to 1 returns a full item that was not asked for.

## Status codes

| Code | Means |
|---|---|
| `200` with items | matched |
| `200`, empty container | the upstream answered, and there is genuinely nothing |
| `404` | no such record, or an unparseable rating key |
| `503` | ThePornDB did not answer, or rejected our request |

That last row is the important one. An empty `200` is permanent as far as Plex
is concerned, so it is reserved for answers, never for failures —
see [Plex Provider API Notes](Plex-Provider-API-Notes).

```json
{"error": "upstream unavailable", "detail": "ThePornDB did not answer; try again"}
```

sent with `Retry-After: 300`.
