# Changelog

> **Versioning:** `<upstream>-custom.<N>[.<R>]` — `N` tracks unmerged custom features/fixes (`0` = none). Optional `.R` tracks non-feature rebuilds (e.g., Alpine package bumps or Edge cherry-picks).
>
> **Active custom changes:**
> - [PR #544](https://github.com/hassio-addons/app-grocy/pull/544) — Implement native Home Assistant Ingress authentication
>
> **Active cherry-picks (cleared on next Stable sync):**
> - [`03363ed`](https://github.com/hassio-addons/app-grocy/commit/03363edea770a0fbcaa49c0dc32ecb67ac17c2ea) — Update alpine_3_24/nginx to v1.30.9-r0
> - [`8c4d6f9`](https://github.com/hassio-addons/app-grocy/commit/8c4d6f919ab56d70965a01e419188123bd11b355) — Update alpine_3_24/nodejs to v24.24.0-r0

## 0.26.5-custom.1.1 (2026-12-17)

- **Build:** Pin `sqlite-libs` to `3.55.0-r0` from Alpine Edge to work around the SQLite `3.54.1` nested-view regression ([`grocy/grocy#3010`](https://github.com/grocy/grocy/issues/3010)).

## 0.26.5-custom.1 (2026-12-17)

- **Custom:** Implement native Home Assistant Ingress authentication ([PR #544](https://github.com/hassio-addons/app-grocy/pull/544)).

## 0.26.5-custom.0 (2026-12-17)

- **Upstream:** Initial custom release based on [v0.26.5](https://github.com/hassio-addons/app-grocy/releases/tag/v0.26.5).
- **Cherry-pick:** Update `nginx` to `v1.30.9-r0` ([`03363ed`](https://github.com/hassio-addons/app-grocy/commit/03363edea770a0fbcaa49c0dc32ecb67ac17c2ea)).
- **Cherry-pick:** Update `nodejs` to `v24.24.0-r0` ([`8c4d6f9`](https://github.com/hassio-addons/app-grocy/commit/8c4d6f919ab56d70965a01e419188123bd11b355)).