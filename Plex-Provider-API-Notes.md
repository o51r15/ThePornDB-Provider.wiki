# Notes on Plex's Provider API

Undocumented behaviour that cost real debugging time, recorded so the next person doesn't repeat it:

- **Paging arrives as query parameters** on GETs (`?X-Plex-Container-Start=…`), not only as headers. Reading headers alone makes every page return the same slice, and Plex will happily walk offsets 0→580 receiving identical bodies.
- **Nested containers must be objects**, never arrays — `{"size": n, "Metadata": [...]}`. This bit twice, on `Children` and again on `Extras`. An array fails the *entire* response with `failed to parse JSON response: 'object expected' at 1:NN`, where `NN` is the byte offset of the offending `[` — count to that column to find which key is wrong.
- **Hint keys are not consistent.** The same field arrives as `title` or `name`, `filename` or `file`, depending on library type. Reading one spelling only makes every lookup answer with an empty container, and Plex logs `Primary provider … failed to return a result, skipping item` and silently reverts the library to its built-in agent.
- **Plex never sends a `type: 4` episode match.** It matches the show, then the season with `includeChildren=1`, and binds files to the children in that response. A season returned without its episodes binds nothing.
- **Its scanner falls back to season 1** when it can't parse a season from the filename, so the provider recovers the year from any date it can find in the name.
- **A provider cannot influence scanning at all.** Plex, on the new API: "There is no plan currently for hooking into the scanner like the old Python plug-ins did." Whatever season and episode the scanner assigns is what a provider has to bind against — which is the entire reason `/tv` needs renamed files and `/scenes` does not.
- **A refresh never re-matches.** `local://` stubs are permanent until a fresh scan or a manual Fix Match.

---

Sources for Plex's stated direction:
[Custom Metadata Providers announcement](https://forums.plex.tv/t/announcement-custom-metadata-providers/934384) ·
[Metadata Agents](https://support.plex.tv/articles/200241558-agents/) ·
[developer.plex.tv/pms](https://developer.plex.tv/pms/index.html)
