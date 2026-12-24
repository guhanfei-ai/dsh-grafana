# Changelog

All notable changes to this project are documented here. Release-specific notes are also published on GitHub Releases.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Up to and including `0.11.0` the entries accumulated under a single `[Unreleased]` heading; they have been retro-fitted into per-release sections using the release tags as the attribution evidence, and their wording is unchanged. Entries released from `0.17.2` through `0.18.8` had accumulated the same way and were moved into per-release sections on 2026-12-24 by the same method (the first release tag whose changelog lists an entry); the section previously headed `0.18.4` shipped as `0.18.5` and now carries that number.

## [Unreleased]

### Changed

- Widen the `@deepseek-ai/dsh-tools` peer range to `>=0.2.0-rc.1 <0.5.0-0` so DSH 0.4.x installs it. DSH checks every `@deepseek-ai/dsh-*` peer against its own version and blocks plugins outside the range; with the previous `<0.4.0-0` bound, DSH 0.4.0-alpha.1 already rejects the plugin. The host entry was loaded with the host's own tool runtime on DSH 0.3.0-rc.4 and 0.4.0-alpha.1 and registers the same 22 tools on each. Of the three settings-card slots, the oldest fallback `settings.plugin.item` no longer exists in 0.4.0-alpha.1; 0.4 hosts expose `settings.section`, which the card prefers, so the card still appears. No code changes.
- Dependabot no longer proposes `js-yaml` 5 or later. v5 drops `<<` merge keys from the default loader and throws on empty input, and the importer regression test failed on 5.5.0, 5.6.0 and 5.6.1 (#8, #12, #14). Remove the ignore rule when the importer is migrated to v5.

## [0.18.8] - 2026-12-15

### Changed

- Widen the `@deepseek-ai/dsh-tools` peer range to `>=0.2.0-rc.1 <0.4.0-0` so DSH 0.3.x installs it while 0.2.x hosts keep working. 0.1.x hosts are no longer declared; they should stay on an earlier release. The host entry was loaded against DSH 0.2.0-rc.1, 0.2.2-rc.5 and 0.3.0-rc.2 and registers the same 22 tools on each. No code changes.

## [0.18.7] - 2026-12-04

### Changed

- Development dependencies move to `dsh-tools@0.2.2-rc.5` — the `next` dist-tag line: npm's stale `latest` tag still points at `0.0.1-rc.1`, and `0.2.3-alpha.3` sits outside the declared peer range, so the `0.2.2` rc line is the newest version the plugin can develop against. The lockfile is regenerated accordingly: `@deepseek-ai/cordis` moves to `4.1.0` under dsh-tools' new `~4.1.0` peer, and `@deepseek-ai/schemastery` resolves to `3.19.0`, still inside the unchanged `^3.18.1` range. The CI baseline matrix follows the new development pin across Node 20/22/24 while keeping `0.2.0-rc.2` as the isolated regression job, and both READMEs' requirement cells and development sections now state the actual baselines.
- Re-evaluated `js-yaml` (now at `5.5.0`) against the importer: v5 makes `load()` throw on empty input where v4 returned `undefined`, drops `!!merge` from the default loader schema, and is a TypeScript rewrite with a renamed export surface, while the importer's regression tests pin v4 behavior for empty files, `<<` merge keys and the `YAMLException` error name. The optional dependency therefore stays on `^4.1.0` for another cycle; the lockfile already resolves the `4.x` latest (`4.3.2`), so no range or lockfile change was needed.
- Both READMEs add a Security & Privacy section stating only code-verified facts: tokens live solely in the local DSH credential store behind per-source write-only references and are only resolved to authenticate requests or to report configured status, never entering the settings document, the settings UI or tool output; every outbound request — dashboard reads, datasource queries, alert reads, dashboard writes — targets a user-configured source base URL and the plugin has no other kind of outbound connection (no telemetry, analytics, crash reporting or third-party endpoints); dashboard JSON still goes to the configured model provider as tool context; writes keep the approval, trusted-snapshot, version-check and source-binding chain.

## [0.18.6] - 2026-11-16

### Added

- Add incremental dashboard writes: `grafana_patch` applies bounded RFC 6902 operations, while `grafana_upsert_panel` and `grafana_variable_upsert` edit one panel or template variable without resending the whole model. All three use the trusted-snapshot, version-check, approval and source-binding chain.
- Add `dashboardFile` to `grafana_push` and the read-only `grafana_diff_dashboard`: complete dashboard JSON can be read from a file confined to the session working directory, with content changes after approval refused.
- Add `grafana_version_list` and `grafana_restore_version` for reviewed version-history inspection and rollback, `grafana_verify_panel` for explicit rows/cell/sum assertions, and `grafana_audit_time` for heuristic timezone and SQL time-column review.

### Fixed

- `grafana_alerts` now queries the built-in Alertmanager and every configured Alertmanager data source, labels the source on aggregated rows, deduplicates forwarded alerts by fingerprint and state, and discloses discovery or per-source failures. An empty result no longer implies that uncovered external Alertmanagers have no alerts.

## [0.18.5] - 2026-11-11

### Fixed

- Both dashboard write tools honor the calling session's live, explicit `danger-full-access` policy by skipping only this plugin's extra confirmation, matching the mindmap pattern. Upstream decisions, plugin read-only mode, target-source binding, and write-time checks remain unchanged. Without that exemption, a known disabled-approval policy now reports an automatic policy denial instead of entering the host path that labels it a user rejection; unknown capabilities retain native fail-closed approval. Cancellation remains cancellation, including when it happens while another gate is pending.
- Synchronize the lockfile's root version and peer-range metadata with the package manifest, without changing resolved dependencies.

### Added

- A dependency-free write-approval adapter and a copyable integration recipe for other plugins, with 37 regression cases covering permission transitions, session isolation, optional capabilities, target binding, cancellation, and retained write validation. The complete automated suite passes 476 tests; real Grafana acceptance remains separate.

## [0.18.3] - 2026-10-31

### Changed

- The `dsh-tools` peer range explicitly includes `0.2.2` prereleases: a `|| ^0.2.2-alpha.0` branch is appended so the range covers the `[0,2,2]` tuple under node-semver's prerelease matching rules. This is an advance ahead of the `0.2.2` stable release; the `0.2.2` API surface was not yet validated at that point and development dependencies stayed on `dsh-tools@0.2.1-rc.2`.

## [0.18.2] - 2026-10-20

### Changed

- The `dsh-tools` peer range explicitly includes `0.2.1` prereleases, and development dependencies develop against `dsh-tools@0.2.1-rc.2`; the `0.2.1` API surface matches `0.2.0`, so no plugin code changes were needed. CI baselines install `0.2.1-rc.2` across three Node versions and keep `0.2.0-rc.2` as an isolated regression job, scanning an actual package archive instead of relying only on a packaging dry run. These checks do not certify Desktop, browser or real Grafana behavior.

## [0.18.1] - 2026-10-14

### Fixed

- Prevent cross-profile credential loss: the settings client retains old and possibly written credentials on rotation, source removal and failed or unconfirmed saves. Profile-local settings cannot prove a shared credential is globally unused, so automatic cleanup and its retry action are disabled until the host supplies coordinated reference checks. Retention is explained in the UI; it may leave unused credentials and does not revoke Grafana access.
- Credential status reads distinguish configured, confirmed missing and unknown. Missing facades, malformed status replies and provider failures no longer masquerade as missing credentials; the page offers Reload and `grafana_sources` reports `token=unknown` without leaking provider errors. Draft merging uses the persisted source baseline rather than token presence, preventing missing/unknown saved sources from being resurrected after removal elsewhere.

## [0.18.0] - 2026-10-13

### Changed

- Grafana settings move to an independent left-navigation section after Built-in plugins on hosts exposing declaration inspection and a root/list `settings.section`. The existing configuration card opens expanded there, without changing source identities, credentials or configuration writes. A declaration-lifetime controller selects one supported entry (section, plugin tab, then legacy embedded card), handles late load, same-tick redeclaration and unload races, and removes the duplicate plugin tab on supported hosts. Hosts without declaration inspection keep the original compatibility registrations. Client tests cover entry selection, lifecycle cleanup, default expansion, locales and unchanged write behavior; real browser layout remains a separate acceptance step.

## [0.17.3] - 2026-10-09

### Fixed

- The Grafana settings page defaults to Simplified Chinese in both web and desktop clients, including the first render and missing, unsupported or unreadable locale preferences. Browser and Electron language detection no longer changes the default; explicit DSH English selections remain supported.

## [0.17.2] - 2026-10-09

### Changed

- Keep `js-yaml` on v4 for this maintenance cycle: v5 changes the default loader schema, merge-key support and empty-input behavior. Regression tests preserve v4 configuration imports, including quoted Unicode and aliases with merge keys.
- Clarify the settings tab on newer hosts, version-specific migration guidance, dependency-resolution semantics and manual acceptance requirements in both READMEs and the integration record.

### Fixed

- Imported settings use the restricted parser only when the optional `js-yaml` package itself is absent. Invalid YAML, missing transitive dependencies and module initialization failures stop the migration without settings writes or credential cleanup. The restricted parser also rejects duplicate fields and invalid read-only booleans.

## [0.17.1] - 2026-09-30

### Fixed

- Startup migration resolves the pre-upgrade settings file through `DSH_HOME` or the platform home, restores imported multi-source configuration before considering legacy single-source credentials, and repairs an invalid imported default-source reference. Each migration step emits a bounded, redacted diagnostic without logging URLs, credential references, tokens, or source names.
- Added repository-text and pre-publish archive checks for unexpected infrastructure identifiers. The optional `js-yaml` dependency makes the full YAML importer explicit; the restricted fallback remains available when it is absent. The READMEs now describe the `0.2.0-rc.2` compatibility baseline.

## [0.17.0] - 2026-09-30

### Added

- Compatibility with DeepSeek Harness `0.2.0` prereleases: the `@deepseek-ai/dsh-tools` peer range now includes `^0.2.0-alpha.0`, and development uses `dsh-tools@0.2.0-rc.2`. The host now skips plugins with incompatible peers rather than loading them with a warning; the previous range did not match the `[0,2,0]` prerelease tuple.
- Compatibility with DeepSeek Harness `0.1.7` prereleases: the `@deepseek-ai/dsh-tools` peer range is now `^0.1.0-rc.6 || ^0.1.1-rc.0 || ^0.1.2-alpha.0 || ^0.1.3-alpha.0 || ^0.1.5-alpha.0 || ^0.1.7-alpha.0`, and devDependencies develop against `dsh-tools@0.1.7-rc.2`. Under node-semver's prerelease matching rules, `0.1.7-rc.2` requires a comparator carrying the `[0,1,7]` tuple, which the previous range did not cover — installing this plugin into a host carrying dsh-tools `0.1.7-rc.2` was blocked with npm ERESOLVE.

### Changed

- **Settings card slot migration (breaking UI change on 0.1.7+ hosts):** the `settings.plugin.item` keyed slot was removed from the upstream slot catalog in `0.1.7` and replaced by `settings.plugins.tab` (a root-scope tab in the Plugins settings section). The card now injects both slots for dual-generation compatibility: on `0.1.5` and earlier hosts the legacy keyed slot renders the card as before; on `0.1.7+` hosts the new tab slot renders it as a full-page tab with `id: "grafana"`, `order: 100`, `label: "Grafana"`. The slots system does not warn on unknown keys, so without the new injection the card would silently disappear from the settings UI on `0.1.7` hosts with no console trace. The `GrafanaCard` component itself is unchanged — it receives the same `grafanaCard` face props through both slots. Users on `0.1.7` will see the Grafana configuration as a dedicated tab rather than an embedded card in the settings page.

### Fixed

- **Settings service migration on `0.1.7+` hosts:** `settings.register` was removed upstream, so the old call stopped startup migration before it could run. The loader discovers the plugin's flat `Config` export; the host now reads the live `grafana` section through `settings.describe()` and writes each migration step through `settings.update()` with a revision check. Migration payloads are validated before writing, and the startup URL move, legacy-source materialization, and `.imported` recovery run again without the removed method. Older hosts with `register` retain their existing registration path. Host-side test doubles use the real `describe/update` method surface rather than providing the removed method.
- **Settings volatile compatibility with DeepSeek Harness `0.1.7`:** the `0.1.7` settings storage architecture introduced a volatile field gate — schema fields without `.volatile()` metadata are invisible to `settings.describe` at runtime and rejected by `settings.update`/`settings.mutate`, and the legacy `settings.yaml` import (`importLegacyDocument`) silently fails for plugin entries that lack volatile fields. All Config schema fields (`sources`, `defaultSource`, `baseUrl`, `tokenRef`, `allowInsecureHttp`, `readOnly`) are now marked `.volatile()`, restoring runtime read/write access on `0.1.7` hosts. The plugin's `activeConfig` and `validateConfig` unwrap volatile references (cosmokit's `Volatile<T>` wrapper, detected via `Symbol.for('cosmokit.volatile.write')`) transparently, so all existing code continues to receive plain values. On older hosts (`0.1.5` and earlier) the volatile metadata is ignored — values remain ordinary objects, and `unwrapVolatile` passes them through unchanged.
- **Legacy `.imported` file migration for `0.1.7`:** when the host upgrades to `0.1.7`, `~/.dsh/settings.yaml` is renamed to `settings.yaml.imported` and its contents are migrated to the profile layer (`cordis.patch.yml`). However, the host's `importLegacyDocument` runs only once and requires volatile fields — prior to the volatile fix above, the grafana section was silently skipped, leaving configured sources stranded in the `.imported` file. The plugin now self-checks on startup: if settings has no sources and no legacy `baseUrl`, it reads `~/.dsh/settings.yaml.imported`, extracts the grafana section (via `js-yaml` when available, falling back to a built-in simple parser), validates the sources, and writes them to the new settings storage in one transaction. The `.imported` file is never deleted (it is host-managed). This migration is idempotent and fails silently — if it cannot read or parse the file, the plugin starts normally with whatever the settings service provides.
- **Migration follow-up (volatile fix verification feedback):** the three startup migration steps (credential URL migration, sources materialization, `.imported` file recovery) now run in independent `try/catch` blocks — previously a shared catch swallowed errors from step 1 on `0.1.7` hosts where the credential service behaves differently from mocks, silently skipping the `.imported` recovery in step 3. Additionally, the fallback parser `parseGrafanaSectionSimple` (used when `js-yaml` is unavailable) no longer leaks source array-item fields into the top-level grafana section: the inner `while` loop that consumes `sources:` array entries now advances the outer `for` loop index past them, preventing array-item `baseUrl` values from overwriting the top-level `baseUrl`.
- `grafana_compare` in `range` mode no longer fails the whole call when a source returns a numeric table frame with no time axis. Such a frame can only be summarized as a single value, while the compact comparison row renders first/last/min/max/avg — reading the absent fields threw a `TypeError` and lost the other sources' results. Comparability is now judged per mode: `range` requires a series with complete range stats, and anything else (table, log, or empty result) is listed in the per-source breakdown with the reason direct comparison is unavailable. Non-finite stats reaching the renderer are printed as `n/a` rather than crashing or showing `NaN`.
- `grafana_metric`, `grafana_trend` and `grafana_compare` reject a zero-length `range` window (`from` equal to `to`) instead of deriving `intervalMs: 0` and sending it upstream, where it can only produce a 400 or a meaningless single-bucket result that the header line would then disclose as a valid `step=0ms`. `instant` mode still evaluates at a single instant, where `from === to` is the normal shape.
- READMEs and the `grafana_compare` tool description state the current summary gate ("every requested source succeeded and returned one comparable scalar") instead of the older "all successful sources" wording.

### Security

- Dashboard URLs returned by `grafana_push` and `grafana_clone` are confined to root-relative paths or absolute HTTP(S) URLs that share the configured origin and carry no userinfo. Previously any other form — `javascript:`, `data:`, `ftp:`, a `user:password@` URL, a non-root-relative path — was passed through verbatim, so untrusted upstream text could become a clickable link or leak embedded credentials; such values are now omitted with a warning line.

## [0.14.1] - 2026-09-17

### Added

- The settings card gains a read-only / read-write toggle at the top of the card. Toggling writes the plugin-level `readOnly` setting through a single-field settings mutation that leaves `sources` and `defaultSource` untouched, and shows direction-specific feedback: entering read-only mode is confirmed as active immediately, while returning to read-write explains that restarting DSH (or reloading the plugin) is required to re-register the write tools when the plugin was loaded in read-only mode.

### Fixed

- Dashboard expression queries keep references within their own panel, including batched requests and per-panel fallback. Math, reduce, resample, threshold and condition references are rewritten according to their syntax; hidden dependencies are included transitively, and queries with missing or invalid dependencies are skipped with an explanation.

## [0.14.0] - 2026-09-17

### Added

- `grafana_compare`, a read-only tool that runs the same Prometheus query across 2-10 configured Grafana sources concurrently and returns a compact side-by-side comparison. The datasource argument is interpreted as a display name or uid and resolved independently per source — two Grafana instances with different UIDs for the same logical datasource still line up. Each source is treated independently: a timeout, 4xx, or upstream query error on one source never drops the others, and every error is sanitized and bounded (no credentials, no upstream paths). When every successful source returns a single numeric value, the output ends with a small numeric summary (highest / lowest / average / max-min ratio); when any source returns multiple series, fails, or returns no data, the summary is omitted and each source is listed with its per-series breakdown or sanitized status instead, so a high-cardinality query cannot be misread as a direct scalar comparison. Read-only; records no write snapshot and triggers no approval. The tool shares a `runBareMetricQuery` primitive with `grafana_metric` — a small, safe extraction that keeps both tools' request shape, datasource resolution, whitelist and error translation in lockstep.
- Read-only mode: the `readOnly` configuration option keeps `grafana_push` and `grafana_clone` out of the tool registry entirely, and the approval gate still denies them if the mode is enabled after startup.
- `grafana_alerts` gains a rule evaluation-state section (`ruleStates: true`, filtered by `ruleState`) backed by the Prometheus-compatible rules API: `rule-state` lines report `inactive`/`pending`/`firing`/`recording`/`unknown` per rule with its folder, evaluation group, and live alert count — answering "which rules are waiting to fire", which the Alertmanager instance view cannot.
- `grafana_datasources` and the rule sections of `grafana_alerts` are paged (`page`/`limit`, and `rulesPage` respectively); a disclosure line reports the page position, the total, and the exact argument for the next page.
- Range results disclose their precision: `grafana_metric` and `grafana_trend` report the actual sampling step (`step=`) on the header line and the returned point count per series (`points=`) alongside the bucket count.
- Read-only tools without shared write state (`grafana_panel_query`, `grafana_datasources`, `grafana_metric`, `grafana_trend`, `grafana_alerts`, `grafana_search`, `grafana_status`, `grafana_sources`) declare themselves concurrency-safe for parallel dispatch, and every tool presents a native call card via `presentCall`.
- Browser dashboard URLs carrying `var-*` parameters are honored as variable overrides, between explicit `variables` and the dashboard's saved values.

### Fixed

- Wide frames no longer drop every numeric column past the first: each numeric field gets its own summary line with its field name, in panel query, metric, and trend outputs alike.
- Alert-rule/dashboard matching now reads the standard `__dashboardUid__` annotation (and its legacy spelling, plus `data[].model` fields) instead of substring-matching the serialized query text, which misattributed rules whose query text happened to contain a dashboard uid.
- Trend verdicts bucket by time interval rather than sample count, keep measurement gaps as empty buckets, and report `n/a (insufficient coverage)` instead of a fabricated direction when the data covers too little of the range.
- `grafana_metric` in instant mode evaluates at `to` without rejecting it against the default `from=now-1h`, so querying a moment yesterday works; reversed ranges are still rejected in range mode.
- Loki trend queries are sent with `queryType: "range"` instead of inheriting a conflicting `queryType: "instant"` from the saved panel target.
- The HTTP security note in the READMEs matches the implementation (plain HTTP allowed by default, configurable), and the `grafana_search` truncation hint no longer points at a non-existent `limit` argument.
- `grafana_alerts` recognises Alertmanager v2 `active` alerts as `firing`, so the default filter includes normally firing alerts while preserving silence and inhibition handling.
- Settings writes use the last available configuration revision to reject stale-page overwrites. Failed or malformed reads keep the card read-only until a valid reload; unsupported hosts show upgrade guidance, and failed post-save reads report a synchronization error.
- Every token change on a saved source uses a unique staged credential reference. The settings write switches the URL and reference together; definite rejections allow cleanup, while lost or malformed replies preserve credentials whose activation cannot be ruled out. Rotation, removal and cleanup retries retain references still in use or whose reference state cannot be confirmed.
- Successfully saved token drafts are cleared, including drafts with surrounding whitespace, while edits made during the save and other cards' unsaved drafts are preserved.
- Legacy single-source migration preserves custom credential references.
- Template variables selected as All expand to their configured options or custom All value. Custom All values retain their intended formatting, and explicit variable overrides can recover an otherwise unresolvable saved selection.
- Log-frame summaries select the message column instead of reporting a timestamp as the last log line.
- Dashboard save and clone links resolve correctly on Grafana deployments served from a sub-path.
- HTTP 200 responses must contain valid JSON; dashboard saves require a confirmed success status, matching UID for updates, and a positive version. Status checks validate the health and search response shapes before reporting credential validity.
- Compatibility with DeepSeek Harness `0.1.5` prereleases: the `@deepseek-ai/dsh-tools` peer range is now `^0.1.0-rc.6 || ^0.1.1-rc.0 || ^0.1.2-alpha.0 || ^0.1.3-alpha.0 || ^0.1.5-alpha.0`, and devDependencies develop against `dsh-tools@0.1.5-rc.1` (superseding the `0.1.3-alpha.2` pin recorded under `0.12.0`). Under node-semver's prerelease matching rules a prerelease is only matched by comparators carrying the same `[major, minor, patch]` tuple, so the previous range — whose prerelease comparators covered tuples `[0,1,0]`, `[0,1,1]`, `[0,1,2]`, and `[0,1,3]` only — did not match `0.1.5-rc.1` despite it falling inside `>=0.1.3-alpha.0 <0.2.0`: installing this plugin into a host carrying dsh-tools `0.1.5-rc.1` was blocked with npm ERESOLVE / pnpm strict peer errors. The `@deepseek-ai/dsh` host package promoted `0.1.5-rc.1` to its `latest` dist-tag (with `0.1.5-rc.2` on `next`), so installing the host on a fresh machine now brings in `dsh-tools@0.1.5-rc.1` and hits the block. No host or client code needed changing, and the surfaces this plugin consumes were re-verified against the installed `0.1.5-rc.1` packages: `defineTool` still requires `output` and keeps the `execute(args, exec)` shape, the `tools/pre-execute` waterfall still yields `PreToolDecision`, `exec.signal` is still an `AbortSignal`, the `settings.describe` envelope is unchanged, and the `settings.plugin.item` keyed slot survives the 0.1.5 slot-catalog reshuffle (the 0.1.5 "Web plugin panel API adjustment" — the old conversation Slot moving to a `main` conversation key — does not touch this plugin's keyed slot; session-data V3 migration is host-layer). `@deepseek-ai/dsh-client-runtime` stays in the client-inject list on purpose: upstream has published nothing beyond `0.1.1-rc.2`, hosts up to `0.1.1-rc.2` still need it, and newer loaders skip the absent graph row without error. The full test suite passes against `dsh-tools@0.1.5-rc.1`.

### Security

- Dashboard writes are bound to the source approved by the user. Changing the resolved source while approval is pending rejects the write, and changes to a source URL or credential reference invalidate snapshots taken before the change.
- Non-JSON responses and save-confirmation errors redact credential-shaped text before it reaches tool output.

## [0.13.0] - 2026-09-09

### Added

- `grafana_datasources` now shows each datasource's configured URL, with an explicit `url="(empty)"` marker when it is blank — a misconfigured datasource (empty URL, failing every query with a 502) used to be indistinguishable from healthy ones in the listing, so it could only be discovered by running a query against it and misreading the failure as a tool fault. No active health probing: with dozens of provisioned datasources per-source probing is too costly and plugin types disagree on health endpoints; the empty-URL marker covers the observed failure mode.

### Fixed

- A dashboard whose datasource-type template variable holds a stale uid no longer fails with a bare upstream `404 Data source not found`. When the panel pipeline resolves a datasource reference, it now remembers where the uid came from; if `/api/ds/query` then answers 404 or 502, the failure (thrown for a single query, or on each per-panel fallback row) gains the actual uid, the template variable it was resolved from, and the way out — pass `variables={"<name>":"<valid uid>"}` to override the saved value (`grafana_datasources` lists the uids and their URLs). The hint fires for **both** ways a variable value can be broken: a uid that no longer exists on the source (index lookup misses, request passes the raw uid through) **and** a uid that is still listed but internally broken (empty URL and the like) — the first live-fire retest caught the hint not firing in the second case, because it had been gated on the index miss; variable references are now traced regardless of whether the index lookup hits. A stale uid saved directly on the panel (not via a variable) gets the matching "edit the panel's datasource" wording instead, a 404/502 on a datasource that resolved cleanly from a direct reference gets no extra text, and neither do 400s (query syntax) — only 404/502 with a traceable origin carry the hint.
- The 2 MB response-size limit no longer reads as a tool fault. `readLimitedText`'s rejection now appends the generic way out (narrow the request — filters, aggregation, a shorter range — or ask for a smaller shape), and `grafana_metric` adds its own guidance on top: for a high-cardinality query, cut the series count with aggregation (`count(up)`, `sum by (job) (up)`, `topk`) or a label filter. Range mode is explicitly called out as not helping — its `maxDataPoints` downsamples points per series but does not reduce the series count, so the same large result exceeds the limit either way. Truncating the response instead of failing is not implementable client-side: `/api/ds/query` answers with one JSON document that must be parsed whole, and `/api/ds/query` exposes no server-side series cap to tighten the request.

## [0.12.3] - 2026-09-09

### Fixed

- `grafana_metric` no longer swallows an in-band query error. `/api/ds/query` can answer HTTP 200 with `results.<refId>.error` (datasource disabled, query refused); the tool used to render that as `series=0`, which reads as "no data". The error is now thrown with its upstream reason, with credential-shaped strings (Bearer tokens, `glsa_`/`glc_` tokens, long base64 runs) redacted before the single-line, length-bounded rendering — an in-band echo of the request credential could previously reach the model verbatim, because this HTTP-200 path never passes through the API-failure translation that already redacts error bodies. The panel pipeline's rendering of the same in-band shape (`summarizeFrames` / `summarizeTrendFrames`, used by `grafana_panel_query` and `grafana_trend`) is redacted identically.
- Truncation disclosure now covers the two remaining silent caps: `grafana_search` reports dropped rows past its 50-row cap on a final `budget:` line, and `grafana_get`'s `summary: true` mode does the same for lines past its 150-line cap, both matching the budget-line convention every other truncating tool already follows. `grafana_search`'s disclosure follows Grafana's real paging contract: `limit` is a page size (the server truncates the single-page response at the requested limit), so the previous local `rows.length > 50` check could never see row 51 and never fired. When the first page comes back full, the tool now fetches page 2 to learn the truth — exactly nothing hidden when page 2 is empty, the exact count on a partial page, an `N+ hidden` lower bound when page 2 is itself full, and an explicit "could not be fetched" line when the follow-up request fails, instead of silently implying the list was complete. That degradation covers only the probe's own faults: when `exec.signal` is aborted (user cancellation or the tool-level deadline) the error propagates unchanged, because a caller that asked to stop must not receive a partial result that reads like a complete one.
- Removing a source no longer reports success while its token survives in the credential store. The removal flow wrapped the `credentials.unset` call in an empty `catch`, so a read-only or temporarily unavailable store still produced a "Saved" state with the orphan token left behind — contradicting the documented promise that removal clears the stored token. The list write still happens first and is not rolled back (a leftover token is an unreferenced credential entry, and a future source gets a fresh UUID-derived ref that never reuses it), but a failed cleanup now surfaces an explicit "source removed, clearing its token failed" message with a retry button that re-issues just the unset, and the notice stays until the retry succeeds. Pending cleanups accumulate per token reference — removing two sources whose token cleanups both fail yields two notices with independent retry buttons, and a successful retry clears only its own entry — and the local source list advances from the known write result instead of waiting for the follow-up read, so a failed resync can no longer leave a card on screen for a source that was already deleted (the sync error is still shown, and a successful token retry re-syncs).

## [0.12.2] - 2026-09-09

### Added

- The pre-0.12.0 tool names stay registered as error-only stubs: calling `grafana_query` or `grafana_health` fails immediately with a message naming the new tool (`grafana_panel_query` / `grafana_status`), so an existing conversation recovers in one step instead of hitting an unregistered-tool error that does not point anywhere. The stubs issue no requests, never enter the approval gate, and record no write snapshot. Per-agent tool allowlists and saved workflows should still be updated to the new names.

### Fixed

- Sources are saved in one atomic settings transaction. The client previously wrote them in two steps — `mutate(unset ['sources'])` followed by `update(...)` — so a failure of the second step left the sources array cleared with the new value never written, losing every configured source at once. Both fields are now sent as two `set` ops inside a single `mutate` call, which the host applies and persists as one unit: a rejected write leaves the stored list untouched. Verified against the host-side `@deepseek-ai/dsh-settings` implementation (op arrays apply in one write-queue transaction; `set` replaces a path value wholesale, arrays included).
- The startup legacy migration now refuses to overwrite a configuration that was saved while the migration was in flight. It reads the settings namespace together with its revision and carries that revision into the write, so a concurrent user save — which advances the revision — makes the host reject the migration with a conflict instead of materializing a default source over the just-saved list. When the revision is unavailable (older hosts), the write degrades to the previous unconditional behavior.
- Timeout budgets were aligned with each tool's worst-case request chain. A single `api()` GET can cost `2 × REQUEST_TIMEOUT_MS + retry delay ≈ 30.2s` (one retry on network errors and 502/503/504), but the tool-level timeouts only budgeted one round: `grafana_status` (two sequential GETs, worst 60.4s) ran with 35s, and `grafana_metric` (datasources GET + query POST, worst 60.2s) and `grafana_alerts` (two sequential GETs) ran with 45s — the host's tool abort fired first, so the model saw `timed out or was cancelled: POST /api/ds/query` and blamed the wrong request. `TOOL_TIMEOUT_MS` / `METRIC_TOOL_TIMEOUT_MS` / `ALERT_TOOL_TIMEOUT_MS` are now 75s, covering the worst chains with headroom (`grafana_push`/`grafana_clone` at worst 45.2s are covered by the same raise). `grafana_panel_query` keeps its 90s and `grafana_trend` its 120s tool budget: the trend fallback chain has no inherent cap (up to 50 panels), which the next entry addresses.
- The per-panel fallback in `grafana_panel_query` and `grafana_trend` now stops cleanly when the tool time budget is exhausted. Previously the host aborted `exec.signal` at the timeout while the fallback kept issuing one request per panel — every one failed instantly with `timed out or was cancelled`, producing a wall of misleading `failed:` rows that read like "every datasource is down". Panels not retried after the abort are now marked `failed: tool time budget exhausted before this panel could be retried`, distinguishing the tool's own deadline from datasource faults.
- An abort while reading a response body (server returned headers, then the body stream stalled past the timeout) no longer escapes the error translation layer: it used to surface as the platform's bare `This operation was aborted`, and now reports the same `Grafana API request timed out or was cancelled: <METHOD> <path>` as a fetch abort. A non-`Error` abort reason from the host no longer propagates raw out of the retry delay, either.
- `grafana_metric` no longer swallows an in-band query error. `/api/ds/query` can answer HTTP 200 with `results.<refId>.error` (datasource disabled, query refused); the tool used to render that as `series=0`, which reads as "no data". The error is now thrown with its upstream reason (sanitized, bounded), matching the panel pipeline's handling of the same shape.
- Truncation disclosure now covers the two remaining silent caps: `grafana_search` reports dropped rows past its 50-row cap on a final `budget:` line, and `grafana_get`'s `summary: true` mode does the same for lines past its 150-line cap, both matching the budget-line convention every other truncating tool already follows.

## [0.12.0]

### Added

- Read-only observability coverage beyond dashboards, as four new tools. `grafana_datasources` lists the datasources provisioned on a source (uid, plugin type, display name, default flag, access mode) with exact-type and case-insensitive name filtering. `grafana_metric` runs a single bare-text query (PromQL or a LogQL stream selector) directly against a Prometheus or Loki datasource — addressed by uid or exact display name — in instant or range mode, without needing a dashboard. `grafana_trend` re-runs a dashboard's visible query targets as coarse range queries and reports each series with bucket count, first/last/min/max/avg, a rising/falling/flat verdict, and a sparkline. `grafana_alerts` lists the alerts currently firing on a source from the built-in Alertmanager (firing by default; silenced and inhibited on request), filterable by folder, label/annotation substring, or dashboard, and can append the provisioned alert rule definitions in a second, independently-failing request.
- Bounded-output disclosure: every tool that can truncate its result (series caps, row caps, line caps) now ends with a single `budget:` line stating how much was shown and how much was hidden, instead of scattering per-item ellipsis notes.
- Actionable API failure diagnostics: upstream HTTP errors are translated by status code — 401/403 name the source and the exact Grafana permission the token is missing, 400 surfaces the upstream's structured query error (PromQL/LogQL parse position), and 404 distinguishes a wrong dashboard uid from an endpoint the instance does not expose. Credential-shaped strings in upstream error bodies are redacted before they reach the model.
- Per-source save buttons in the browser settings card. Previously every source shared a single Save button at the bottom of the card, so editing one source forced a whole-list save and there was no way to tell which source had unsaved changes. Each source card now has its own **Save this source** button (enabled only while that source has unsaved edits, with an “Unsaved” badge marking dirty cards), and the bottom button is now **Save all sources** for committing every draft at once. “Save this source” commits only that card's name/URL/token draft — every other source is written back with its stored value, leaving their in-progress drafts untouched — while a brand-new source is appended. Removing a source and setting the default now write immediately (removal also clears the source's stored token) instead of waiting for a save. The client keeps a `stored` baseline (the last `describe` result) alongside the editable drafts so per-card merge and dirty-checking are possible; the merge logic distinguishes a card that was removed from the store elsewhere (its stale draft is dropped) from a never-saved new card (its draft is kept), using the fact that a configured token can only ever belong to a persisted source. The new logic lives in three pure helpers exported for tests (`nextSourcesFor`, `rowDirty`, `mergeDrafts`); the remote contract is unchanged.

### Changed (breaking)

- **Breaking:** two tools were renamed to remove ambiguity inside the `grafana_` tool namespace. `grafana_query` is now `grafana_panel_query` — the tool has always been dashboard-driven (paste a dashboard or panel-view URL and it runs that dashboard's panel queries), and the new name says so instead of reading like a general-purpose query entry point. `grafana_health` is now `grafana_status`, which describes what it actually reports: the instance's own health plus whether the configured service-account credential works.

  | Before | After |
  | --- | --- |
  | `grafana_query` | `grafana_panel_query` |
  | `grafana_health` | `grafana_status` |

  Nothing else changed: parameters, outputs, timeouts, limits, approval behavior, and read/write semantics are identical, and the only edited error text is the tool name inside the adhoc-related messages. The matching internal exports were renamed too (`defineGrafanaQueryTool` → `defineGrafanaPanelQueryTool`, `defineGrafanaHealthTool` → `defineGrafanaStatusTool`); the frozen `internals` surface is unchanged. Per-agent tool allowlists, saved workflows, and any prompt or script that calls the old names must be updated.

### Fixed

- The browser settings card could neither read nor write anything on DeepSeek Harness `0.1.2` and later, and it failed **silently**: the card rendered as “No sources yet” with an empty list, the token badge always read “Not configured”, the saved language preference was ignored, saving never reached the settings document, and the browser console stayed completely clean. The client bundle resolved its remote facade as `ctx.get("connection").api`, but the `connection` handle published by `dsh-client-connection@0.1.2-rc.1` has no `api` key at all (its full key set is `isLoopback`/`generation`/`state`/`rpc`/`reconnect`/`registerGenerationSource`/`start`), so every card interaction threw `TypeError: Cannot destructure property 'api' of 'ctx.get(...)' as it is undefined` — which the card's `.catch(() => {})` swallowed and turned into a legitimate-looking empty state. Since `0.1.2` the real facade is `ctx.remote.<namespace>`, mounted as a cordis service named `remote.<ns>` by `dsh-api-gateway` and populated by `dsh-api-remotes`. Beyond the facade, all seven remote call sites also had the wrong argument shape and the wrong reply-unwrapping path: the real contract is positional arguments (`settings.describe()`, `credentials.describe(refs)`, `credentials.set(ref, value)`, `credentials.unset(ref)`, `settings.mutate(ns, ops, expectedRevision?)`, `settings.update(ns, patch, revision?)`) inside a `{ ok, value }` / `{ ok: false, error: { message } }` envelope, where `settings.describe()`'s `value` is the aggregate `{ writable, hasDocument, namespaces[] }`. Every one of those is now followed verbatim (the two-step `unset`-then-`update` write is unchanged — its `{ op: "unset", path: ["sources"] }` operation shape was already correct, it was merely wrapped in an object argument), and a rejected reply now raises its `error.message` instead of degrading to empty data. A follow-on defect in the same write path was fixed in a second round the same day: the gateway validates the **argument count** against the declared parameter list (`dsh-api-gateway` `prepareInvocation` throws `client api: <endpoint> expected N argument(s), got M` when `values.length` differs), so the optional-by-type third parameter of `settings.mutate` / `settings.update` (`expectedRevision`, typed `union([undefined, number()])`) still has to be passed explicitly — both calls now pass `void 0`, matching the official `dsh-client-ui-agent-preset` call site; before that, saving failed with `client api: settings/mutate expected 3 argument(s), got 2`.

  Two deliberate design points. First, the client `inject` list is now `["slots"]` rather than the `["remote", "remote.settings", "remote.credentials"]` used by the official settings UI packages: in cordis `4.0.2` any inject entry whose service is missing parks the fiber in `INACTIVE` forever, so the plugin never loads and the card disappears from the settings page entirely — strictly worse than the bug being fixed. The facade is therefore resolved at call time via `ctx.get("remote.settings")`, which returns `undefined` for an absent service instead of throwing (dot access `ctx.remote` would throw `cannot get property "remote" without inject`). There is no mount race: the settings page itself injects `["remote", "remote.settings"]`, so it cannot render at all until `dsh-api-remotes` has finished `$mount`. Second, a host that genuinely lacks the facade now shows an explicit “this DSH host is too old, please upgrade to `0.1.2` or newer” notice with Add/Save disabled, instead of an empty source list that reads like lost configuration. The `peerDependencies` range is unchanged and the legacy `connection.api` shape is no longer supported. The card's read path no longer swallows errors either — a failed `describe` surfaces its message in the card body; only `localePreference` still falls back to the browser language quietly, because a wrong caption is cosmetic and not worth interrupting the card for.

  This defect survived for two releases because `test/client.test.js` mocked the same wrong contract the implementation assumed, including a `connection.api` facade that does not exist on any real host, so the suite was green (`63/63`, later `76/76`) while the card was completely broken. The mock is now derived from a recorded real-host reply and from the official packages' call sites, deliberately provides no `connection` service, and can simulate an old host plus per-method `{ ok: false }` rejections. The rewrite was done red-first: before `client.js` was touched, 16 of the 17 client tests failed with the exact production `TypeError`; afterwards the client suite passes, and a second red-green round added a per-call-site argument-count assertion (the mock now records the arguments actually passed, via rest parameters, because the gateway counts them). The host-side `test/index.test.js` stays green, so nothing outside the client bundle regressed. No whole-suite figure is quoted here on purpose: an unrelated `0.12.0` change set was in flight in the same working tree while this fix landed, which makes any repo-wide count a moving target that is not attributable to this entry. The card's render path still has no DOM test harness in this repository, so the localized “host too old” copy is asserted through `client.js` `internals.STRINGS` rather than through a rendered tree.

- Compatibility with DeepSeek Harness `0.1.3` prereleases: the `@deepseek-ai/dsh-tools` peer range is now `^0.1.0-rc.6 || ^0.1.1-rc.0 || ^0.1.2-alpha.0 || ^0.1.3-alpha.0`, and devDependencies develop against `dsh-tools@0.1.3-alpha.2` (superseding the `0.1.2-rc.1` pin recorded under `0.10.0`). Under node-semver's prerelease matching rules a prerelease is only matched by comparators carrying the same `[major, minor, patch]` tuple, so the previous range — whose only prerelease comparator was `^0.1.2-alpha.0`, tuple `[0,1,2]` — did not match `0.1.3-alpha.2` despite it falling inside `>=0.1.2-alpha.0 <0.2.0`: installing this plugin into a host carrying dsh `0.1.3-alpha.2` (now on npm as the `alpha` dist-tag of both `@deepseek-ai/dsh` and `@deepseek-ai/dsh-tools`; `latest`/`next` remain `0.1.2-rc.1`) was blocked with npm ERESOLVE / pnpm strict peer errors, and the pinned devDependency could not exercise the suite against it. No **host** code needed changing, and the surfaces this plugin consumes were re-verified against the installed `0.1.3-alpha.2` packages rather than against an upstream source snapshot: `defineTool` still requires `output` and keeps the `execute(args, exec)` shape, the `tools/pre-execute` waterfall still yields `PreToolDecision`, `exec.signal` is still an `AbortSignal`, and `@deepseek-ai/dsh-settings`, `dsh-client-connection`, and `dsh-api-remotes` are all published at the same version; the full suite passes against them. `@deepseek-ai/dsh-client-runtime` stays in the client-inject list on purpose: upstream has published nothing beyond `0.1.1-rc.2`, hosts up to `0.1.1-rc.2` still need it, and `0.1.2`/`0.1.3` loaders skip the absent graph row without error.

  **Correction (2026-09-08).** This entry originally claimed that no *client* code needed changing either, on the grounds that the `0.1.2` settings-envelope work recorded under `0.10.1` already covered `0.1.3`. That claim is retracted: the client bundle was broken on `0.1.2` **and** `0.1.3` hosts, for a more basic reason that the `0.10.1` work never addressed — it read a `connection.api` facade that stopped existing in the `0.1.2` refactor. See the client-facade entry above. The `76/76` figure quoted here is likewise superseded (as of the client-facade fix, both the client and the host suites pass), and only its host-side half ever exercised real installed packages: `test/index.test.js` imports the real `dsh-tools`, whereas `test/client.test.js` is a `vm` sandbox whose mock, until that fix, encoded the same wrong contract as the implementation and so proved nothing.

## [0.11.0] - 2026-09-08

### Added

- Multiple named Grafana sources: the `grafana` settings namespace now holds a `sources` array (`{ id, name, baseUrl, tokenRef }`) plus a `defaultSource` id, and the browser settings card manages a list of sources instead of a single URL/token pair. Each source has a required, unique name (any language), an auto-generated read-only globally-unique UID shown in faint text under the name (the stable internal key — renaming a source never changes its UID or its stored token, and the UID can never be edited), and its own base URL and service-account token (stored write-only in the credential store under `GRAFANA_TOKEN_<uid>`). Every tool accepts an optional `source` argument (the source name; omit it to use the default source), and a new read-only `grafana_sources` tool lists the configured names, UIDs, base URLs, which token is configured, and which source is the default. Write snapshots are keyed by (source id, dashboard uid) so the same uid on two sources never collides, and `grafana_push`/`grafana_clone` approval prompts now state the target source name and URL on the first line so the approver can see which instance is modified. A single-source configuration from earlier versions is migrated on startup into one source named `default` that keeps the legacy `GRAFANA_TOKEN` reference; `allowInsecureHttp` remains a global setting applying to all sources, and the legacy `baseUrl`/`tokenRef` fields are retained only for migration and as an implicit single-source fallback.

## [0.10.1] - 2026-09-04

### Fixed

- The browser settings card now parses both shapes of the `settings.describe` reply, completing the `0.1.2-rc.1` compatibility on the client side: hosts from `0.1.2-rc.1` return the namespace descriptor array directly, while hosts up to `0.1.1` aggregate it under `result.value.namespaces`. Previously, on a `0.1.2-rc.1` host the array reply made the aggregate lookup yield `undefined` and the card silently fell back to showing the saved Grafana URL as unconfigured (descriptor fields `ns`/`value` are identical across both shapes, so no other consumption changed). The shared parser is exported as `client.js` `internals.settingsNamespacesOf` and covered by tests for both envelopes plus the malformed-reply fallback.

  **Correction (2026-09-08).** The premise of this entry was wrong and the fix it describes never worked. Hosts from `0.1.2-rc.1` do **not** return the namespace descriptor array directly *to the client*: `describe(): SettingsDescriptor[]` is the signature of the host-side `@deepseek-ai/dsh-settings` service, while the client remote always returned `{ ok, value }` with `value = { writable, hasDocument, namespaces[] }` — the same aggregate as `0.1.1`. The `Array.isArray(value)` branch added here could therefore never be taken (`res.result` is always `undefined` on a real host), and the card stayed broken; the symptom was also far wider than “the saved Grafana URL shows as unconfigured”. The parser has since been rewritten to the single real envelope — see the client-facade entry under `0.12.0`. The `63/63` green run quoted here only proved that the test mock and the implementation agreed with each other.

## [0.10.0] - 2026-09-04

### Fixed

- Compatibility with DeepSeek Harness `0.1.2-rc.1`: the `@deepseek-ai/dsh-tools` peer range is now `^0.1.0-rc.6 || ^0.1.1-rc.0 || ^0.1.2-alpha.0`. Under node-semver's prerelease matching rules the previous `^0.1.0-rc.6` matched only `0.1.0-rc.6/7/8` — installing this plugin into a host carrying dsh-tools `0.1.1-rc.2` or `0.1.2-rc.1` was blocked (npm ERESOLVE / pnpm strict peer errors). The plugin's own dsh-tools usage (`defineTool` only) is byte-identical across those versions, and the host services it consumes (`tools`, `systemPrompt`, `credentials`, `settings`, the `tools/pre-execute` waterfall, and the `slots`/`connection` client seeds) all survive the 0.1.2 refactor; the `@deepseek-ai/dsh-client-runtime` client-inject entry is intentionally kept because hosts up to `0.1.1-rc.2` still need it, while on `0.1.2` hosts the loader skips absent graph rows without error.
- `@deepseek-ai/schemastery` dependency relaxed from the exact `3.18.1` to `^3.18.1` so it dedupes onto the host's copy (dsh `0.1.2-rc.1` ships `3.18.2`; the two releases are code-identical apart from a cosmokit range bump). devDependencies now develop against `dsh-tools@0.1.2-rc.1`, and the full test suite passes against it.

## [0.9.0] - 2026-08-31

### Fixed

- `grafana_query` adhoc variables carrying a saved `OR` condition now throw an explicit error instead of being silently rewritten to `AND`: `OR` cannot be mapped safely into every supported datasource syntax, so the filter is reported rather than quietly changed into something else. The message names the variable, the offending condition, and its index, and points at the two ways out (override the variable with `AND` filters, or clear it with `[]`).
- `grafana_query` adhoc label-matcher injection now reaches Prometheus recording rules whose name starts with a colon (`:node_memory_utilisation:` and friends). A leading `:` is not an identifier start character, so such names used to be emitted first and the following name was then skipped as "attached to the previous token", leaving those selectors without matchers.
- `grafana_query` resolves an adhoc variable's datasource binding through the same `GET /api/datasources` index used for panel datasource references, so legacy bindings — a plain datasource name string, the `"default"` pseudo uid, or a reference to a datasource-type template variable — scope the filters to the datasource they were saved against instead of being treated as unbound and applied to every non-expression target.

## [0.8.1] - 2026-08-29

### Fixed

- `grafana_query`: row-panel leftover targets (a `{datasource, refId}` shape with no query text that Grafana saves on layout rows and never executes) are no longer sent to `/api/ds/query` — previously they reached Prometheus as empty-`expr` requests that failed with 400 `no expression found in input` and dragged the whole batch into the per-panel fallback. Such targets are now skipped up front with an explicit reason; dashboards like the Alertmanager template now run as a single clean batch.
- `grafana_query`: skip reasons are deduplicated per panel — the same message from every target of a panel collapses into one entry listing the affected target refIds (previously a 12-target panel repeated the identical reason 12 times in the all-skipped error).

## [0.8.0] - 2026-08-29

### Added

- `grafana_query` multi-value variable overrides: pass an array in the `variables` argument (e.g. `{"host":["www","m"]}`) and it expands according to the Grafana format modifier used in the query (`:csv`, `:raw`, `:pipe`, `:doublequote`, `:singlequote`, `:json`, `:sqlstring`, `:percent`, `:querystring`, `:regex`, `:lucene`). Unknown format modifiers throw an explicit error; the single-value default path is byte-for-byte unchanged.
- `grafana_query` adhoc filters now translate per datasource type instead of being Elasticsearch-only: Elasticsearch targets keep the Lucene expansion, Prometheus queries get label matchers injected into every vector selector (bare metric names get `{...}` added; functions, `by`/`without`/`on` clauses, `$__rate_interval`, string literals, and comments are correctly skipped), Loki queries get matchers injected into the stream selector (pipeline stages untouched), and SQL datasources (MySQL/Postgres/MSSQL/MariaDB/SQLite/ClickHouse) get the `${__adhoc}`/`$__adhoc` placeholder in `rawSql` replaced with a quote-escaped WHERE-style clause. Unsupported datasource types throw an error listing the support matrix; operator/datasource combinations that cannot be expressed (e.g. numeric range on label matchers) throw instead of being silently dropped. Pre-validation is binding-aware: only the datasource types actually used by the selected panels are checked.
- `grafana_query` now resolves legacy dashboard datasource references before querying: plain string uids (Grafana 8 and earlier), `{"uid":"$datasource"}` objects, and `{"type":"…","uid":"$datasource"}` references to datasource-type template variables are resolved via a lazily fetched `GET /api/datasources` index (by uid or name); the saved pseudo-uid `"default"` is mapped to the server's default datasource. When the index is unavailable or the uid is unknown, the raw uid is passed through so Grafana itself reports the problem. Previously such dashboards failed with an unexplained `The selected panel(s) yielded no executable query.`
- `grafana_query` supports overriding datasource-type template variables with a uid string (`{"datasource":"prom-prod"}`), re-pointing the panels that reference the variable; non-string values throw an explicit error.
- `grafana_query` Elasticsearch adhoc filters support the regex operators `=~`/`!~` as Lucene `field:/pattern/` clauses (`/` inside the pattern is escaped; `!~` renders as `NOT field:/pattern/`; an empty pattern throws).
- `grafana_query` renders a bare multi-value variable reference inside Prometheus/Loki targets as `(a|b)` — the alternation form that works inside `=~` label matchers, matching Grafana's own rendering. Values are intentionally not regex-escaped: inside a double-quoted PromQL string `\.` is an illegal escape sequence, so escaping would produce `unknown escape sequence` parse errors (exact matching remains available via the explicit `${var:regex}` modifier).
- INTEGRATION.md records the real-machine verification matrix: variable overrides × operators × datasource types on an Elasticsearch dashboard, plus the legacy-datasource dashboards (string-uid and `$datasource`-referencing) across default, single-value, multi-value, and datasource-override states.

### Changed

- The `grafana_query` tool description and both READMEs now document the full `variables` usage: single values, multi-values with the format-modifier expansion table, adhoc overrides with the per-datasource translation matrix, and the supported operators.
- Internal refactor with no behavior change: the single 1130-line `index.js` is split into layered modules under `lib/` (constants, generic utilities, approval copy, dashboard diff, query summary, stateful runtime, and per-tool definitions), leaving `index.js` as a thin assembly entry. All exports (`name`/`inject`/`SETTINGS_NAMESPACE`/`Config`/`apply`/`internals`), tool schemas, error messages, timeouts, and limits are unchanged; the npm package now ships the `lib/` directory alongside `index.js` and `client.js`.

### Fixed

- `grafana_query`: when every selected panel is skipped (unresolved variables, empty targets, unresolved datasources), the error now lists each skipped panel's id, title, and skip reason instead of a bare `The selected panel(s) yielded no executable query.`
- `grafana_query`: applying adhoc filters to a passthrough (untyped) datasource now throws an explicit error instead of silently dropping the filters.
- `grafana_query`: variable values containing `\` or `"` (e.g. produced by the `:regex` or `:lucene` formats) no longer break query JSON round-trips — replacement values injected into serialized target JSON are now JSON-escaped, fixing `JSON.parse` "Bad escaped character" failures that had silently applied to any such value even before format modifiers existed.
- `grafana_query` adhoc label-matcher injection no longer treats `$__rate_interval`-style built-in variables inside range brackets as metric names (previously produced invalid expressions like `rate(x[$__rate_interval{...}])`), and no longer rewrites aggregation functions followed by `by`/`without` clauses (e.g. `sum by (instance) (...)`).
- `grafana_query` adhoc filters now actually reach Elasticsearch: earlier mechanisms (writing conditions into each query's `filters` array, or sending top-level request-level `adhocFilters`) were silently ignored by the ES backend on the `/api/ds/query` path. Filters are now expanded into each Elasticsearch target's Lucene query string (per target, honoring the adhoc variable's datasource binding): `=` → `field:"value"`, `!=` → `NOT field:"value"`, numeric `>`/`<` → `field:>N`; regex operators (`=~`/`!~`), non-numeric range values, and field names with Lucene-special characters throw explicit errors. Requests are again a single batch POST for the whole selection — restoring reliable `__expr__` panels whose `$A`-style references broke when queries were split into per-datasource-group requests — with the existing per-panel fallback intact.
- `grafana_query` table frames (for example Elasticsearch `terms` top-N panels) now show the real bucket keys in the recent-points section instead of `?=…`, which made ranking panels unusable; such frames are also summarized as `table by <field>: N rows; top: bucket=value, …` with the head (largest) buckets instead of degrading to `(unnamed series) N pts` — including results returned through the per-panel fallback path.

## [0.7.1] - 2026-08-26

### Added

- `grafana_get` accepts `summary: true` for a compact structural overview of large dashboards (panel title/type/datasource, queries, thresholds, overrides, and template variables) instead of the full JSON. Summary mode is read-only and records no write snapshot.
- `grafana_query`: paste the dashboard or panel-view browser URL (or a UID) and the tool executes the panel datasource queries via `POST /api/ds/query`, returning a bounded statistical summary of the live data (per series: min/max/avg/last plus recent points). A `?viewPanel=` URL parameter limits the query to that single panel, and the URL `from`/`to` time range is honored. Template variables are interpolated from the dashboard's current values or an explicit `variables` override; global built-ins (`$__interval`, `$__rate_interval`, …) pass through to the datasource. Read-only: no approval gate, no write snapshot recorded, and all returned text is sanitized and capped.

### Fixed

- `grafana_query` no longer aborts the whole dashboard on an Expression panel: `$A`-style refId references inside `__expr__` targets are server-side expression references, not template variables, and are now passed through untouched; panels whose variable interpolation still fails are skipped and reported in the summary instead of failing the entire query.
- `grafana_query` no longer fails the whole dashboard when the batched `POST /api/ds/query` times out or errors: it automatically falls back to per-panel requests (each panel's failure is recorded individually) and reports whatever succeeded. Datasource queries get a dedicated 30s per-request timeout and the tool itself a 90s ceiling to leave room for the fallback.

## [0.7.0] - 2026-08-25

### Security

- When the live check succeeds, the `grafana_push` approval prompt now shows a bounded, sanitized content diff between the current Grafana-side dashboard and the proposed JSON (panels, template variables, and top-level fields added/removed/changed, including row-nested panels), so the approver can verify the actual change instead of the model-supplied change summary alone. All diff text comes from untrusted data and is collapsed to single lines and truncated, so it cannot forge approval lines; the diff is preview-only and never relaxes the pre-write validation.

## [0.6.1] - 2026-08-24

### Changed

- `deploy.sh` now pre-checks GitHub CLI and npm credentials at the very start of `all` and before `release` commits, tags, and pushes (previously the npm login check only ran in the final `publish` step, so an expired or missing login was discovered only after the version was locked and the tarball built, forcing a full re-run). `publish` keeps its own check for direct invocations.

### Fixed

- `grafana_health` now reports the real `database` field from `GET /api/health` (e.g. `ok`/`failing`) instead of reading a nonexistent `status` field that made the output always read `health=ok`.
- The settings card now validates the Grafana URL before writing anything, so an invalid URL can no longer leave a half-saved state where the token was already stored; malformed URLs also show the localized error message instead of the native `new URL` exception.
- Release the response body when rejecting an oversized response early via its `Content-Length` header, so the connection no longer lingers until the request timeout.

## [0.6.0] - 2026-08-23

### Added

- `grafana_clone`: duplicate an existing dashboard into a brand-new dashboard (fresh UID, version 1) with panels, variables, and layout unchanged. It keeps the source folder by default (an explicit `folderUid` or empty-string General target is honored), defaults the title to `<source> (copy)`, returns the full new dashboard URL, requires `grafana_get` before a follow-up write, and goes through the same native approval gate as every other write.

### Changed

- Record `title`, `folderTitle`, and `folderUid` in the trusted snapshot written by `grafana_get` (title and folder title sanitized and truncated to 100 characters; `folderTitle` falls back to `folderUid` when Grafana does not provide one). The approval prompt now shows the snapshot age ("fetched X minutes ago") and the trusted folder name instead of a bare UID. Tool names, parameters, and result semantics are unchanged.

### Security

- Build the `grafana_push` approval reason only from the server-trusted `grafana_get` snapshot (uid, title, version, folder) instead of parsing the model-supplied `dashboardJson`, so a hallucinated or tampered title cannot mislead the approver. The only value read from the arguments is the uid, used purely as the snapshot lookup key. Without a recent trusted snapshot the approval prompt states that the write will be rejected and asks for `grafana_get` first.
- Before showing the `grafana_push` approval prompt, re-check the dashboard live on the Grafana side (independent ~5s timeout) and surface version conflicts and folder changes as prominent warnings with both version numbers. A failed live check never blocks approval and never weakens the pre-write validation in `execute()`.
- Show the requested destination folder in every write approval prompt, including explicit moves to General, so approving a write cannot silently authorize a folder change.

## [0.5.1] - 2026-08-19

### Changed

- Localize the settings card (Simplified Chinese and English, following the GUI locale preference with browser-language fallback) and move the remove buttons next to their inputs.

### Fixed

- Show the configured Grafana URL in the settings card. The URL no longer lives in the write-only credential store (whose `describe` never returns the plaintext, so the card could only show "Configured" once the local mirror was lost); it is now stored in the `grafana` settings namespace as a non-secret field, read back in plaintext, and reliably displayed after saving. On startup the Host migrates any legacy `GRAFANA_BASE_URL` credential into settings and clears the credential entry; the credential value then serves only as a fallback. Token storage is unchanged (still write-only in the credential store).

## [0.5.0] - 2026-08-18

### Changed

- Make the settings card collapsible: it renders collapsed by default (title, description, and a chevron) and expands on click, matching the official plugin cards in Settings → Plugins.

### Fixed

- Restore the settings card after the DSH marketplace update: the `settings.plugin.item` slot is now keyed by Host-side settings namespace, so the plugin registers a `grafana` settings namespace on the Host (configuration now also honors the user settings layer, resolved above the composition entry) and the browser card registers with the matching `key` instead of the removed `id`/`order` list options.

## [0.4.0] - 2026-08-18

### Added

- Explicit three-step `deploy.sh` release workflow (`release` → `build` → `publish`).
- npm publication in `./deploy.sh publish`: the packed tarball is uploaded to npm before the GitHub Release is created, and versions already on npm are skipped so failed runs can be retried safely.

### Changed

- Allow plain HTTP for non-loopback Grafana hosts by default so internal deployments without TLS work without extra configuration; HTTPS-only enforcement remains available via `allowInsecureHttp: false`.
- Declare `@deepseek-ai/dsh-tools` as a host-provided peer dependency instead of a bundled dependency, avoiding a duplicate copy that could shadow the host version at runtime.

### Security

- Support HTTP and HTTPS out of the box, with an `allowInsecureHttp: false` opt-out for HTTPS-only enforcement.

## [0.3.2] - 2026-08-18

### Added

- Automated tests and a Node 20/22/24 CI matrix.
- English default documentation and a Simplified Chinese translation.
- Security, contributing, conduct, and dependency-update policies.

### Changed

- Default dashboard writes to `overwrite: false`.
- Add Grafana version-history messages, title/tag search limits, and Grafana-compatible UID validation.
- Pin the current DSH RC dependencies and declare the Node.js runtime baseline.

### Security

- Route browser configuration through DSH's privileged credential RPC instead of a custom unauthenticated HTTP route.
- Require native DSH approval for every dashboard write.
- Validate dashboard identity and version immediately before writing.
- Preserve the current folder by default and require explicit confirmation for folder moves.
- Add request timeouts, cancellation, redirect rejection, bounded bodies, and sanitized API errors.
- Treat Grafana content as untrusted model data and document model-provider data boundaries.

[Unreleased]: https://github.com/guhanfei-ai/dsh-grafana/commits/main
[0.14.1]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.13.2...v0.14.0
[0.11.0]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.10.1...v0.11.0
[0.10.1]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/guhanfei-ai/dsh-grafana/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/guhanfei-ai/dsh-grafana/releases/tag/v0.3.2
