## Mustarrd DVR Handoff 0.3.0-beta.2 — 2026-12-20

- Update the dev catalog to preserve movie years across Dispatcharr guide formats.
  Numbered season-zero episodes, including specials, now use the UTC airing year.
  The plugin keeps a recording edited during final verification.

## Stream Sort 0.4.0-beta.1 — 2026-12-20

- Advertise the opt-in PostgreSQL schema 3 beta on the dev channel. This version requires Dispatcharr 0.34.1 or newer.

## FFmpeg Smart beta.8 candidate — 2026-11-15

Prepare development metadata for plugin commit `398753702b8843ca03e07b2a01a1e582a539ad88`.
The advertised beta.8 archive remains unverified. Beta.7 archive verification
encountered HTTP 403; its specific exception does not apply to beta.8.
No tag, registry promotion or installation is asserted by this local candidate.

## FFmpeg Smart 0.2.2-beta.7 — local preparation, 2026-11-15

Prepare the development metadata for plugin commit `d6ca5571b14a7cfd896f34a9e30e5e5178cb2bfd` and the reviewed automatic audio copy/filter correction. The beta.7 tag and archive do not yet exist; remote verification, publication and installation remain pending. Other plugin entries are preserved.

## FFmpeg Smart 0.2.2-beta.6 — local preparation, 2026-11-13

## 2026-11-14 — Stream Sort beta.2

Prepare approved dev-channel Stream Sort 0.3.7-beta.2 with bounded reliability transactions; source c29b9fa78f11c6b3dd7009e28ecc3e8afcbbc0a3. Publication awaits source/tag and registry checks; other plugins and main remain unchanged.

Prepare the next development candidate for supported Add audio-chain composition
and explicit UI-mode gating. No publication or installed-plugin change yet.

## FFmpeg Smart 0.2.2-beta.5 — local preparation, 2026-11-13

Prepare a focused development-registry update for the versioned plugin carrying
canonical AAC late-join repair `fd6c400`. No tag, registry publication or managed
installation is implied. Preserve all existing history and unrelated entries.

## FFmpeg Smart 0.2.2-beta.4 — 2026-10-30

Publish approved response-based shared-input Auto detection to the development
registry. Valid opaque TS shares one upstream media reader; HLS compatibility,
fixed limits and existing generic codec policy remain. No direct installation.

# Changelog

Notable user-visible registry changes are recorded here. Plugin behavior and source release notes remain in each plugin's own changelog.

## Unreleased

- Advertise FFmpeg Smart Profiles0.2.2-beta.3 through dev: blank-default preferred
  codec copy policy, mpeg2 alias, simplified controls and conservative automatic
  shared input. Exact source/tag/archive verified; installation remains operator-owned.

- Advertise FFmpeg Smart Profiles `0.2.2-beta.2` through the development
  updater: generic copy-codec/fallback settings and optional shared startup input
  (Off by default). Exact tag archive and isolated updater extraction checks pass.
  Publication does not install the plugin or change profiles.

- Advertise Mustarrd DVR Handoff `0.3.0-beta.1` through dev: independent pre/post
  padding overrides, blank legacy defaults and explicit zero. Immutable source
  `b91e6b4729d2620b7d14355a049e0bf8be1d5910`; prior versions and every unrelated
  plugin retained. Stable main and live installation remain unchanged.

- Advertise Mustarrd DVR Handoff `0.2.13-beta.3` through `dev`: zero final-handoff minutes keeps Dispatcharr schedules while Mustarrd mirroring continues. Previous versions and all other plugin entries are retained. Stable `main` and live installations are unchanged.

- Publish and live-validate FFmpeg Smart Profiles `0.2.1-beta.5` through `dev`
  immutable tag `v0.2.1-beta.5` at source commit `a5c0777`; source archive,
  installer validation, exact-source plugin CI, and wrapper CI pass. The
  wrapper workflow definition is recorded at `10a6e4b8e16b66857df3b03a7bb6d0bb88fc9929`,
  testing unchanged wrapper tag source `913a958`; registry commit is
  `1e55f15ba3824f85209258b6b0dd3280c554924d`. Public root/detail metadata and
  registry CI `35633913052` pass. Managed update preserved settings/enabled
  state; zero-viewer benchmark completed with valid cache, return code 0, no
  PID/lock, and no residual media processes. Stable `main` is unchanged and no
  GitHub Release was created.

- Advance FFmpeg Smart Profiles to `0.2.1-beta.4` in `dev`, pinning the
  benchmark-log integrity correction. Rebuilds now fail on diagnostic-write
  errors and retain one consolidated log after success; stable remains unchanged.
  Subsequent review disproved the claimed failure propagation for all relevant
  benchmark I/O/cache paths; beta.5 records the reviewed corrective build and
  this historical beta.4 entry remains unchanged as release history.

- Publish Lineuparr `1.26.2472002-beta.5` to dev for testing: exclusions compare full stream names without fuzzy or positive-name normalization, support explicit star wildcards, and preserve legitimate matches previously lost to normalization. Existing normalized exclusions may need full-name replacements; earlier beta history remains available.

- Publish Lineuparr `1.26.2472002-beta.4`: stable **Lineup from URL** follows the latest import with Exact matching. The popup explains selecting it for immediate use or reloading the plugin to select an individual import. No Dispatcharr change is required.

- Publish Lineuparr `1.26.2472002-beta.3` to dev: confirm imports before proceeding, automatically select the successfully imported lineup, and explain the possible disable/re-enable requirement in Settings. Archive and source checks passed, including 307 matcher outputs. Previous beta history is retained.

- Advance Lineuparr from `1.26.2472002-beta.1` to `1.26.2472002-beta.2` in `dev`, replacing generic generated-lineup action feedback with explicit empty URL, unreachable URL, created filename, and refreshed filename results; stable `main` remains unchanged.
- Advance Lineuparr from `1.26.2471558-beta.1` to `1.26.2472002-beta.1` in `dev`, adding persistent generated-lineup URL import while retaining channel-scoped negative stream matching; stable `main` remains unchanged.
- Add Lineuparr `1.26.2471558-beta.1` to `dev` for development testing of channel-scoped negative stream matching through `excluded_aliases`; stable `main` remains unchanged.
- Advance FFmpeg Smart Profiles from `0.2.1-beta.2` to corrective
  `0.2.1-beta.3` in `dev`, aligning benchmark and runtime hardware paths,
  bounding capacity scans, and forcing a fresh cache rebuild for the corrected
  capacity policy.
- Advance FFmpeg Smart Profiles from `0.2.1-beta.1` to `0.2.1-beta.2` in `dev`, bundling the complete modular MIT `ffmpeg-adaptive` runtime, removing redundant HDR/10-bit controls, and preserving automatic capability selection plus explicit Force SDR/deinterlace policy.
- Advance FFmpeg Smart Profiles from completed stable `0.2.0` to `0.2.1-beta.1` in `dev`, adding metadata-validated adaptive input probing, safe migration of manual probe-window settings, and browser-refresh guidance in the profile update confirmation.
- Align the development channel with completed stable FFmpeg Smart Profiles `0.2.0`, reusing the identical stable detail manifest while retaining beta.11 metadata as unindexed history.

### Validation

- Validate the immutable Lineuparr `v1.26.2472002-beta.2` tag, exact source composition, public archive contents and version, generated-import outcome checks, source matcher gates, development manifest history, all seven registry tests, public root metadata, GitHub detail contents, icon response, and workflow `33918110443`; stable registry and deployment remain separately scoped.
- Validate the immutable Lineuparr `v1.26.2472002-beta.1` tag, exact source composition, inner plugin archive layout and metadata, generated-import checks, source matcher gates, development manifest history, all seven registry tests, public root/detail/icon responses, and workflow `33914905385`; stable registry and deployment remain separately scoped.
- Validate the immutable Lineuparr beta tag, exact source composition, archive layout, synchronized plugin metadata, source matcher gates, development registry metadata, all seven registry tests, public root/detail/icon responses, and workflow `33893350037`; the stable registry is unchanged and managed installation remains separately scoped.
- Validate Dispatcharr Stream Sort `0.3.7-beta.1` source and public archive, all 164 plugin tests, compilation, development registry metadata, all seven registry tests, public root/detail manifests, exact source commit, preserved version history, and registry workflow `33706524101`. Managed installation remains separately scoped.
- Validate FFmpeg Smart Profiles `0.2.1-beta.3` from development repository 37:
  exact installed runtime and MIT notice, absent retired HDR/10-bit controls,
  idempotent profiles, stale-to-valid cache transition, VAAPI/HEVC 18/14
  capacity with confirmed 19/15 rejection, priority-zero 1080p/1080i/720p
  direct and finite `pipe:0` paths, decoded-frame progressive output, and
  overlapping both-GPU scheduling all pass. Final cache status is valid, no
  media process remains, and the stable registry is unchanged.
- Validate FFmpeg Smart Profiles `0.2.1-beta.2` from development repository 37:
  exact installed modules and MIT notice, retired HDR/10-bit UI and saved-value
  removal, idempotent profile reconciliation, zero-viewer schema-2 cache rebuild,
  and priority-zero 1080p, 1080i, and 720p Stream plus finite `pipe:0` Output
  Profile execution all pass. The stable registry remains unchanged.

### Documentation

- Clarify in the FFmpeg Smart registry description that new installations require a hardware capability scan, updates may require a recheck, and managed profiles use basic stream copy without FFmpeg Smart or hardware acceleration until a required scan succeeds.

### Added

- Advertise FFmpeg Smart Profiles `0.2.0-beta.1` in `dev` with persistent `/data/ffmpeg_smart_profiles` state and explicit required-cache errors.
- Add Mustarrd DVR Handoff `0.2.13-beta.1` with a square crop-safe logo to the development channel.
- Add Arr Stack Connector `0.2.0-beta.1` to the development registry for installation testing under its new plugin identity.
- Document the released and tagged-build registry contracts, branch ledger, decisions, and publication procedure.
- Add automated validation for manifest structure, immutable archive references, version history, and channel-specific URLs.
- Require a fresh official Dispatcharr repository review and compatibility validation whenever the supported or deployed Dispatcharr version changes.

### Changed

- Advance Dispatcharr Stream Sort from completed stable `0.3.6` to `0.3.7-beta.1` in `dev`, retaining direct throughput and exact media-change evidence plus applied-sort movement and score-component history for evidence-driven TTL and scoring review.
- Promote Dispatcharr Stream Sort `0.3.6` as the completed stable build in `dev` after beta.15 source, public archive, registry, managed-install, and GitHub Release validation.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.14` to `0.3.6-beta.15` in `dev`, ordering M3U source scores from +5 through -5, aligning documented and runtime defaults, clarifying empty channel scopes, and reporting the evidence and confidence behind TTL recommendations.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.13` to `0.3.6-beta.14` in `dev`, simplifying settings and action order, bounding M3U source scores to -5 through +5 selectors, and accepting comma-separated stream-name scoring rules.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.12` to `0.3.6-beta.13` in `dev`, adding separate Analyze & Sort and Analyze Only scopes, a shared group/profile filter type, and case-insensitive name wildcards while preserving externally managed channel ordering.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.10` to corrective `0.2.0-beta.11` in `dev`, preserving compatible mapped subtitle/data/attachment streams and retaining degraded stream-copy routing for the complete hardware recheck.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.9` to corrective `0.2.0-beta.10` in `dev`, forcing the browser to refresh persistent warning state from Dispatcharr's authoritative notification API after install/load, a manual status check, and every new degraded fallback invocation.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.8` to corrective `0.2.0-beta.9` in `dev`, restoring a dismissed degraded-mode warning in Dispatcharr's persistent notification center after each new fallback invocation instead of showing only a toast.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.7` to corrective `0.2.0-beta.8` in `dev`, repinning unchanged degraded-fallback behavior to canonical `ffmpeg-asr v1.1.0-beta.6` after its Linux validation correction.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.6` to `0.2.0-beta.7` in `dev`, preserving basic stream-copy service while capabilities are unavailable and re-displaying the persistent bypass notification after every new fallback invocation.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.5` to `0.2.0-beta.6` in `dev`, repairing executable modes after registry extraction, validating cache health against current hardware, and adding persistent hardware-scan notifications.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.11` to `0.3.6-beta.12` in `dev`, eliminating redundant known-placeholder retries and downstream probes, removing the obsolete per-run cap, clarifying automatic reliability collection, and adding runtime plus placeholder/dead completion logging.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.4` to `0.2.0-beta.5` in `dev`, showing the exact inherited defaults or runtime formulas beside every advanced mode selector while preserving user-owned custom option fields.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.10` to `0.3.6-beta.11` in `dev`, adding rolling media-change confirmation, a retryable minimum-bitrate floor, placeholder-specific evidence, adaptive dead TTLs, longer throughput TTLs, and shared analysis/sorting freshness rules.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.3` to `0.2.0-beta.4` in `dev`, adding scoped Inherit/Add/Replace controls for input, mapping, video tuning, audio, and MPEG-TS/output options while retaining Smart-owned hardware encoding.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.2` to `0.2.0-beta.3` in `dev`, adding conditional profile-apply restart feedback and separate advanced FFmpeg options.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.9` to corrective `0.3.6-beta.10` in `dev`, preserving scan-boundary health transitions and separating attempted throughput operations from retained numeric measurements.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.8` to corrective `0.3.6-beta.9` in `dev`, retrying complete combined captures, logging per-stream capture failures, preserving accurate first-baseline reasons, and preventing incomplete captures from creating content or throughput TTL evidence.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.7` to corrective `0.3.6-beta.8` in `dev`, bounding combined capture storage to active workers, using sufficiently sized shared memory with a safe fallback, deleting samples immediately after local analysis, and restoring persisted-token cancellation visibility.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.6` to `0.3.6-beta.7` in `dev`, separating ffprobe, content-health, and throughput TTL phases, reusing qualified Dispatcharr playback telemetry, adding per-stream retry logs and guarded statistics reset actions, and excluding locked internal M3U sources from user settings and scoring.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.5` to `0.3.6-beta.6` in `dev`, serializing analyzer entry points, adding safe stop control with completed-result checkpointing, and keeping unconfirmed dead results immediately retryable while preserving viewer-aware provider capacity.
- Validate the managed Stream Sort beta.6 upgrade after restarting Dispatcharr to load the new action dispatcher; a serial live cancellation checkpointed three completed media probes, skipped the remaining seven, and recorded no capacity deferrals.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.4` to `0.3.6-beta.5` in `dev`, adding confirmation retries for `0x0` dimensions and provisional content-health failures while preserving immutable version history.
- Advance Dispatcharr Stream Sort from `0.3.6-beta.3` to reviewed correction `0.3.6-beta.4` in `dev`, preserving immutable version history and leaving the stable channel unchanged.
- Advance FFmpeg Smart Profiles from `0.2.0-beta.1` to corrected candidate `0.2.0-beta.2` for the strict registry-update and live-runtime validation cycle.
- Validate the FFmpeg Smart managed update from recorded `0.1.0` through `dev`, preserving external state across plugin-directory replacement before successful recache, restart, and 4K pipe-input testing.
- Advance Mustarrd DVR Handoff to `0.2.13-beta.2` in `dev` for upstream dependency-audit testing; no GitHub Release or `main` publication is created.
- Rename the active Mustarrd DVR source repository to `matrix2669/Dispatcharr-Mustarrd-DVR-Plugin` without changing its plugin name, slug, or manifest directory; historical archive URLs remain valid through GitHub redirects and now resolve to exact replacement tags.
- Advance Arr Stack Connector from `0.2.0-beta.1` to released stable version `0.2.0` in `dev`, reuse its matching `main` detail manifest, and retain the beta metadata in an unindexed archive directory.
- Replace the active development listing for Dispatcharr VOD Newznab with the renamed `arr-stack-connector` slug and repository; retain the legacy detail manifest unindexed as historical metadata.
- Rename the tagged-build registry channel from `dev-test` to `dev` after controlled consumer migration.
- Keep each plugin in `dev` on its newest approved tag: beta while testing is active, otherwise the latest completed stable version whether released or not.
- Normalize the registry display names to `matrix2669 Plugins` and `matrix2669 Plugins (dev)`.
- Reconcile `dev` with the stable FFmpeg Smart entry added to `main` after the legacy channel histories diverged.

### Removed

- Retire the legacy `dev-test` channel and completed `feature/registry-workflow` branch after GitHub validation and live Dispatcharr migration.

## 2026-08-22

### Changed

- Keep Dispatcharr Stream Sort out of the stable registry because it has test tags but no approved GitHub Release.
- Advertise Dispatcharr Stream Sort `0.3.6-beta.2` only in the testing registry.
- Remove Mustarrd DVR Handoff from the stable registry while retaining it in testing.

## 2026-08-19

### Added

- Publish FFmpeg Smart Profiles `0.1.0` in the stable registry.

## 2026-08-15

### Changed

- Publish Dispatcharr VOD Newznab `0.1.16` in the stable registry.

## 2026-08-11

### Added

- Initialize the matrix2669 Dispatcharr plugin registry.
- Add the first Mustarrd DVR Handoff registry metadata.

## 2026-10-20 — FFmpeg Smart Profiles 0.2.1

- Publish the approved stable 0.2.1 plugin through this channel, retaining all
  prior FFmpeg Smart versions and every unrelated root/detail entry.
- Use the exact released tag/source and verified archive; the plugin retains
  its tested immutable runtime, so standalone adaptive release publication
  does not change the installed runtime or hardware cache.
- Review official Dispatcharr 0.32.0 contracts and isolated clean install/update;
  no live Dispatcharr refresh, update or deployment was performed.

## 2026-11-17 — Arr Stack lifecycle beta

- Advertise Arr Stack Connector `0.2.1-beta.1` on development channel for Dispatcharr 0.34 startup compatibility and recovery. Stable main remains unchanged. A clean Dispatcharr restart is required after installing this first reconciler beta.
