# Endpoints

Each provider path (`/scenes`, `/movies`, `/jav`, `/tv`) exposes the same shape.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/{provider}` | Provider manifest |
| `POST` | `/{provider}/library/metadata/matches` | Match feature |
| `GET` | `/{provider}/library/metadata/{ratingKey}` | Metadata — `?includeChildren=1` embeds children |
| `GET` | `/{provider}/library/metadata/{ratingKey}/children` | Seasons of a show, or episodes of a season |
| `GET` | `/{provider}/library/metadata/{ratingKey}/grandchildren` | Every episode of a show |
| `GET` | `/{provider}/library/metadata/{ratingKey}/images` | Artwork |
| `GET` | `/{provider}/library/metadata/{ratingKey}/extras` | Trailers |
| `GET` | `/{provider}/selftest?q=<title>` | Validates the live upstream contract |
| `GET` | `/health` | Liveness |

GUIDs follow `<identifier>://<type>/<ratingKey>`. TV rating keys are prefixed `show-<siteId>`, `season-<siteId>-<year>`, `ep-<sceneUuid>`.
