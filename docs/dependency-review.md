# Dependency review — 2026-11-25

## Audit scope

`npm audit` reports zero known vulnerabilities in the current lockfile, including
development dependencies. CI runs `npm audit --audit-level=moderate` on Node.js 24
and 26 and fails for moderate or higher findings.

Audit results describe the advisories available at the time of the check. They do
not cover the project's Python packages or every possible defect in the app.
Review the complete npm tree when changing dependencies: `--omit=dev` excludes
Monaco and DOMPurify even though their code is bundled into the editor.

## Removed packaging dependency chain

The previous audit reported 15 moderate package findings, all propagated from
the [minimatch pattern amplification advisory](https://github.com/isaacs/minimatch/security/advisories/GHSA-g3hv-75wg-m249)
through Electron Builder. These were affected packages in one dependency chain,
not 15 separate advisories.

The 2026-11-02 review checked Electron Builder 26.18.0. Its dependency tree
contained affected minimatch versions. npm proposed downgrading Electron Builder
to 20.23.1. Forcing minimatch 11 across older consumers would change their API
contract.

Installer distribution is deferred until the installer and its updates can be
code-signed; meanwhile Keywright is developed and tested from source. Electron Builder and its transitive dependencies have therefore been
removed from `package.json` and the lockfile. The packaging configuration,
`pack`, `dist` and `release` commands, and installer metadata script were removed
with them. The source app, renderer build and tests do not use these tools.

The obsolete installer update client, `electron-updater`, has also been removed.
The welcome screen provides source update instructions for Git clones and ZIP
downloads. No updater service runs in the app.

The audit runs on the full remaining tree. No advisories are suppressed and no
dependency overrides were added for minimatch. Reintroducing packaging requires
a new dependency review and checks of the packaged app, signing and update path.

## Editor dependencies

The lockfile uses Electron 45.6.1 and Playwright 1.65.2. The recorder and the UI
test runner share one `playwright-core` copy. The recorder uses private Playwright
APIs. The regression suite exercises real recording, locator picking and replay
with the Browser library after an upgrade.

DOMPurify is pinned to 3.5.1, newer than 3.5.0, the patched version listed in
[GHSA-hrxw-jjj6-2g2j](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j).
Monaco imports a vendored sanitizer, so updating the npm dependency alone would
leave that copy in the editor. The build replaces the vendored import with the
pinned package. `editorBuild.test.js` inspects the actual bundle inputs to verify
the replacement. See [Architecture](architecture.md#build-and-packaging).

## Verification

On 2026-12-07 Electron 45.6.1, Playwright 1.65.2, Monaco 0.58.0, DOMPurify 3.5.1,
Biome 2.6.10 and Browser library 21.1.0 were checked together on Node.js 24.16.0
and Python 3.13.14: a clean `npm ci` installed 27 packages, the complete audit and
`npm audit --omit=dev` reported zero findings, 27 packages had verified registry
signatures, both example Browser tests passed, and the regression suite passed 433
Node and 37 desktop UI tests with zero skips. Playwright 1.65.2 changes only its
bundled `cross-spawn` and the trace viewer bundle; its Chromium build is the same
as 1.65.1. The Electron executable was compared with the official archive and
scanned with Defender, see
[Troubleshooting](troubleshooting.md#antivirus-detects-electronexe).

The Windows checks for Keywright 0.7.1 passed on 2026-12-07 on Node.js 24.16.0 and
Python 3.13.14, with DOMPurify 3.5.0: a clean `npm ci` installed 27 packages, the
complete audit and `npm audit --omit=dev` reported zero findings,
`setup.bat --check --no-pause` passed, both example Browser tests passed, and the
regression suite passed 433 Node and 37 desktop UI tests with zero skips.

The Windows checks for Keywright 0.7.0 passed on 2026-11-25 on Node.js 24.16.0 and
Python 3.13.14: a clean `npm ci` installed 27 packages, the complete audit and
`npm audit --omit=dev` reported zero findings, `setup.bat --check --no-pause` passed,
both example Browser tests passed, and the regression suite passed 425 Node and 37
desktop UI tests with zero skips.

On 2026-11-25 Playwright 1.65.1, DOMPurify 3.4.18, Biome 2.6.8 and Robocop 9.4.0 were
checked together: a clean `npm ci`, an audit with zero findings, verified registry
signatures, and the regression suite with 411 Node and 35 UI tests passed and none
skipped, after installing the Chromium build this Playwright needs. The CodeQL action
4.39.4 is pinned to the commit of its tag.

The Windows checks for Keywright 0.6.0 passed on 2026-11-21 on Node.js 24.16.0 and
Python 3.13.14, with Electron 45.2.1, Playwright 1.65.0, DOMPurify 3.4.17
and Robocop 9.3.0.

- A clean `npm ci` installed 27 packages. The complete audit and
  `npm audit --omit=dev` both reported zero findings.
- `setup.bat --check --no-pause` passed the prerequisite checks. Robot Framework
  ran both Browser tests in the example successfully, with Keywright's shared
  browser cache (`PLAYWRIGHT_BROWSERS_PATH`) as the app's own runs use it.
- `npm.cmd run test:regression` passed 309 Node tests and 33 desktop UI tests
  with zero skips and no retries. It includes the recorder integration and Browser
  replay, the editor sanitizer check, process shutdown, the debugger protocol,
  JSON persistence and Source Control workflows using temporary Git repositories.
- The Verify workflow passed on Node.js 24 and 26 for the merged changes.
