# Configuration

Everything is environment variables — the provider API has no Plex-side preferences pane, so the bundle's `DefaultPrefs.json` moved to `.env`.

| Variable | Bundle preference | Default | Description |
|---|---|---|---|
| `TPDB_API_KEY` | `personal_api_key` | — | **Required.** Token from your theporndb.net account settings |
| `TPDB_API_BASE` | — | `https://api.theporndb.net` | Upstream base URL |
| `TPDB_TIMEOUT` | — | `30` | Upstream request timeout, seconds |
| `TPDB_RETRIES` | — | `3` | Upstream retry attempts |
| `TPDB_CACHE_TTL` | — | `3600` | Response cache lifetime, seconds; `0` disables |
| `TPDB_IDENTIFIER` | — | `tv.plex.agents.custom.theporndb.scenes` | Must start with `tv.plex.agents.custom.` |
| `TPDB_TITLE` | — | `ThePornDB Scenes` | Name Plex shows for the provider |
| `TPDB_MOVIES_ENABLE` | — | `true` | Serve `/movies` |
| `TPDB_MOVIES_IDENTIFIER` | — | `…theporndb.movies` | |
| `TPDB_MOVIES_TITLE` | — | `ThePornDB Movies` | |
| `TPDB_JAV_ENABLE` | — | `false` | Serve `/jav` |
| `TPDB_JAV_IDENTIFIER` | — | `…theporndb.jav` | |
| `TPDB_JAV_TITLE` | — | `ThePornDB JAV` | |
| `TPDB_TV_IDENTIFIER` | — | `…theporndb.tv` | |
| `TPDB_TV_TITLE` | — | `ThePornDB Scenes (TV)` | |
| `TPDB_MATCH_BY_FILENAME` | `match_by_filepath_enable` | `true` | Use the filename rather than Plex's cleaned title |
| `TPDB_STRIP_PATH` | `filepath_strip_path_enable` | `true` | Search the basename, not the full path |
| `TPDB_CLEANUP_ENABLE` | `filepath_cleanup_enable` | `false` | Apply the cleanup regexes below |
| `TPDB_CLEANUP_REGEX` | `filepath_cleanup` | — | Comma-separated regexes stripped before searching |
| `TPDB_CLEANUP_REPLACE` | `filepath_replace` | — | Replacement for the above |
| `TPDB_SCORE_METHOD` | `score_method` | `default` | `default` or `custom` |
| `TPDB_CUSTOM_SCORE` | `custom_score` | `{site} {date} {title}` | Levenshtein target when `custom` |
| `TPDB_MAX_RESULTS` | — | `20` | Matches returned per request |
| `TPDB_MAX_PAGE_SIZE` | — | `500` | Ceiling on a client-requested page size |
| `TPDB_OSHASH_ENABLE` | `oshash_matching_enable` | `false` | Leave off — see below |
| `TPDB_CUSTOM_TITLE_ENABLE` | `custom_title_enable` | `false` | Rewrite item titles |
| `TPDB_CUSTOM_TITLE` | `custom_title` | `{actors} - {title} [{studio}/{series}]` | |
| `TPDB_CONTENT_RATING` | — | `XXX` | |
| `TPDB_COLLECTIONS_FROM_SITE` | `collections_from_site` | `true` | |
| `TPDB_COLLECTIONS_FROM_PARENTS` | `collections_from_parents` | `true` | |
| `TPDB_COLLECTIONS_FROM_NETWORKS` | `collections_from_networks` | `true` | |
| `TPDB_COLLECTIONS_FROM_TAGS` | `create_all_tag_collection_tags` | `false` | |
| `TPDB_COLLECTION_SITE_PREFIX` | `collection_site_prefix` | — | Also `_PARENT_` and `_NETWORK_` |
| `TPDB_SAVE_TO_COLLECTION` | `save_to_collection` | `false` | Marks scenes collected on TPDB |
| `TPDB_SITE_PAGE_SIZE` | — | `100` | Upstream max is 100; higher returns empty |
| `TPDB_MAX_SITE_PAGES` | — | `60` | 6000 scenes per site |
| `TPDB_SITE_FETCH_WORKERS` | — | `8` | Concurrent page fetches |
| `TPDB_LOG_LEVEL` | `logging_level` | `INFO` | `DEBUG` logs the hints Plex sends |

### About `TPDB_OSHASH_ENABLE`

Leave it off unless your files genuinely carry OpenSubtitles hashes. Plex puts its **own** hash in every match request, and TPDB rejects any `hash` that isn't 16 hex digits by failing the entire call:

```
422 {"message":"The hash must be valid hash.","errors":{"hash":["The hash must be valid hash."]}}
```

Forwarding it blindly returned empty results for every file in the library. The provider now only sends a hash matching `^[0-9a-fA-F]{16}$`, and only when this is enabled.

---

See also: [Troubleshooting](https://github.com/o51r15/ThePornDB-Provider/wiki/Troubleshooting) ·
[Plex Provider API Notes](https://github.com/o51r15/ThePornDB-Provider/wiki/Plex-Provider-API-Notes)
