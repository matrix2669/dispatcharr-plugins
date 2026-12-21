# DECISIONS.md

## 2026-10-30: Prepare FFmpeg Smart shared-input beta through normal updater

**Status:** Provisional WIP; metadata on an isolated work branch only. The
operator correction requires normal Dispatcharr development-registry update
distribution; direct installation is not authorized. Prepare `0.2.2-beta.2`
from proposed source `3b7f554c0aac64391768e4920178cacd6a15da8c`, retaining
all prior versions, unrelated plugins and minimum `v0.29.0`. The tag does not
yet exist; this is not proof of a publishable archive. Runtime candidate is
`8156f96ce44c2ca0cb0360a8503f7862285b9f23`.

Decision closure: use existing dev channel and immutable new beta; never replace
a prior tag. Source integration and final exact-source/tag/archive validation
precede registry publication. If the final source changes, refresh all SHA and
source-commit timestamp fields and rerun applicable exact-revision checks.
The proposed metadata timestamp is the candidate source commit time in UTC,
not a claimed publication time. Source CI/review supplied by the parent are
accepted implementation evidence, not tag/archive or live-update evidence.

This checkpoint does not publish dev, create a tag/Release, modify stable main,
or change Dispatcharr. After separately gated publication, the managed updater
can discover and apply this version; installed-state and live behavior checks
remain separate. Revisit if source identity, runtime pin, Dispatcharr version,
archive contract or operator scope changes.

## FFmpeg Smart beta.5 publication (2026-09-21)

### Status

Registry metadata is published and validated for `dev` at
`1e55f15ba3824f85209258b6b0dd3280c554924d`; managed update and zero-viewer
live update/benchmark validation also pass. Stable `main` remains unchanged.

### Decision

Advertise immutable plugin tag `v0.2.1-beta.5` at
`a5c0777875056591e4e02c989993f43b3f43aa72`, retaining all prior history and
leaving stable `main` unchanged. The published archive, exact-source plugin
CI, wrapper CI, Dispatcharr `0.31.0` native installer checks, registry CI,
managed update, and zero-viewer benchmark checks are complete.

### Reason

The reviewed repairs require a new immutable beta so Dispatcharr can distinguish
the corrected build from beta.4; existing tags and artifacts remain immutable.

### Consequences and review trigger

Root/detail metadata must remain synchronized, use the exact tag archive, and
preserve unrelated entries. Registry publication, deployment, installation,
and live behavioral validation remain distinct decisions. Revisit this record
if the source tag, archive, wrapper pin, CI evidence, or Dispatcharr contract
changes.

### Provenance

- Plugin tag/source: `v0.2.1-beta.5` / `a5c0777875056591e4e02c989993f43b3f43aa72`.
- Wrapper tag/source: `v0.1.0-beta.4` / `913a958fd5f9edc231c49a70539a09f611fdcc5a`.
- Plugin CI: `35631536698`; tag validation: `35631993818`.
- Wrapper CI: `35633440274`; workflow definition SHA: `10a6e4b8e16b66857df3b03a7bb6d0bb88fc9929`.

## FFmpeg Smart beta.4 publication (2026-09-08)

The operator authorized development-only publication of immutable plugin tag
`v0.2.1-beta.4` at `38f7d17ca1698343cd5ca4dc82e29edb237400d2`. It vendors
`ffmpeg-adaptive v0.1.0-beta.3`, which makes benchmark diagnostic write errors
fatal and consolidates successful-run logs. Preserve beta.3 and all earlier
history; do not change registry `main`, deploy, or alter Dispatcharr core.

## Lineuparr beta.5 publication closure (2026-09-05)

The operator authorized dev publication and development-manifest update for testing. Advertise immutable v1.26.2472002-beta.5 at 45d572f16fae82b67b00b15622b65d9150126bb3. This replaces lossy normalized exclusions with case-insensitive full-name comparison, whitespace collapse, and explicit star wildcards. Retain previous beta history, unrelated entries, the existing Dispatcharr minimum and URL-import behavior. No stable registry change, GitHub Release, installation, Dispatcharr change, or GraceNoteScraper change. Upstream PR #26 stays draft pending testing and approval.

This file records significant architecture and workflow decisions for the matrix2669 Dispatcharr plugin registry.

---

# ADR-001: Keep plugin code and release ownership in source repositories

## Status

Accepted

## Date

2026-08-11

## Decision

This repository contains only Dispatcharr registry indexes and per-plugin publication metadata. Each plugin source repository owns runtime code, tests, tags, GitHub Releases, installable artifacts, and release history.

## Reason

Plugins evolve independently and need separate validation and version histories. The registry should answer only which immutable build a channel installs.

## Consequences

Do not copy plugin code or build output here. Registry changes must be reconciled with the authoritative source tag, commit, release state, and archive layout.

## Provenance

- Registry initialization: `f2c0b25`
- Original repository README

---

# ADR-002: Use `main` and `dev` as release and tagged-build registry channels

## Status

Accepted

## Date

2026-08-22

## Decision

`main` is the released Dispatcharr registry and `dev` is the continuous tagged-build registry. The legacy `dev-test` branch is replaced by `dev` after a controlled migration.

For every plugin retained in the channel, `dev` advertises its newest approved immutable tag. That may be a beta during active testing or a completed stable Semantic Version after feature or fix work finishes. A completed stable version does not require a GitHub Release and remains distinct from a released version in `main`.

If that newest tag is already the exact released version in `main`, the `dev` root index reuses the `main` per-plugin manifest. If `dev` advertises a different beta or completed-but-unreleased stable tag, it references a `dev` per-plugin manifest instead.

This follows the workspace's supported standalone metadata-registry profile: the branches are deployed registry channels, not plugin source integration branches. Short-lived work branches start from and return to only the channel they modify. Testing metadata is never promoted by merging the complete `dev` branch into `main`.

## Reason

The channel names should align with the standalone repository model while retaining a clear tagged/released split. Keeping each plugin on its newest tag avoids needless manifest removal or fallback changes between beta cycles. Reusing an identical `main` detail manifest avoids duplicate edits when no newer tag exists. A focused release publication prevents unrelated tagged but unreleased entries from leaking into `main`.

## Consequences

The `dev` branch begins from the exact legacy testing history. All testing manifest URLs and configured Dispatcharr repository URLs change from `dev-test` to `dev`. The legacy branch is deleted only after consumer verification.

## Provenance

- Legacy testing head: `1089ad8fc2b388931cc3dc5466b8674c03e9e171`
- User direction on 2026-08-22: rename the registry testing branch from `dev-test` to `dev`

---

# ADR-003: Separate completed stable versions from released versions

## Status

Accepted

## Date

2026-08-22

## Decision

Plugin tags are advertised through this repository's `dev` channel. Beta tags identify active test builds; normal Semantic Version tags identify completed feature or fix work. Neither kind of tag requires a GitHub Release.

A plugin is added to `main` only after the user explicitly approves and publishes a GitHub Release for a completed stable tag in its source repository.

A tag—prerelease-looking or otherwise—does not by itself declare stable readiness.

## Reason

Dispatcharr needs version increments to test updates, and the tagged-build channel should remain useful between beta cycles. A GitHub Release and `main` entry communicate the separate decision that a completed stable version is generally available and ready for release distribution.

## Consequences

Unreleased plugins may advance through beta and completed stable tags while remaining absent from `main`. `dev` keeps the newest approved tag for each retained plugin. Corrections use new versions; advertised tags and artifacts are never replaced.

## Provenance

- Workspace ADR-010
- Stream Sort `v0.3.6-beta.2` testing publication

---

# ADR-004: Keep the registry repository unversioned

## Status

Accepted

## Date

2026-08-22

## Decision

This repository has no `VERSION`, release tags, or GitHub Releases of its own. Channel branch commits publish independently versioned plugin metadata.

## Reason

A single registry version would compete with the authoritative version of every plugin entry without improving Dispatcharr's update behavior.

## Consequences

`RELEASE.md` describes channel publication rather than a repository release. Git history and `CHANGELOG.md` record registry changes, while plugin changelogs record plugin behavior.

---

# ADR-005: Require immutable and internally consistent manifest metadata

## Status

Accepted

## Date

2026-08-22

## Decision

Every advertised build uses an immutable semantic tag or full commit SHA. Root and per-plugin manifests must agree on identity, current version, minimum Dispatcharr version, source repository, and archive URL. Version history retains prior advertised builds and identifies the exact source commit.

Per-plugin metadata may remain in the tree after its root entry is removed. Such an unindexed manifest is archival and is not advertised to Dispatcharr.

## Reason

Moving references make installations irreproducible, and duplicated inconsistent fields can cause Dispatcharr to display or install a different build than intended.

## Consequences

Automated validation runs for both channels. Stable release approval and upstream artifact existence remain manual verification gates because structural validation cannot infer intent or readiness.

---

# ADR-006: Refresh Dispatcharr manifest requirements on every version change

## Status

Accepted

## Date

2026-08-22

## Decision

Whenever the supported, minimum, tested, or deployed Dispatcharr version changes, registry publication requires a fresh review of the matching official Dispatcharr repository revision. The review records the Dispatcharr version or tag, exact commit, repository URL, and date, then revalidates manifest fields, version comparison, archive handling, plugin layout, minimum-version behavior, and installation/update behavior.

A change to `min_dispatcharr_version` or an upgrade of the Dispatcharr validation instance triggers this gate.

## Reason

Dispatcharr owns the consumer-side plugin contract. Registry validation can become stale when Dispatcharr changes its schema, loader, extraction rules, or update behavior.

## Consequences

Agents must update repository validation and documentation when the Dispatcharr contract changes and perform an installation or update check on the new version. Publication is blocked when the matching current Dispatcharr requirements cannot be verified; cached requirements are not sufficient evidence.

---

# ADR-007: Roll back Stream Sort through immutable versions instead of package backups

## Status

Accepted

## Date

2026-08-25

## Decision

Live Dispatcharr Stream Sort updates do not create a backup copy of the installed plugin directory. The directory contains reproducible package files and no changing plugin state; mutable Stream Sort data remains under `/data` outside the package directory.

Deployments still stage and validate the replacement package, preserve installed ownership, copy the package files, restart Dispatcharr, and inspect startup behavior. If rollback is needed, install a previously advertised immutable plugin version, which restores the package files from that version.

## Reason

An installed-directory backup duplicates files already recoverable through immutable registry version history. Version rollback is the simpler authoritative restoration path.

## Consequences

Stream Sort deployment procedures must use the registry's immutable versions for package rollback. Any future change that stores mutable state inside the plugin directory contradicts this decision and requires review before publication.

---

# ADR-008: Put FFmpeg Smart scan guidance in the registry description

## Status

Accepted

## Date

2026-08-26

## Decision

Use the FFmpeg Smart root and detail manifest `description` fields to state that new installations require a hardware capability scan, updates may require a capability recheck, and a required scan temporarily causes managed profiles to bypass FFmpeg Smart and hardware acceleration in favor of basic FFmpeg stream copy.

## Reason

Dispatcharr v0.29.0 displays the registry description in the managed plugin Details page before the Update action. Its manifest contract has no plugin-specific update-warning or release-note field, and its final install/update confirmation is generic core UI. The operator requested description placement rather than a Dispatcharr core change.

## Consequences

Root and detail descriptions must remain identical. The notice appears on the Details page and registry card surfaces that render the description; it does not appear as a custom block inside Dispatcharr's final confirmation modal. Future native warning-field support can supersede this placement after an official compatibility review.

## Provenance

- Dispatcharr v0.29.0 `PluginDetailPanel.jsx` and `PluginCard.jsx` review, 2026-08-26
- Operator wording correction: new installs require a scan; updates may require one

---

# ADR-009: Publish FFmpeg Smart adaptive probing only to the development channel

## Status

Accepted

## Date

2026-08-27

## Decision

Advance only the `dev` channel's FFmpeg Smart Profiles entry from completed stable `0.2.0` to immutable beta `0.2.1-beta.1` at source commit `d95aaf649b02e23dab76f19d274cb765b75bbca6`. Point the root entry back to the `dev` detail manifest, prepend beta.1, import the previously advertised stable `0.2.0` record from `main`, preserve older beta history, and leave the stable `main` channel unchanged.

Publish the tagged build for live Dispatcharr testing of canonical adaptive probing, manual probe-window migration, and profile-update browser-refresh guidance. Deployment authorization covers the development registry and live test instance only. It does not authorize a GitHub Release, distributable ZIP, stable registry update, or source-branch promotion.

## Reason

The wrapper and plugin beta tags are immutable, locally validated, and archive-verified. The user explicitly approved beta tagging and deployment so representative HDHomeRun sources and the deterministic CSPAN3 HE-AACv2 delayed-metadata edge can be validated through the actual managed profile path before broader publication.

## Consequences

Dispatcharr instances configured with the `dev` registry can discover and install `0.2.1-beta.1`. The root and detail manifests must agree on the exact tag, commit, URL, and minimum version while preserving stable `0.2.0`, beta.11, and older immutable history. Publication is complete only after registry validation, exact remote-head verification, repository refresh, installed-version verification, profile reconciliation, and live HDHomeRun/CSPAN3 checks.

## Provenance

- Operator decision Q&A and beta deployment approval, 2026-08-27
- Plugin tag: `v0.2.1-beta.1` at `d95aaf649b02e23dab76f19d274cb765b75bbca6`
- Canonical wrapper tag: `v1.1.1-beta.1` at `ecc64244dae2c0e80761da6f16be92d95b91d29a`

---

# ADR-010: Publish the modular FFmpeg Adaptive plugin beta only to dev

## Status

Accepted; supersedes ADR-009 only for the newest development-channel FFmpeg Smart build

## Date

2026-08-30

## Decision

Advance only the `dev` channel's FFmpeg Smart Profiles entry from `0.2.1-beta.1` to immutable `0.2.1-beta.2` at source commit `3c7b07cfe2d56540cd319179ef7c0d02318d2d38`. Prepend beta.2 to the existing version history, preserve every earlier immutable build, and leave the stable `main` channel and every unrelated plugin entry unchanged.

Publish the tagged build for managed Dispatcharr validation of the modular `ffmpeg-adaptive v0.1.0-beta.1` bundle, retired HDR/10-bit settings migration, automatic HDR/10-bit policy, explicit Force SDR/deinterlace behavior, hardware cache schema transition, and Stream/Output Profile execution. Deployment authorization covers the development registry and managed test instance only. It does not authorize a GitHub Release, stable source promotion, stable registry update, manual ZIP, Stream Sort change, or branch deletion.

## Reason

The source tag is immutable, its complete archive and seven-file runtime passed local and GitHub validation, and the canonical rewrite already passed comparative actual-stream coverage. The remaining risk is integration-specific: registry extraction must preserve the modular dependency, Dispatcharr must remove obsolete UI/saved values, and the managed launcher must rebuild its cache and run real Stream and `pipe:0` Output paths.

## Consequences

Dispatcharr instances configured with `dev` can discover and update to `0.2.1-beta.2`. The root and detail manifests must agree on the exact tag, commit, URL, and minimum version. Publication is complete only after registry validation, exact remote-head and public-manifest verification, managed update, installed module/license checks, profile reconciliation, zero-viewer cache rebuild, and representative live Stream/Output checks. Stable promotion remains a separate user decision.

The historical `v0.2.0` stable exception stays unchanged while `main` advertises that inherited-wrapper build. The new runtime's MIT license resolves the licensing gate only for later source versions; it does not retroactively alter historical registry metadata.

## Provenance

- Operator authorization in Codex on `2026-08-30`
- Plugin tag `v0.2.1-beta.2` at `3c7b07cfe2d56540cd319179ef7c0d02318d2d38`
- Canonical runtime `ffmpeg-adaptive v0.1.0-beta.1` at `80d648bbb0f93c45d5a7198bd7bf9260e9febd32`
- Plugin workflow `33320334916` and clean extracted-archive validation
- Development registry commit `d6495c932cd53248ac1128b18ebe7a872d1f20f1`
  and workflow `33320510384`
- Managed repository 37 update, installed source/license verification,
  profile migration/reconciliation, schema-2 cache rebuild, and actual
  1080p/1080i/720p Stream plus `pipe:0` Output Profile validation on
  `2026-08-30`

---

# ADR-011: Replace the development FFmpeg Smart beta with the corrective fidelity build

## Status

Accepted; supersedes ADR-010 only for the newest development-channel FFmpeg Smart build

## Date

2026-08-30

## Decision

Advance only the `dev` channel's FFmpeg Smart Profiles entry from
`0.2.1-beta.2` to immutable corrective beta `0.2.1-beta.3` at source commit
`dd54d4cc82a454135c4eb3b75eeeb5eb48713fe6`. Prepend beta.3 to the existing
version history, retain beta.2 and every earlier immutable build, and leave
stable `main` plus every unrelated plugin entry unchanged.

Publish the tagged build for managed validation of
`ffmpeg-adaptive v0.1.0-beta.2`: the cache policy must become stale, the
operator must rebuild with zero viewers, and representative 1080p, 1080i,
720p, finite `pipe:0`, and overlapping multi-GPU paths must pass. Deployment
authorization covers the development registry and managed test instance only.
It does not authorize a GitHub Release, manual ZIP, stable source promotion,
stable registry update, Stream Sort change, or branch deletion.

## Reason

Canonical wrapper comparison proved that beta.1's capacity benchmark did not
match runtime hardware decode and could under-report capabilities. The
corrective beta uses the same hardware path for benchmark and runtime, applies
the measured per-device low-power policy, ties capacity to the measured
accelerator/codec pair, and gives upper-bound scans a deadline. The plugin's
workflow and exact tag archive pass, so the remaining risk is the managed
update, stale-cache transition, and live installed behavior.

## Consequences

Dispatcharr instances configured with `dev` can discover and update to
`0.2.1-beta.3`. The root and detail manifests must agree on the exact tag,
commit, URL, and minimum version while preserving the full history. Managed
starts use the existing degraded stream-copy path until the fresh hardware
rebuild succeeds. Publication is complete only after registry validation,
exact remote and public-manifest verification, managed repository 37 update,
installed source/license checks, cache rebuild, actual-stream and scheduler
checks, and final viewer/process cleanup.

## Provenance

- Operator authorization in Codex on `2026-08-30`
- Plugin tag `v0.2.1-beta.3` at
  `dd54d4cc82a454135c4eb3b75eeeb5eb48713fe6`
- Canonical runtime `ffmpeg-adaptive v0.1.0-beta.2` at
  `4df6c12e395187fc0080f858685a3c6ebd7a8c42`
- Plugin workflow `33333007420` and clean extracted-tag archive validation
- Development-registry commit
  `50489521b1b6350bc95f300ceaf77a8bb7c372da` and workflow `33333093699`
- Managed repository 37 beta.2-to-beta.3 update, exact installed runtime and
  MIT notice, idempotent profiles, valid VAAPI/HEVC 18/14 cache with confirmed
  rejection at 19/15, decoded-frame actual-stream matrix, overlapping both-GPU
  scheduler pass, cleanup, and final process audit on `2026-08-30`

---

# ADR-012: Publish the Lineuparr excluded-aliases beta only to dev

## Status

Accepted

## Date

2026-09-04

## Decision

Add Lineuparr `1.26.2471558-beta.1` only to the `dev` registry. Advertise immutable source tag `v1.26.2471558-beta.1`, which dereferences to the validated fork `dev` composition at `f03ea7e1746e48640c94028758ba3325d0ceef62`. Create a development per-plugin manifest, preserve every unrelated root entry, and leave registry `main` unchanged.

The source composition is current upstream `main` plus the isolated `feature/excluded-aliases` implementation and a separate fork-only beta metadata branch. Publication does not authorize a fork GitHub Release, stable registry entry, managed Dispatcharr refresh, installation, or deployment.

## Reason

The operator wants to test denied M3U matches through the managed plugin workflow before proposing the Lineuparr schema and matcher change upstream. The immutable beta tag makes that exact composition reproducible, and the incremented synchronized version lets Dispatcharr distinguish it from upstream `1.26.2421451`.

## Consequences

- Development users can discover the beta from `matrix2669 Plugins (dev)`.
- Root and detail manifests identify the exact tag, commit, version, archive, author, license, icon, and upstream minimum Dispatcharr version.
- Upstream remains the stable Lineuparr source; the plugin stays absent from registry `main`.
- A correction requires a new immutable beta version and tag; the existing tag and metadata must never move.
- Managed installation and behavior validation remain separate, explicitly authorized work.

## Provenance

- Operator authorization dated `2026-09-04`: add the composed Lineuparr excluded-aliases build to the Dispatcharr development manifest
- Source tag: `v1.26.2471558-beta.1`
- Source commit: `f03ea7e1746e48640c94028758ba3325d0ceef62`

---

# ADR-013: Advance the Lineuparr development entry for generated lineup imports

## Status

Accepted

## Date

2026-09-04

## Decision

Advance Lineuparr in the `dev` registry from `1.26.2471558-beta.1` to `1.26.2472002-beta.1`. Advertise immutable source tag `v1.26.2472002-beta.1`, which dereferences to the validated fork `dev` composition at `2d13dee93d3d8695662a9e94c9236911718ea34d`. Preserve `1.26.2471558-beta.1` as the next version-history entry and leave registry `main` unchanged.

The new source composition adds persistent generated-lineup URL import while retaining channel-scoped `excluded_aliases`. Publication does not authorize a fork GitHub Release, managed Dispatcharr refresh, installation, or deployment.

## Reason

The operator requested the generated-lineup URL feature in the existing development composition and asked that the manifest advertise it. A new immutable tag and increasing version are required because an advertised tag cannot move and Dispatcharr must distinguish the update from the prior beta.

## Consequences

- Development users can discover the generated-lineup importer through `matrix2669 Plugins (dev)` after publication.
- The root and detail manifests must identify the exact new tag, source commit, version, archive, icon, and existing minimum Dispatcharr version.
- The prior beta remains immutable and available in retained detail-manifest history.
- Stable `main`, unrelated plugins, deployment, and upstream contribution state remain unchanged.

## Provenance

- Operator authorization dated `2026-09-04`: merge the generated-lineup URL importer into LineupARR `dev` and update the manifest
- Source tag: `v1.26.2472002-beta.1`
- Source commit: `2d13dee93d3d8695662a9e94c9236911718ea34d`

---

# ADR-014: Publish generated-lineup result feedback as sequential beta.2

## Status

Accepted

## Date

2026-09-04

## Decision

Advance Lineuparr in the `dev` registry from `1.26.2472002-beta.1` to `1.26.2472002-beta.2`. Advertise immutable source tag `v1.26.2472002-beta.2`, which dereferences to the validated fork `dev` composition at `251120aa51d67e555f9c9fba73244c461627c6ec`. Retain both earlier betas in version history and leave registry `main` unchanged.

The new composition adds explicit generated-lineup action outcomes while retaining the existing URL importer and channel-scoped exclusions. Publication does not authorize a fork GitHub Release, managed Dispatcharr refresh, installation, or deployment.

## Reason

The current Dispatcharr panel substitutes a generic completion message when a handled plugin error omits `result.message`. The source fix safely mirrors import-error text for display and distinguishes newly created lineup files from refreshed files. The operator selected sequential prerelease numbering for further builds from this upstream baseline, making this update `beta.2`.

## Consequences

- Development users can discover the corrected action feedback through `matrix2669 Plugins (dev)` after publication.
- Root and detail manifests must identify the exact beta.2 tag, source commit, archive, icon, and unchanged minimum Dispatcharr version.
- Both earlier Lineuparr betas remain immutable and available in retained detail-manifest history.
- Stable `main`, unrelated plugins, deployment, and upstream contribution state remain unchanged.

## Provenance

- Operator authorization dated `2026-09-04`: merge the generated-lineup result feedback into LineupARR `dev`
- Source tag: `v1.26.2472002-beta.2`
- Source commit: `251120aa51d67e555f9c9fba73244c461627c6ec`

## Beta.3 publication (2026-09-04)

### Follow-up beta.4 decision

The operator approved the plugin-only stable Lineup from URL workflow and next sequential beta. Publish `v1.26.2472002-beta.4` at `cc60a45beb2edc49b4a305460ec671b19093b061` to dev only. Retain older beta history and unrelated entries. Automatic saved-setting mutation is replaced by an explicit stable selection and effective Exact matching. No Dispatcharr change, installation, or stable release is authorized.

The operator requested dev publication and a manifest update for import confirmation and automatic active-lineup selection. Advance only Lineuparr to immutable `v1.26.2472002-beta.3` at `7e76a8bae6231c87255b7c447f232aac67c17c45`. Preserve all earlier versions and unrelated entries. Source and archive checks passed; installation remains separately scoped. This continues the sequential beta policy on the same upstream baseline.

## Mustarrd DVR zero-handoff beta.3 publication (2026-10-09)

**Status:** Accepted. The operator approved source `dev` integration and publishing scoped beta `0.2.13-beta.3` through existing registry `dev`, correcting the obsolete `dev-test` route. Advertise immutable tag `v0.2.13-beta.3` at `c5adaf5215daba6ea7211c9a5257b4f2beb8237f` only after exact-source CI, disposable official Dispatcharr installer/loader validation, full regression tests and independent review pass. Root/detail versions, URLs and commit metadata must agree; preserve every prior version and unrelated entry. No stable promotion, GitHub Release, live installation, or production-readiness claim is authorized. The source’s dependency audit remains open. Revisit if tag identity, archive, runtime contract or validation changes.

Publication evidence: source tag CI `37870578514` and registry CI `37870739628` passed; registry metadata reached `dev` at `477689a7eda3f2120a133dd119fdc6a8f6191fa3`. Public root/detail manifests match, and all historical/unrelated entries are preserved. This closes the publication gates above while retaining the production dependency and live-installation limitations.

## 2026-10-20: Release-backed FFmpeg Smart 0.2.1 publication

The operator approved finishing promotion and release. Publish only FFmpeg
Smart Profiles 0.2.1 in this channel after its normal GitHub Release, package,
checksum, immutable archive and exact source commit are verified. Preserve
historical tags/versions, unrelated plugins and the v0.29.0 compatibility floor.

The plugin's source is 7f5b775d3b1cea71ed5931416e10b82fd9c445bd; its runtime stays pinned
to 913a958fd5f9edc231c49a70539a09f611fdcc5a. Standalone adaptive 0.1.0 does
not require downstream rebundling. Current source compatibility was reviewed
against official Dispatcharr v0.32.0 c52bf87acb7ff2d787d6dcfb9fe3d39999585912,
compared with v0.31.0 bcbb68c4f054ee56383a41604cfcd7302b85da66.
Registry/install/version APIs are unchanged. Profile lock changes are already
respected by the plugin. Isolated official-installer clean extraction/update
checks substitute for live actions expressly excluded by the operator; this
record does not claim a live stable install or deployment.

The old v0.2.0 no-Release exception is retired for current publication, retaining
its historical provenance. The normal stable GitHub Release requirement applies.
Dev retains its own detail manifest because adding stable 0.2.1 while preserving
beta history is a substantive history update, not a duplicate no-op. Registry
main is updated independently and never receives the complete dev catalog.

Standards review found no conflict: the workspace revision adds documentation
continuity rules, without changing manifest contracts or release authority.
Record terminal CI and public root/detail identities in the publication report.

## 2026-10-21: DVR independent padding beta publication

The operator approved the next DVR beta, plugin side only. Fresh source refs have
latest v0.2.13-beta.3; the new options use the next minor feature beta 0.3.0-beta.1.
Publish only immutable source tag/archive on registry dev after exact-source CI,
package verification and independent review. The source workflow uses dev; legacy
registry dev-test migrated to dev, and no new channel is needed. No Release,
stable main, installation or recording action is authorized. Existing schedules
and Mustarrd source/service/config/API remain unchanged.

Compatibility refreshed against official Dispatcharr v0.32.0
`c52bf87acb7ff2d787d6dcfb9fe3d39999585912` and v0.31.0
`bcbb68c4f054ee56383a41604cfcd7302b85da66`; affected registry/install/version APIs,
layout and numeric defaults are unchanged, loader change is logging only. Source
exact-package tests cover clean install, beta3 overwrite and loader/default merging
on both with framework/database stubs. This does not claim a live install.

Reviewed central standards diff from 9dcd9b79… to 687a86e5… against complete registry
AGENT/DECISIONS/BRANCHES/RELEASE and manifest/validator contracts: lifecycle gating,
approval continuity, exact-SHA validation and durable workspace checkpoints require
scoped process guidance updates, no metadata behavior change. AGENT is aligned;
no contradiction remains. Existing release authority and unrelated entries are
preserved. Decision closure establishes explicit version/channel/scope, immutable
history preservation and pending live validation without needing chat context.


## Beta.2 publication gate completed — 2026-10-30

Owner explicitly approved completing plugin publication and pushing workspace
documentation to main. Publish only Smart beta.2 on dev; do not directly install
or modify Dispatcharr, saved profiles, global defaults or running media. This
supersedes the preceding WIP preparation restriction. Source dev and immutable
v0.2.2-beta.2 tag resolve to 3b7f554c0aac64391768e4920178cacd6a15da8c;
full source CI41085032947 passed. Reconciliation changed governance/CI dispatch
only; packaged runtime is byte-identical to the independently accepted candidate.
Official Dispatcharr0.33.0 installer functions passed isolated clean extraction,
stable0.2.1 overwrite, imported Plugin.version, executable repair and all pinned
runtime hashes. This is a filesystem/import test, not a live managed DB update.
Exact tag zip SHA256: 93134cc3b391b01bd747fd792f9f82e1f9b859aa63a79d771e7574a792d8bb2c.
Minimum0.29.0 remains unchanged. Preserve historical versions and unrelated
entries; installed version stays0.2.2-beta.1 pending operator update. Registry CI
and public readback are publication acceptance evidence recorded in workspace.

## FFmpeg Smart beta.3 updater publication — 2026-10-30

Owner explicitly requested beta.3 in the development manifest for installation
through Dispatcharr's update process. Publish the independently accepted exact
source b3f11557887b7e7388d3589a87646a049fe5d586, immutable tag v0.2.2-beta.3.
Full source CI41091130641 and runtime CI41090068901 passed. Keep minimum0.29.0
and all immutable history/unrelated entries. No direct install or profile action.
The package contains the accepted generic text-field/alias policy, automatic
shared input and fixed plugin guards; no additional runtime changes.
The source tag retains its preparation-era changelog label; a source documentation
follow-up records publication without moving the immutable tag or altering code.

## FFmpeg Smart beta.4 publication — 2026-10-30

The owner requested publication after opaque-TS Auto detection passed review and
588 startup tests. Publish only beta.4 on dev, sourced from immutable tag
v0.2.2-beta.4 at66f4a620ac8682dcd2d6161ee16d327b8bb81dc1. This contains the
reviewed canonicalbb834684 runtime and unchanged plugin policy; the final commit
only completes release documentation. Preserve minimum0.29.0, historical
versions and unrelated plugin entries. Installation remains operator-owned via
Dispatcharr Update. Stable registry/main, Releases and deployment are excluded.


## FFmpeg Smart beta.5 local downstream preparation — 2026-11-13

The owner clarified that canonical source dev alone does not update Dispatcharr.
Prepare local source pin/version and root/detail manifest changes, with tests.
No additional repository publication, tag, channel integration, live profile or
installed-plugin change is authorized yet. Preserve this explicit local-only
boundary over routine checkpoint-push instructions.

The proposed next unused plugin version is 0.2.2-beta.5, pinning reviewed canonical
fd6c400d49cff305df7c41a4149d2f00b80355bb. The proposed immutable source tag is
v0.2.2-beta.5; it does not yet exist remotely. Registry metadata must record the
exact local plugin candidate and use the planned tag URL, keeping all prior
versions and unrelated plugin entries unchanged. Do not advertise this prepared
metadata until specific approval, exact source CI, immutable tag verification
and inspection/digest of the actual advertised remote archive. A locally built
archive validates candidate contents but is not evidence for a future remote URL.

Keep minimum Dispatcharr v0.29.0 unchanged, with no new supported/tested/deployed
version or live instance involved. Stable/main publication and direct deployment
remain excluded. Installation and live channel 505 playback acceptance remain
separate from source, tag and registry publication.


## Smart beta.6 local composition and explicit-mode correction — 2026-11-13

The owner requests local repair/preparation after beta.5 rejected the valid
resample-plus-normalization graph and after saved text was applied despite the
UI selecting Use FFmpeg Smart defaults. Prepare the next unused beta.6 with the
exact corrected canonical source and plugin UI-mode fix, then a focused
root/detail registry candidate. Explicit Inherit must ignore dormant text;
Add and Replace retain their expected selected behavior and saved text is not
erased. Canonical expert CLI behavior remains a separate contract.

Keep all beta.5 and older immutable history, unrelated plugins and minimum
Dispatcharr v0.29.0. No canonical/plugin/registry push, source integration, tag,
channel advertisement, installation, live-profile action or deployment is
currently authorized. A local candidate reference is preparation only; later
publication requires specific approval, exact CI and source/tag/archive checks
in canonical→plugin→registry dependency order. Do not claim an unpublished
future tag URL has been verified or that a locally tested package is installed.

## Local Smart beta.7 candidate — 2026-11-15

Prepare beta.7 registry metadata against plugin commit
`d6ca5571b14a7cfd896f34a9e30e5e5178cb2bfd` and the future immutable tag.
The actual archive is unavailable and its checksum is not asserted. Verify the
source and exact plugin commit, tag, archive and required CI before publication.
No registry channel or installed plugin changes are authorized in this phase.

## Arr Stack lifecycle beta — 2026-11-17

Owner requested next beta promotion and manifest update. Publish only `0.2.1-beta.1` at `88d7ee6f6952a58c9915ad71485d78ebeb751a2b` after exact candidate validation and immutable tag verification. The source has no GitHub Actions workflows; run its complete prescribed local/Linux validation and preserve the evidence rather than claiming remote CI. Registry CI remains mandatory. Official Dispatcharr v0.34.0 `3e322c537f26207bf219aa5b4beaa69d3f5f19a4` refreshed: API zipball archives, nested plugin.py discovery, host-selected key (0.33 underscore, fresh 0.34 hyphen; managed updates retain existing key), managed config retention and differing-beta update detection are compatible. Minimum v0.29.0 remains unchanged. Development generated GitHub archives follow the owner-approved no-separate-download-verification workflow; stable release artifacts still need full verification. No stable Release, main update or live deployment.


## 2026-11-17 — Primary standards and standalone documentation ownership

The owner clarified that workspace is the primary instruction source: check for changes before substantive project work and reconcile updates into the current project. Contradictions must be brought to the owner, then the repository instructions, workspace standards, or both corrected as necessary. This supersedes earlier guidance allowing unchecked pinned standards during ordinary standalone work and any interpretation requiring a workspace-main status checkpoint for every standalone result.

Standalone instructions, decisions, branch records, changelogs and status belong in the owning repository. Workspace documentation synchronization applies only to workspace-owned work and upstream-fork sidecars. Consuming workspace standards does not create workspace ownership of project records. The withdrawn Arr Stack status draft is not part of this correction. Publication, integration, tags, deployment and branch deletion remain subject to their separate authorization and validation gates. Historical decision entries remain as provenance, superseded on these two points.

Independent review cleared the central standards and source-skill ownership correction. The affected standalone project fingerprints are reconciled to that reviewed local standards candidate; this does not assert remote publication or authorize it.

## Stream Sort PostgreSQL beta — 2026-12-20

The operator specified Stream Sort `0.4.0-beta.1` for the dev registry because the PostgreSQL migration is a significant change. The beta targets Dispatcharr 0.34.1, the version exercised for this migration, and points to an immutable source tag. Keep all previous version entries. The event-only probe policy is still awaiting implementation.

## Mustarrd DVR Handoff 0.3.0-beta.2 — 2026-12-20

The owner approved both reviewed source commits for `dev` and the immutable
`v0.3.0-beta.2` tag for this testing channel. Use the existing DVR slug and
`dev` detail URL, retain beta.1 and every earlier version, and preserve
`v0.29.0` as the minimum. The two newer Dispatcharr versions are validation
targets. The fixes require no new host API. Recheck the tag, update path
and compatibility if the source or host contract changes.

This applies ADR-002, ADR-003, ADR-005 and ADR-006. It grants no stable
publication or live installation. The source project's production dependency
audit remains open.
