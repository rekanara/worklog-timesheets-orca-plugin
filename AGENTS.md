# AGENTS.md

Rules for anyone (human or AI agent) changing, tagging or releasing this repository.

Worklog is an Orca plugin (`rekanara.worklog`) that turns notes written by coding agents, plus the
user's own Git commits, into a timesheet with monthly reports. It is a **community plugin**: it
lives in this repository and is listed in the Orca plugin directory by its version tags. It is not
added to `stablyai/orca-plugins`; that repository only accepts plugins Stably maintains.

## Layout

| Path | What it is |
| --- | --- |
| `orca-plugin.json` | Manifest. The **only** place the version number lives. |
| `worker/main.mjs` | Trusted worker: collects notes and commits, stores entries, builds reports and backups. |
| `panel/index.html` | Sidebar panel (plain HTML/JS, no build step). |
| `test/worker.test.mjs` | Tests for the worker, run against a fake Orca host. |
| `assets/` | Icon (256×256) and the 1280×800 picture used as both cover and screenshot. |

No build step and no dependencies. Keep it that way unless there is a real need.

## Develop

```sh
node --test test/*.test.mjs          # must pass
orca plugin validate .               # must print no errors and no warnings
orca plugin dev load .               # rerun with the --approve <fingerprint> it prints
orca plugin dev request . worklog.month '{"month":"2026-11"}'
orca plugin logs local.worklog
```

## Rules that must not break

- **Never lose a note.** A file in `.worklog/` is deleted only after its entry is saved. If saving
  fails, the entries are taken back out of memory and the files stay for the next scan.
- **Never commit `.worklog/`.** The worker adds it to `.git/info/exclude` (local only, never
  committed) when `hideFromGit` is on. Never write to `.gitignore` or any other tracked file.
- **One client's work never reaches another client's report.** `worklog.export` with a
  `projectId` filters in the worker, not only in the panel. The panel list must show exactly
  what the report holds: keep the panel's `shown()` and the worker's `visible()` in step.
- **Restore only adds.** `worklog.restore` never overwrites or deletes. It skips entries whose id
  (or, for commits, hash) is already present, and passes every entry from the file through
  `cleanEntry()`. A backup file is untrusted input.
- **Validate before changing.** A request handler checks all of its input before it changes an
  entry, so a bad request changes nothing.
- **Orca's project wins.** A project learned for a repository (`meta.repoProjects`) is used only
  when the workspace has no Orca project.
- **Panel: never declare a top-level `orca`.** `window.orca` is a non-configurable global; a
  top-level `const orca` is a SyntaxError that leaves the panel blank. Use `window.orca.plugin`.
- **Only read local workspaces.** Workspaces on SSH or paired hosts are skipped.
- **No tracking, analytics or network calls.** Only local `git` is run, with an argument array.
- **No minified or obfuscated code** (this is required by the Orca listing policy).
- **Keep access small.** Adding a capability, panel, command or a higher `execution` makes every
  existing user approve the update again. Do it only when it is needed, and say so in the
  release notes.
- **`engines.orca` must cover every host method we call.** `orca plugin validate` warns when it
  doesn't. Either raise `engines.orca` or guard the call with `orca.host.has('<method>')`.
- **Stored data stays readable.** Entries live under `entries:YYYY-MM`, the rest under `meta`.
  A new field must be optional, and older entries without it must keep working.
- **No stored value may pass 256 KiB.** Orca refuses it (`value exceeds 262144 bytes`) and every
  save fails from then on. A month is split by `splitParts()` into `entries:YYYY-MM`,
  `entries:YYYY-MM:1`, …; anything else that grows (like `meta.seenCommits`) needs a cap.

## Branches and commits

- `main` is always releasable. Work on a branch (`fix/…`, `feat/…`, `chore/…`) and merge it into `main`.
- Use Conventional Commits: `fix(panel): …`, `feat(worker): …`, `chore(release): v1.2.0`.
- Agents: commit only when asked. **Never push, tag or publish a release unless the user
  explicitly asks for it.**

## Versioning

Use SemVer (`MAJOR.MINOR.PATCH`) in `orca-plugin.json`. Tags are `vX.Y.Z` and always equal the
manifest version.

| Change | Bump |
| --- | --- |
| Bug fix or text change, no new access | PATCH |
| New feature, new setting, or raising `engines.orca` | MINOR |
| New capability, panel or command, a higher `execution`, or removing or renaming a setting or request | MAJOR (MINOR while below 1.0.0) |

Released versions never change:

- Never move, delete or re-push a tag that has been pushed.
- Never reuse a version number. If a release is broken, ship the next PATCH.
- Orca installs the newest `vX.Y.Z` tag and pins the exact commit. A tag that points somewhere
  else breaks every install pinned to it.

## Release checklist

Run from a clean `main` that is up to date with `origin/main`.

1. **Check:** `node --test test/*.test.mjs` passes and `orca plugin validate .` prints no errors
   **and no warnings**. Load the plugin with `orca plugin dev load .` and try, in a real
   workspace: an agent note being collected, adding and editing an entry, the project filter,
   a Markdown and a CSV export, and a backup restored into the same Orca (it must add nothing).
2. **Screenshot:** if the panel looks different, render a new `assets/screenshot-panel.png`
   (1280×800, real panel with demo data) and keep `cover` and `screenshots` pointing to it.
3. **Bump:** set `version` in `orca-plugin.json` to the new version, then commit it on its own:
   ```sh
   git commit -am "chore(release): vX.Y.Z"
   ```
4. **Confirm the tag matches the manifest:**
   ```sh
   V=$(node -p "require('./orca-plugin.json').version")
   orca plugin release-entry .        # check version, minimumOrca and capabilities are as expected
   ```
5. **Tag that commit with an annotated tag and push it:**
   ```sh
   git tag -a "v$V" -m "v$V"
   git push origin main "v$V"
   ```
6. **Write the GitHub release notes:** list what changed for users, and call out any new access,
   a raised `engines.orca`, or a change to the stored data or the backup file.
   ```sh
   gh release create "v$V" --title "Worklog $V" --notes-file notes.md
   ```
7. **Check the listing:** https://orca.dev/plugins/rekanara/worklog-timesheets-orca-plugin. Then run
   `orca plugin install rekanara/worklog-timesheets-orca-plugin@v$V` on a clean Orca and confirm
   it installs.

## Repository

- The repository must stay public and owned by `rekanara`. The owner is the publisher, and the
  plugin id is `rekanara.worklog`. Don't add a `publisher` field to the manifest.
- It carries the `orca-plugin` topic. Keep `LICENSE` in the repository, matching `"license"` in
  the manifest (MIT).
- Don't use logos or names of agent vendors (Anthropic, OpenAI, Google) in a way that suggests
  they made or endorse this plugin.
