# Troubleshooting

## Nothing matches, and a rescan doesn't help

**A metadata refresh never re-matches.** This is the single most common cause
of "it still doesn't work" after a fix. When Plex fails to match an item it
stores a `local://` stub, and that stub is permanent — refreshing metadata on
it will never ask the provider again.

Only two things create a new binding:

1. A **fresh scan of a file Plex has not seen before**.
2. A manual **Fix Match** on the item.

So after changing provider behaviour: Fix Match one item to confirm the change
works, then recreate the library to re-bind the rest. Refreshing the whole
library accomplishes nothing.

## The agent isn't in the library's dropdown

The agent list is cached by the Plex client. Hard-refresh Plex Web
(`Ctrl+Shift+R`).

The server is the source of truth — this lists what is actually registered:

```bash
curl -s 'http://your-plex:32400/system/agents?mediaType=1' | grep -i custom
```

If your identifier appears there, the agent exists and the dropdown is stale.
If it doesn't, re-add the provider under **Settings → Metadata Agents**.

## The library silently went back to Plex Movie

Plex reverts a library to its built-in agent when the primary provider keeps
returning no results. Check the Plex log for:

```
Primary provider tv.plex.agents.custom.… failed to return a result for item ID …, skipping item
```

Then check what the provider actually received and answered:

```bash
docker logs tpdb-provider | tail -50
```

A response of exactly **123 bytes** is an empty container — the provider
answered "no matches". Set `TPDB_LOG_LEVEL=DEBUG` and restart to log the hints
Plex sent, which shows whether the filename arrived at all.

## `failed to parse JSON response: 'object expected' at 1:NN`

A nested container was emitted as an array instead of an object. Plex rejects
the *whole* response, so the item gets nothing. `NN` is the byte offset of the
offending `[` — count to that column in the response body to find the key.
See [Plex Provider API Notes](Plex-Provider-API-Notes).

## Every lookup returns empty

Check the upstream contract first — this makes a real API call and reports
which fields are present, missing or empty:

```bash
curl -s 'http://your-server:8080/scenes/selftest?q=some+title'
```

If that fails, the problem is the token or TPDB itself, not matching.

If `selftest` is fine but lookups aren't, confirm `TPDB_OSHASH_ENABLE` is off.
Plex puts its own hash in every match request, and TPDB fails the entire call
with `422 The hash must be valid hash.` for anything that isn't 16 hex digits.

## A whole site is missing most of its scenes

Raise `TPDB_MAX_SITE_PAGES`. The default of 60 covers 6000 scenes per site at
`TPDB_SITE_PAGE_SIZE=100`. Do not raise the page size above 100 — TPDB returns
an empty body for larger values.

## Episodes land in `[Unknown Season]`

Plex's TV scanner could not parse a season or episode from the filename, so
there is nothing for the provider to bind to. This is a scanner limitation, not
a provider one, and Plex has stated there is no plan to let providers hook the
scanner. See [TV Provider and Renaming](TV-Provider-and-Renaming), or switch
the library to `/scenes`, which matches on filename alone.

## Checking the provider is alive

```bash
curl -s http://your-server:8080/health
curl -s http://your-server:8080/scenes      # should return a MediaProvider document
docker inspect --format '{{.State.Health.Status}}' tpdb-provider
```
