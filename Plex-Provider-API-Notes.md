# Notes on Plex's Provider API

Field notes on Plex's custom metadata provider API (PMS 1.43.0+), gathered
while building this provider and its siblings. The API is barely documented,
so most of what follows was learned from Plex's actual request log rather than
from a spec.

Everything here is about the *protocol*, not about ThePornDB.

## What a provider can and cannot do

A provider is an HTTP service. Plex fetches a manifest from it, and the
manifest declares `Feature` entries. **Only two feature types exist:**

| Feature | Meaning |
|---|---|
| `match` | Plex posts hints, you return candidates |
| `metadata` | Plex asks for an item by rating key, you return a document |

There is no scanner hook, no ordering feature, and no way to add a setting to
Plex's own UI. If you want a behaviour toggle, it lives in your service's
environment, not in Plex.

The identifier **must** start with `tv.plex.agents.custom.` or Plex rejects
the registration outright. The suffix is restricted to `[a-zA-Z0-9.]`, rating
keys to `[a-zA-Z0-9_-]`, and GUIDs follow `{scheme}://{metadataType}/{ratingKey}`.

`Types` are numeric: `1` movie, `2` show, `3` season, `4` episode. Declare
every type you serve — a provider that declares only `2` will never be asked
for a season.

## An empty 200 is authoritative, and permanent

The single most expensive thing to get wrong.

If a provider answers a match or children request with an empty container,
Plex believes it: this file matches nothing, this season has no episodes. It
then writes `local://` stubs for the files it could not place.

Those stubs are **permanent**. A metadata refresh re-reads the provider but
does **not** re-run matching, so once a file is a `local://` stub it stays one
until it is removed from the library and re-added, or you Fix Match it by
hand.

The practical rule: never turn an upstream failure into an empty success.

| Upstream | Correct response |
|---|---|
| answered, nothing found | empty `200` |
| did not answer, or rejected the request | `5xx` |

A 5xx makes Plex retry later. An empty 200 makes Plex commit to a wrong answer
forever.

**The subtle half:** on a provider where "nothing found" is rare, you can
treat an empty result as suspicious. On one where filenames routinely fail to
parse, you cannot — 503ing those would make Plex retry them forever instead.
So the line has to be strictly *did the upstream answer*, and a `400` or `422`
is **not** an answer. It is a problem with your own request, and this provider
learned that the hard way: a bad `hash` parameter returned `422` for 4,222 of
4,223 lookups, and every one became a confident "no match".

## A refresh is not a re-match

Worth stating on its own, because it shapes every recovery procedure:

- **Refresh metadata** — re-fetches documents for items already matched.
- **Match / Fix match** — re-runs the match step.
- Changing the library's agent does not re-match anything by itself.

So a configuration fix that changes *which* record a file maps to needs a
match, not a refresh.

## Paging arrives as query parameters

The documented mechanism is the `X-Plex-Container-Start` /
`X-Plex-Container-Size` headers. In practice Plex sends them as **query
parameters** at least as often:

```
/library/metadata/season-92-2019/children?X-Plex-Container-Start=3&X-Plex-Container-Size=3
```

Read both, query parameters first. A provider that only reads the headers
returns the whole list every time, and Plex walks offsets 0 → 580 receiving
identical bodies.

Clamp `size`, and note that `Size=0` is a legitimate cheap probe for
`totalSize` — clamping it to 1 returns an item nobody asked for.

Truncate to your automatic-match cap **before** slicing the page, and report
the true size of what is on offer. Doing it the other way round makes every
page after the first come back empty while `totalSize` reports the truncated
count.

## Nested containers are objects, never arrays

This one fails silently, which is the worst kind.

```json
"Children": {"size": 2, "Metadata": [ ... ]}
```

Not `"Children": [ ... ]`. A bare array fails the **entire** response with:

```
failed to parse JSON response: 'object expected' at 1:NN
```

`NN` is the byte offset of the offending `[`. Flask sorts JSON keys
alphabetically, which is what makes that number usable — count to that column
and you find which key is wrong. This bit twice here: once on `Children`
(column 44) and again on `Extras` (column 100).

The same holds for `Role`, `Genre`, `Collection` and friends when nested
inside an item.

## Hint keys are inconsistent

A match POST does not have a stable schema. Across observed requests the title
arrives as `title` or `name`; the filename as `filename` or `file`; the year
as `year`, sometimes embedded in the title, sometimes absent. GUIDs turn up
under `guid`, `guids` and inside a `Guid` array, as bare strings or as
`{"id": …}` objects.

Reading one spelling makes every lookup answer with an empty container (123
bytes), and Plex logs:

```
Primary provider … failed to return a result, skipping item
```

then silently reverts the library to its built-in agent. That is exactly what
happened to one library here.

So read every plausible key and take the first non-empty one. This provider
keeps explicit tuples — `TITLE_KEYS`, `FILE_KEYS`, `YEAR_KEYS`, `HASH_KEYS`,
`GUID_KEYS` — rather than reaching for one name and hoping.

Log the raw hint at `DEBUG`. When an item matches wrong, the hint is the only
evidence of what Plex actually asked for.

## Plex never sends an episode match

Despite type 4 being declarable, Plex's flow is:

1. match the **show**
2. fetch the show's **seasons** with `includeChildren=1`
3. fetch each season's **episodes**

It never posts a type-4 match request. A season returned without its episodes
binds nothing.

## `/images` is requested but undocumented

Plex asks for `/library/metadata/<key>/images` for movies, shows, seasons and
episodes. It is not in the feature list and not in any documentation found,
but the requests are real, and a 404 is retried hard — eight times per item in
the logs that prompted this note.

Implement it. Likewise `/extras`, `/children` and `/grandchildren` on a movie
provider: return an empty container rather than letting them 404.

## Episode art is announced as `snapshot`

For a type-4 item, an `Image` entry of type `snapshot` is listed and selectable
under **Edit → Poster**. A `coverPoster` entry on an episode is not offered
there at all. Same URL, different announcement.

## The scanner is not yours to influence

Plex, on the new API: *"There is no plan currently for hooking into the
scanner like the old Python plug-ins did."*

Whatever season and episode the scanner assigns is what a provider has to bind
against. Its TV scanner also falls back to season 1 when it cannot parse one.
This is the entire reason the `/tv` provider needs renamed files and `/scenes`
does not — see [TV Provider and Renaming](TV-Provider-and-Renaming).

## Rating keys are yours, but constrain them

Plex treats the rating key as an opaque string and round-trips it. It becomes
part of a URL path, so:

- keep it to a safe character set and validate on the way in
- make it parseable without ambiguity
- reject anything that does not parse, rather than guessing. An unparseable
  key is not an empty collection; answering `200` with an empty container
  tells Plex the thing exists and is empty, which it takes as final

## Concurrency

Plex fans out aggressively during a scan: many parallel requests for the same
item, the same artwork. Two consequences:

- **Coalesce in-flight work.** Without single-flight, ten parallel requests
  for one record are ten upstream calls.
- **One process, many threads.** An in-process cache plus single-flight is
  per-process, so a second gunicorn worker is a second cache with its own
  misses. This provider runs `--workers 1 --threads 8` deliberately.

The symptom of getting that wrong is a `/health` hit rate that looks fine
while `upstreamCalls` tracks Plex's request count.

## A new agent may not appear in the dropdown

The agent list is cached client-side in Plex Web. `GET /system/agents?mediaType=1`
on the server is the source of truth; hard-refresh the browser
(<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>).

## Unauthenticated, by design

Plex sends custom providers **unauthenticated** requests, and there is no
provider-side auth in the API. Plex calls this fine for development or
local-only hosting and advises against publishing a public API. Keep it on
your LAN.

---

Sources for Plex's stated direction:
[Custom Metadata Providers announcement](https://forums.plex.tv/t/announcement-custom-metadata-providers/934384) ·
[Metadata Agents](https://support.plex.tv/articles/200241558-agents/) ·
[developer.plex.tv/pms](https://developer.plex.tv/pms/index.html)
