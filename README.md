# Plugin Steward

English | [中文](README.zh.md)

A DSH Web plugin that adds a **Plugin Steward** tab to the running Plugins page.

## Features

- Search installed profile bundles by title, package name, description, or component name.
- Sort by name, enabled state, or update availability.
- Switch a whole bundle on or off, or switch one of its loader rows independently.
- Check npm registries and GitHub Releases for newer releases, and mark affected bundles
  with **Update available**.
- Show live progress while an update runs: the current step, elapsed time, the newest pnpm
  line, and a short log tail.
- Update an exact new version. If preflight, download, install, or activation fails, the Host
  restores the previous version and keeps a recovery journal for an interrupted process.
- Self-update from a GitHub install: Plugin Steward installs the new tag **in place**, without
  removing the running plugin, so a failed self-update cannot leave it deleted.
- Preserve the bundle's enabled/disabled state across an update and report when a restart is
  required.
- Chinese and English interface copy.

## Usage

1. Open **Plugins** in the sidebar.
2. Select the **Plugin Steward** tab.
3. Search, sort, and filter the installed bundle list.
4. When a bundle has an update, select **Update to vX.Y.Z**. Progress and the result appear on
   the card.

## Update and rollback

The update flow is:

1. Confirm from the update cache that the selected version is still `latest`.
2. For registry packages, probe the exact tarball on each candidate registry before touching
   the profile. If no registry can serve it, fail with `network` and leave the old version
   installed.
3. Write a recovery journal (`.plugin-manager/steward-pending-update.json`) and start a
   persisted job. The tab polls `GET /dsh-plugin-steward/update/status` for the current step,
   elapsed time, the newest pnpm line, and a short log tail.
4. For an ordinary bundle, remove the old bundle. For Plugin Steward's own GitHub self-update,
   skip this step: install the new tag in place, without removing the running plugin.
5. Install the exact new version, preserving the previous enabled state. Each registry gets a
   bounded attempt; a stalled run is cancelled through the plugin manager instead of waiting
   for its ten-minute silence timeout.
6. Verify the installed version and clear the journal.
7. If any step fails:
   - if the old version is still installed, return `failed` with `keptVersion`;
   - otherwise reinstall the old version and return `rolled-back`;
   - if the reinstall also fails, keep the journal and return `rollback-failed`.

Every result is one of `updated`, `restart-required`, `failed`, `rolled-back`, or
`rollback-failed`. A failed rollback reports the old version and requires a manual reinstall
from the official Plugins page.

If the process exits between removal and installation, the next start reads the journal and
reinstalls the previous version automatically before offering another update. The journal is
kept for seven days and is cleared once the profile is back in a known-good state.

A removal that DSH reports as `restart-required` is a deferred success, not a failure: the
new version is still installed, and the result is `restart-required`. The running process
keeps the old code until DSH restarts. The restart reason is included in the result and in
the per-stage diagnostics.

On failure, the tab keeps a persistent failure panel showing the error code, the reason
returned by the update service, the rollback status, and optional stage diagnostics. The
reason can be copied for a bug report. Failed results include a top-level `reason`, a
`failure` object with the original error, and `rollbackReason` when rollback failed.

> Ordinary updates use the official plugin manager's remove-then-install flow because a live
> profile with HMR refuses to install over an existing dependency (`already-installed`).
> Self-update is the exception: its Git spec cannot be matched to the existing dependency
> name, so the manager updates that dependency in place. After a successful ordinary update,
> the bundle rejoins the end of the profile bundle list, which can change configuration
> precedence.

## Update sources

- npm registry packages compare their registry's `latest` dist-tag. A newer target is offered
  only when DSH's `pluginManager.listVersions` reports that it declares a bundle and is
  compatible with the running DSH; incompatible or non-bundle releases are not advertised.
- Registry lookups follow DSH's configured registry plan. Public registries use the fast
  metadata path followed by the compatibility check; private or unknown registries are read
  through DSH's authenticated `listVersions` (`pnpm view` in the profile), so `.npmrc`
  credentials and proxies apply.
- Explicit GitHub package sources compare the latest GitHub Release whose tag is a SemVer
  version. The update installs that release tag as an exact Git spec and rolls back to the
  old version's tag (or the original commit for a pinned source).
- GitHub release assets are not downloaded; the release tag is installed.
- Public GitHub repositories work without credentials. For a private repository or higher
  rate limits, set `GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_PAT` in the Host environment. The
  token is used for `api.github.com` release lookups and for an authenticated API tarball
  preflight that does not follow redirects to codeload. The Git install itself still needs
  Git credentials configured for the Host.
- Local paths, `link:`, GitHub sources without a SemVer release, tarball installs, and read-only
  bundles are not auto-updated. Plugin Steward itself is auto-updated only when it is installed
  from a GitHub source.
- Installs pass `expected: { name, version }` to `pluginManager.installBundle`, which checks
  package identity, version, and DSH compatibility; a failed install triggers rollback. If
  the files install but activation fails, the result is reported as failed, not as success.
- Changes that need a DSH restart are reported as `restart-required` instead of claiming the
  new code is already live.

## Host routes

The browser half uses the generated `pluginManager` Remote namespace for inventory and
enablement. The Host half adds two same-origin routes:

- `GET /dsh-plugin-steward/updates` — cached npm/GitHub Release comparison with a ten-minute
  TTL; includes a `steward.version` field for diagnostics.
- `POST /dsh-plugin-steward/update` — starts the update job (or `?wait=1` for a synchronous
  result). It preflights the target tarball, writes the recovery journal, installs the exact
  npm or GitHub Release target with bounded registry attempts, verifies it, and restores the
  old version on failure.
- `GET /dsh-plugin-steward/update/status?id=…` — the live job: current step, elapsed time,
  latest pnpm line, log tail, and the final result.

The update route requires:

- a loopback Host and a same-origin request;
- a JSON request body;
- the private `x-plugin-steward-update: 1` header;
- a target that is installed, removable, not read-only, and not this plugin;
- a target version matching the cached `latest`.

Only one update runs at a time.

## Files

- `index.js` — Host entry, cached update check, update/rollback coordinator.
- `client.js` — `plugins.tab` management view, update button, and `plugins.detail.badge`.
- `cordis.patch.yml` — inserts the Loader row.
- `locale/` — Plugin Manager display metadata.
- `icon.svg` — original artwork for the plugin inventory.

## Security

- The update route accepts only same-origin loopback requests and requires the private
  intent header.
- The target version is validated against the Host's update cache; the browser cannot choose
  an arbitrary version, registry, or GitHub ref.
- GitHub API credentials are read from the Host environment and are never returned to the
  browser; only `api.github.com` is contacted.
- Updates and rollbacks call the official `pluginManager` service, so compatibility checks,
  build-script approval, and the profile write lock still apply.
