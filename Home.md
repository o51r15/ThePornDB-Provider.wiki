# tpdb-provider

Plex metadata provider for ThePornDB — scenes, movies and JAV, identified from
your filenames. Successor to ThePornDB.bundle for PMS 1.43+.

The [README](https://github.com/o51r15/ThePornDB-Provider) covers installation
and the Plex-side setup. These pages hold the long-form reference.

## Reference

- **[Configuration](Configuration)** — every environment variable, with the
  bundle preference it replaces, and why `TPDB_OSHASH_ENABLE` should stay off.
- **[Endpoints](Endpoints)** — the HTTP surface each provider path exposes.
- **[TV Provider and Renaming](TV-Provider-and-Renaming)** — why `/tv` needs
  renamed files, what Plex's scanner does to each filename form, and how to use
  the bulk renamer.
- **[Plex Provider API Notes](Plex-Provider-API-Notes)** — undocumented
  behaviour of Plex's provider API, each entry recorded from a failure it
  caused.
- **[Troubleshooting](Troubleshooting)** — start here when nothing matches.

## The short version

| If you want | Use | Renaming needed |
|---|---|---|
| Site scenes as individual items | `/scenes` | No |
| Full-length movie releases | `/movies` | No |
| JAV releases | `/jav` (enable it) | No |
| Sites as shows, scenes as episodes | `/tv` | **Yes** |

`/scenes` is the drop-in replacement for the old Scenes bundle. If you are
migrating and want what you had, that is the one.
