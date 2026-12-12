# Configuration

Everything is environment variables. The Plex provider API has no Plex-side
preferences pane, so the bundle's `DefaultPrefs.json` moved to `.env`.

`.env.example` in the repo carries the same list with comments.

## Credentials

| Variable | Bundle preference | Default | What it does |
|---|---|---|---|
| `TPDB_API_KEY` | `personal_api_key` | — | **Required.** Token from your theporndb.net account settings |

Never logged, never echoed in a response, never written to disk by the
service. `/health` reports only whether it is *set*.

Keep it in a `.env` file outside the repository. The shipped `.gitignore`
excludes `.env`, but the safest arrangement is to keep the real file in a
separate deployment directory entirely, so a stray `git add` cannot reach it.

## Provider identity

| Variable | Default | What it does |
|---|---|---|
| `TPDB_IDENTIFIER` | `tv.plex.agents.custom.theporndb.scenes` | Must start with `tv.plex.agents.custom.` |
| `TPDB_TITLE` | `ThePornDB Scenes` | Name Plex shows for the provider |
| `TPDB_MOVIES_ENABLE` | `true` | Serve `/movies` |
| `TPDB_MOVIES_IDENTIFIER` | `…theporndb.movies` | |
| `TPDB_MOVIES_TITLE` | `ThePornDB Movies` | |
| `TPDB_JAV_ENABLE` | `false` | Serve `/jav` |
| `TPDB_JAV_IDENTIFIER` | `…theporndb.jav` | |
| `TPDB_JAV_TITLE` | `ThePornDB JAV` | |
| `TPDB_TV_IDENTIFIER` | `…theporndb.tv` | |
| `TPDB_TV_TITLE` | `ThePornDB Scenes (TV)` | |
| `TPDB_VERSION` | `2.0.0` | Reported in the manifest |

Plex rejects an identifier that does not carry the `tv.plex.agents.custom.`
prefix, and the suffix is restricted to `[a-zA-Z0-9.]`.

Changing an identifier makes Plex treat it as a different agent. Every item
matched under the old one keeps pointing at a provider that no longer answers,
so change these only on a library you are willing to re-match.

## Matching

| Variable | Bundle preference | Default | What it does |
|---|---|---|---|
| `TPDB_MATCH_BY_FILENAME` | `match_by_filepath_enable` | `true` | Use the filename rather than Plex's cleaned title |
| `TPDB_STRIP_PATH` | `filepath_strip_path_enable` | `true` | Search the basename, not the full path |
| `TPDB_CLEANUP_ENABLE` | `filepath_cleanup_enable` | `false` | Apply the cleanup regexes below |
| `TPDB_CLEANUP_REGEX` | `filepath_cleanup` | — | Comma-separated regexes stripped before searching |
| `TPDB_CLEANUP_REPLACE` | `filepath_replace` | — | Replacement for the above |
| `TPDB_SCORE_METHOD` | `score_method` | `default` | `default` (upstream relevance) or `custom` (Levenshtein) |
| `TPDB_CUSTOM_SCORE` | `custom_score` | `{site} {date} {title}` | Levenshtein target when `custom` |
| `TPDB_MAX_RESULTS` | — | `20` | Automatic-match candidate cap |
| `TPDB_MAX_PAGE_SIZE` | — | `500` | Ceiling on a client-requested page size |
| `TPDB_MATCH_RETRY_DEPTH` | — | `3` | Retries with trailing words dropped, on a miss |
| `TPDB_MIN_QUERY_LENGTH` | — | `2` | Shortest query worth sending upstream |
| `TPDB_OSHASH_ENABLE` | `oshash_matching_enable` | `false` | Leave off — see below |

**The retry depth** exists because ThePornDB's `parse` endpoint ignores the
release tokens it recognises and treats the rest as title text, so one
unrecognised word is the difference between three results and none —
*Submissived Constance 1080p* matched where *Submissived Constance 720hd* did
not. On a miss the query is retried with trailing words dropped, never below
two words.

It runs on a **miss**, never on an outage. That distinction is the whole point:
before 2.0.0 an unanswered call looked like a miss, so this loop fired three
more queries at a service that was already failing — twelve upstream requests
for one file, measured, and still a confident "no match" at the end.

**The minimum query length** was measured, not guessed. ThePornDB does a loose
substring search, so a one-character query comes back with a full page of real
matches — `a` returns *A Kink a Day…*, `x` returns *X Size* — and Plex takes
the top row on an automatic match. A filename that cleans down that far would
bind to whatever sorted first. Two is the threshold because `1`, `69` and
`xqz` already return nothing on their own: the only thing it blocks is the
length that cannot carry meaning.

### About `TPDB_OSHASH_ENABLE`

Leave it off unless your files genuinely carry OpenSubtitles hashes. Plex puts
its **own** hash in every match request, and ThePornDB rejects any `hash` that
is not 16 hex digits by failing the entire call:

```
422 {"message":"The hash must be valid hash.","errors":{"hash":["The hash must be valid hash."]}}
```

Forwarding it blindly returned empty results for **4,222 of 4,223 lookups**.
The provider now only sends a hash matching `^[0-9a-fA-F]{16}$`, and only when
this is enabled.

That incident is also why a `422` is now answered with a `503` rather than an
empty container: a rejected request is a problem with *our* call, not evidence
that your file is unmatchable.

## Metadata shaping

| Variable | Bundle preference | Default | What it does |
|---|---|---|---|
| `TPDB_CUSTOM_TITLE_ENABLE` | `custom_title_enable` | `false` | Rewrite item titles |
| `TPDB_CUSTOM_TITLE` | `custom_title` | `{actors} - {title} [{studio}/{series}]` | |
| `TPDB_CONTENT_RATING` | — | `XXX` | |
| `TPDB_COLLECTIONS_FROM_SITE` | `collections_from_site` | `true` | |
| `TPDB_COLLECTIONS_FROM_PARENTS` | `collections_from_parents` | `true` | |
| `TPDB_COLLECTIONS_FROM_NETWORKS` | `collections_from_networks` | `true` | |
| `TPDB_COLLECTIONS_FROM_TAGS` | `create_all_tag_collection_tags` | `false` | |
| `TPDB_COLLECTION_SITE_PREFIX` | `collection_site_prefix` | — | Also `_PARENT_` and `_NETWORK_` |
| `TPDB_SAVE_TO_COLLECTION` | `save_to_collection` | `false` | Marks scenes collected on ThePornDB |

A bad format string in `TPDB_CUSTOM_TITLE` falls back to the plain title and
logs why, rather than failing the item.

## Caching

| Variable | Default | What it does |
|---|---|---|
| `TPDB_CACHE_TTL` | `3600` | Record lookups. Also the kill switch: `0` disables every tier |
| `TPDB_SEARCH_CACHE_TTL` | `600` | Search results |
| `TPDB_SITE_CACHE_TTL` | `604800` | Site, parent and network records |
| `TPDB_NEGATIVE_CACHE_TTL` | `300` | How long a known-absent record is remembered |
| `TPDB_CACHE_MAX_ENTRIES` | `1000` | Total budget, split across the tiers |
| `TPDB_CACHE_SEARCH_ENTRIES` | `0` | Per-tier override; `0` means derive from the total |
| `TPDB_CACHE_RECORD_ENTRIES` | `0` | |
| `TPDB_CACHE_SITE_ENTRIES` | `0` | |
| `TPDB_CACHE_NEGATIVE_ENTRIES` | `0` | |

**Four tiers with separate budgets, not one pool.** This is the one place
where a scene library needs something the TheTVDB and TVmaze providers do not,
and it is worth understanding before you tune it.

A scene library's traffic is two populations pulling in opposite directions:

| Population | Volume | Reuse |
|---|---|---|
| `parse` queries and scene records | one key per **file**, thousands | none across files |
| `/sites/{id}` records | a few dozen | **every scene in that site** |

The site records are the only entries with real cross-file value — they are
what the site, parent and network collections are built from. In a single
pool, a library scan's one-shot keys evict them continuously, and adding
negative caching makes it worse, because every unmatchable filename becomes
another key competing for the same slots.

So each tier evicts only within itself. A scan of ten thousand scenes can
churn the search tier as hard as it likes without touching the sites.
Negative entries have their own budget too, so a remembered miss can never
displace a positive.

The defaults split `TPDB_CACHE_MAX_ENTRIES` as search 30%, record 30%, site
20%, negative 20%, with a floor of 32 per tier. `/health` reports each tier's
occupancy against its budget.

**Misses are cached too.** Plex retries a failed lookup hard, and without a
negative entry each retry is a fresh upstream call for a record already known
to be missing. Measured: eight lookups of a missing record cost **one**
upstream call.

Transport failures and 5xx are deliberately **not** cached as negative — a
blip must not make a scene look absent for the next five minutes.

## Site walking (the `/tv` provider)

| Variable | Default | What it does |
|---|---|---|
| `TPDB_SITE_PAGE_SIZE` | `100` | Upstream maximum; higher returns empty |
| `TPDB_MAX_SITE_PAGES` | `60` | 6,000 scenes per site |
| `TPDB_SITE_FETCH_WORKERS` | `8` | Concurrent page fetches |

`?per_page=200` returns an empty body rather than an error, so 100 is a hard
upstream ceiling rather than a conservative choice.

If any page of a site walk goes unanswered the whole walk fails with a 503
rather than returning a short list. A truncated season is as misleading to
Plex as an empty one.

## Service

| Variable | Bundle preference | Default | What it does |
|---|---|---|---|
| `TPDB_API_BASE` | — | `https://api.theporndb.net` | Upstream base URL |
| `TPDB_TIMEOUT` | — | `30` | Per-request timeout, seconds |
| `TPDB_RETRIES` | — | `3` | Attempts on transport failure or 5xx |
| `TPDB_LOG_LEVEL` | `logging_level` | `INFO` | `DEBUG` logs every hint Plex sends |

`DEBUG` is what you want for a matching problem and far too noisy for anything
else. Credentials are never logged at any level.

## A note on numeric settings

These are read at import. A non-numeric value falls back to the default and
says so on stderr, rather than killing the container with a bare `ValueError`
naming no variable:

```
TPDB_TIMEOUT='notanumber' is not a number; using 30
```

---

See also: [Endpoints](Endpoints) ·
[Troubleshooting](Troubleshooting) ·
[Plex Provider API Notes](Plex-Provider-API-Notes)
