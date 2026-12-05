# ci-workflow

Reusable GitHub Actions workflows for Muvon repos.

Pin to `@master` — no versioning. Change behavior here, propagates to every repo.

Every job stops after 60 minutes (IndexNow after 30). Without a limit a hung job runs until GitHub ends it after six hours, and a private repo pays for each of those minutes. A job in your own workflow file needs its own `timeout-minutes`.

## What runs when

A check does not have to run on every push. This table is the rule for Muvon repos; the
sections below show the workflow lines that implement it.

| Event                              | What runs                                                         |
| ---------------------------------- | ----------------------------------------------------------------- |
| Pull request                       | Format, lint, tests on one Linux runner                           |
| Pull request merged or closed      | Nothing; the run only cancels the pull request's running jobs     |
| Push to a branch, public repo      | The same, plus Windows and macOS tests                            |
| Push to a branch, private repo     | The same as a pull request                                        |
| Nightly schedule, private repo     | Windows and macOS tests, if the branch got commits that day       |
| Weekly schedule, or a manual run   | Everything, plus beta and nightly toolchains and static musl builds |
| Release tag, private repo          | Every test, Windows and macOS included; the release waits for it  |

### Why the split

Prices per minute on Muvon's GitHub bill for December 2026: Linux $0.006, Windows $0.010,
macOS $0.062. Public repos do not pay for standard runners; private repos do, after the
plan's included amount. GitHub rounds each job up to a whole minute.

- In November 2026 the five test runners of `muvon/octomind` (Linux, Windows, macOS, beta,
  nightly) took 53% of its 40,000 CI minutes, and its two musl builds 22%. Both ran on
  every push.
- In a private repo, Windows and macOS tests on every push took about two thirds of that
  repo's Actions cost in the first five days of December 2026.

### Where a new check goes

Put a check on every push and pull request when an ordinary source edit can break it:
format, lint, the test suite on Linux.

Move a check to the schedule when all three hold:

1. It rarely fails when the Linux tests pass: another operating system, a beta or nightly
   toolchain, a static link.
2. It costs more than the Linux tests: a Windows or macOS runner, or a build of 15 minutes
   or more.
3. Finding the failure a day or a week later is acceptable.

A scheduled check must also run before a release: on the release tag, or with a manual run
(`workflow_dispatch`) of the workflow.

Use the nightly schedule for a private repo's Windows and macOS tests, and skip the run when
the branch got no commits (the `nightly` job below). Use the weekly schedule for checks that
drift with the outside world and not with the code: new compiler versions, the musl build.

A check that depends on a few files runs when those files change:
[`actions/changed-paths`](#changed-paths-actionschanged-paths).

### Nightly tests that skip quiet days

```yaml
on:
  push:
    branches: [master]
    tags: ['[0-9]+.[0-9]+.[0-9]+*']
  schedule: [{ cron: '17 3 * * *' }]
  workflow_dispatch:

jobs:
  nightly:
    name: Commits in the last day
    if: github.event_name == 'schedule'
    runs-on: ubuntu-latest
    timeout-minutes: 5
    outputs:
      new_commits: ${{ steps.count.outputs.new_commits }}
    steps:
      - id: count
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          # An hour more than the schedule's period: GitHub starts scheduled runs late.
          since=$(date -u -d '25 hours ago' +%FT%TZ)
          count=$(gh api "repos/$GITHUB_REPOSITORY/commits?sha=$GITHUB_SHA&since=$since&per_page=1" --jq length)
          [ "$count" -eq 0 ] || echo "new_commits=true" >> "$GITHUB_OUTPUT"

  test-cross:
    name: Test Suite (${{ matrix.os }})
    needs: nightly
    # `nightly` is skipped outside the schedule. A job whose need was skipped is skipped
    # too unless its condition calls a status function, hence `!cancelled()`.
    if: ${{ !cancelled() && (startsWith(github.ref, 'refs/tags/') || github.event_name == 'workflow_dispatch' || needs.nightly.outputs.new_commits == 'true') }}
    runs-on: ${{ matrix.os }}
    timeout-minutes: 60
    strategy:
      matrix:
        os: [windows-latest, macos-latest]
```

The per-push jobs of that workflow carry `if: github.event_name != 'schedule'`, so the
schedule pays for the two runners only.

### Rules for every workflow

- **Cancel on merge.** Use the `on:` and `concurrency:` header from [Rust CI](#rust-ci-rust-ciyml),
  and `if: github.event.action != 'closed'` on every job.
- **Time limit on every job**, at least twice its longest run.
- **No schedule on minute 0.** GitHub delays or drops runs scheduled at the start of an hour.
- **One job, not several short ones, on a paid macOS or Windows runner.** Three one-minute
  jobs are billed as three minutes plus three setups.
- **Only a push saves a build cache.** A cache saved by a pull request is readable by that
  pull request alone and counts against the repository's 10 GB limit.
- **No cache for `bun install`.** In the one measurement found, restoring the cache took
  longer than the install it saved ([govoel/voel#1666](https://github.com/govoel/voel/pull/1666)).

## PR Brief (`brief.yml`)

Generates PR briefs using [Octomind](https://octomind.run).

Wraps [`muvon/octomind-action`](https://github.com/muvon/octomind-action) and:

- Picks the prompt automatically based on the PR event action
  - `closed` → no brief; the job is skipped
  - `synchronize` → incremental diff between `before`/`after` SHAs
  - anything else (`opened`, `reopened`, `ready_for_review`, …) → full branch-vs-base
- Defaults to `developer` role, `ollama:glm-5.1` model, `full` comment mode
- Inherits provider API keys from caller secrets — no per-repo env wiring

### Usage

One job in each repo:

```yaml
# .github/workflows/ci.yml
on:
  push: { branches: [master, main] }
  pull_request: { branches: [master, main] }

jobs:
  brief:
    uses: muvon/ci-workflow/.github/workflows/brief.yml@master
    secrets: inherit
```

Configure once at the **organization** level (visibility "all repositories"):

- **Variable** `OCTOHUB_API_URL` — Octohub API endpoint
- **Secret** `OCTOHUB_API_KEY` — Octohub API key

Org `vars` are inherited automatically by reusable workflows; secrets are inherited
via `secrets: inherit`. Repo-level overrides also work.

### Overrides

```yaml
jobs:
  brief:
    uses: muvon/ci-workflow/.github/workflows/brief.yml@master
    secrets: inherit
    with:
      model: openrouter:anthropic/claude-sonnet-4
      comment: compact
      max_cost: '2.00'
```

### Inputs

| Input     | Default              | Description                                |
| --------- | -------------------- | ------------------------------------------ |
| `role`    | `developer`          | Octomind role                              |
| `model`   | `ollama:glm-5.1`     | Model override                             |
| `comment` | `full`               | PR comment mode: `full`, `compact`, `none` |
| `max_cost` | `2.00`              | Positive session spending stop threshold in USD |


PR briefs use `muvon/octomind-action@v2` with a default `max_cost` of `2.00` USD.
Callers can override this amount using the input above. This is a session spending
stop threshold, not a hard billing ceiling: in-flight requests can overshoot,
and enforcement depends on provider-reported costs.
### Env passed to octomind-action

| Name              | Source                       |
| ----------------- | ---------------------------- |
| `OCTOHUB_API_URL` | `vars.OCTOHUB_API_URL`       |
| `OCTOHUB_API_KEY` | `secrets.OCTOHUB_API_KEY`    |

## Release (`release.yml`)

Creates a GitHub release with notes taken from `CHANGELOG.md`:

- Resolves the version from the pushed tag (or `tag` input) and validates semver
- Extracts the `## [X.Y.Z]` section from `CHANGELOG.md` as the release body — fails if the section is missing
- Marks `-prerelease` versions (e.g. `1.0.0-rc.1`) as prereleases
- Skips creation if the release already exists (idempotent re-runs)
- Optionally downloads workflow artifacts and attaches them to the release
- When a published stable release attaches `*-pc-windows-msvc.zip` archives, dispatches `release` to
  [Muvon/scoop-bucket](https://github.com/Muvon/scoop-bucket), which writes the tool's Scoop manifest

Requires `contents: write` on the caller's `GITHUB_TOKEN`. The Scoop dispatch needs the org-level `TAP_GITHUB_TOKEN`
(with access to `Muvon/scoop-bucket`) passed through `secrets: inherit`; without it the step is skipped with a
warning.

### Usage

```yaml
# .github/workflows/release.yml
on:
  push:
    tags: ['[0-9]+.[0-9]+.[0-9]+*']

jobs:
  release:
    uses: muvon/ci-workflow/.github/workflows/release.yml@master
```

With artifacts built in a previous job (uploaded via `actions/upload-artifact`):

```yaml
jobs:
  build:
    # ... builds binaries, uploads artifacts named bin-<target> ...
  release:
    needs: build
    uses: muvon/ci-workflow/.github/workflows/release.yml@master
    secrets: inherit
    with:
      artifacts: 'bin-*'
      draft: false
```

### Inputs

| Input       | Default        | Description                                                              |
| ----------- | -------------- | ------------------------------------------------------------------------ |
| `tag`       | pushed tag ref | Release tag (set explicitly for `workflow_dispatch` callers)             |
| `artifacts` | _(none)_       | Artifact name pattern to download and attach to the release              |
| `draft`     | `false`        | `true` keeps it as draft; `false` publishes after all artifacts are attached |

### Outputs

| Output      | Description                                          |
| ----------- | ---------------------------------------------------- |
| `version`   | Resolved release version                             |
| `changelog` | Extracted changelog section for the released version |

## PHP extension CI (`php-extension.yml`)

Runs the caller’s `bash ci/check.sh` on Ubuntu 26.04 with a matching PHP CLI
and headers, Composer and LLVM 21. Put the PHP matrix in the caller so its ABI
coverage is explicit. Use `8.5.13` or `8.6.0` for checksum-pinned source builds,
or `8.6` to track the latest patch via setup-php. The optional `thread-safety`
input defaults to `nts`; use `zts` for a separate thread-safe build.

```yaml
jobs:
  linux:
    strategy:
      matrix:
        php: ['8.5.13', '8.6.0']
        abi: [nts, zts]
    uses: Muvon/ci-workflow/.github/workflows/php-extension.yml@master
    with:
      php-version: ${{ matrix.php }}
      thread-safety: ${{ matrix.abi }}
      swoole: ${{ matrix.php == '8.5.13' }} # optional: supplies SWOOLE_SO
```

For tagged Ubuntu artifacts, pass `tag-module` (e.g. `target/release/liboctomind.so`).
Only a non-deleted tag push runs the caller’s
`sh ci/package-extension.sh MODULE ubuntu26.04 OUTPUT_DIR TAG` after checks and
uploads its files as `native-extension-<php-version>` (NTS) or `native-extension-<php-version>-zts`. No release is published;
portable builds and release permissions remain in the caller.

## Rust CI (`rust-ci.yml`)

Standard CI for Rust projects: `fmt`, `clippy`, `test`, `doc`, `security`
(cargo-audit), `coverage` (tarpaulin + Codecov). Uses `Swatinem/rust-cache` and
disables incremental compilation/debuginfo to keep runner disks small. There is no
`cargo check` job: clippy runs the same compiler checks.

What the `test` job runs depends on the event that started the caller's workflow:

| Event                          | Runners               | Toolchains                  |
| ------------------------------ | --------------------- | --------------------------- |
| `pull_request`                 | first of `test-os`    | `toolchain`                 |
| `push`                         | all of `test-os`      | `toolchain`                 |
| `schedule`, `workflow_dispatch`| all of `test-os`      | `toolchain` + `test-includes` |

Only a push saves the Rust cache. A cache saved by a pull request is readable by that
pull request alone and counts against the repository's 10 GB limit.

```yaml
# .github/workflows/ci.yml
on:
  push: { branches: [master, main, develop] }
  pull_request:
    branches: [master, main, develop]
    types: [opened, synchronize, reopened, closed]
  schedule: [{ cron: '17 4 * * 1' }]
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  rust:
    if: github.event.action != 'closed'
    uses: muvon/ci-workflow/.github/workflows/rust-ci.yml@master
    with:
      feature-flags: '--all-features'
```

The header does three things:

- `closed` starts a run when a pull request is merged or closed. The run shares the
  pull request's concurrency group, so it cancels the run still in progress. Every job
  needs `if: github.event.action != 'closed'`, so the new run itself does nothing.
- The group holds the pull request number, not `github.ref`, so each pull request,
  each branch and each kind of event cancels only its own older runs.
- `schedule` is what runs `test-includes` (beta and nightly) once a week.

### Inputs

| Input           | Default                            | Description                                                            |
| --------------- | ---------------------------------- | ----------------------------------------------------------------------- |
| `toolchain`     | `1.99.1`                           | Rust toolchain version (bump here → propagates to all repos)             |
| `runner`        | `ubuntu-latest`                    | Runner for jobs that compile the crate (e.g. `macos-15` for a macOS app) |
| `feature-flags` | _(none)_                           | Flags for `cargo clippy`/`doc` (e.g. `--all-features`)                   |
| `setup-protoc`  | `false`                            | Install protoc before building                                           |
| `tools`         | _(none)_                           | Extra tools via `taiki-e/install-action` (e.g. `ripgrep,ast-grep`)       |
| `test`          | `true`                             | Disable to keep a project-specific test job in the caller                |
| `test-os`       | ubuntu + windows + macos           | JSON array of runners for the test matrix; a pull request uses the first |
| `test-includes` | beta + nightly on ubuntu           | Extra test matrix entries, run on `schedule` and `workflow_dispatch` only (`'[]'` to disable) |
| `test-script`   | `cargo test --verbose`             | Shell script for the test step (bash on all platforms)                   |
| `doc`           | `true`                             | Run `cargo doc` with `-D warnings`                                       |
| `coverage`      | `true`                             | Run tarpaulin and upload to Codecov                                      |
| `tarpaulin-args`| `--verbose --timeout 120 --out xml`| Arguments for `cargo tarpaulin`                                          |
| `style-check`   | `true`                             | Fail when `rustfmt.toml` differs from [Muvon/codestyle](https://github.com/Muvon/codestyle) `rust/rustfmt.toml` |

`fmt` and `security` always run on `ubuntu-latest` — neither compiles the crate.

## Changed Paths (`actions/changed-paths`)

Tells whether the push or pull request changed a path that matches a regex. Use it to
skip a job that depends on few files, such as a static musl build that only breaks
when dependencies or build configuration change. A `paths` filter on the trigger
cannot do this: it applies to the whole workflow.

```yaml
jobs:
  musl-changes:
    name: Musl build needed
    if: github.event.action != 'closed'
    runs-on: ubuntu-latest
    timeout-minutes: 5
    outputs:
      matched: ${{ steps.changed.outputs.matched }}
    steps:
      - id: changed
        uses: muvon/ci-workflow/actions/changed-paths@master
        with:
          pattern: '^(Cargo\.(toml|lock)|build\.rs|\.cargo/.*|\.github/workflows/ci\.yml)$'

  musl-build:
    needs: musl-changes
    if: needs.musl-changes.outputs.matched == 'true'
```

`matched` is also `'true'` when the changes cannot be listed: a `schedule` or
`workflow_dispatch` run, the first push of a branch, a force push whose earlier commit
GitHub cannot compare with, or 300 or more changed files (the most GitHub's compare
API lists). So a manual run before a release always
builds. The job needs `contents: read`.


## Rust Coverage (`rust-coverage.yml`)

Source-based coverage via `cargo-llvm-cov` — more accurate than tarpaulin and
needs no Codecov token. Runs the suite once with instrumentation, publishes
the TOTAL line + per-file table to the workflow run's summary page, uploads
`lcov.info` as an artifact, and on default-branch pushes force-pushes a
shields.io badge JSON to an orphan `badges` branch:

```markdown
[![Coverage](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmuvon%2FREPO%2Fbadges%2Fcoverage.json&style=flat-square)](https://github.com/muvon/REPO/actions/workflows/ci.yml)
```

```yaml
  coverage:
    name: Coverage Report
    permissions:
      contents: write # push the badge JSON to the `badges` branch
    uses: muvon/ci-workflow/.github/workflows/rust-coverage.yml@master
```

### Inputs

| Input                   | Default       | Description                                                       |
| ----------------------- | ------------- | ----------------------------------------------------------------- |
| `toolchain`             | `1.99.1`      | Rust toolchain version                                             |
| `ignore-filename-regex` | `_tests\.rs$` | Files excluded from the report (test-only files)                   |
| `badge`                 | `true`        | Publish the coverage badge on default-branch pushes                |
| `badge-branch`          | `master`      | Branch whose pushes publish the badge                              |
| `setup-protoc`          | `false`       | Install protoc before building                                     |
| `tools`                 | _(none)_      | Extra tools via `taiki-e/install-action`                           |
| `feature-flags`         | _(none)_      | Flags for the instrumented test run (e.g. `--all-features`)        |
| `setup-script`          | _(none)_      | Bash project setup before coverage (e.g. ONNX Runtime download)    |

The badge step needs `permissions: contents: write` in the caller (shown
above); pass `badge: false` for read-only tokens. Reference setup:
`muvon/synx`.

## Rust Publish (`rust-publish.yml`)

Publishes a crate to crates.io: validates the tag matches `Cargo.toml` version,
skips if already published, dry-runs, then publishes. Crate name is read from
`Cargo.toml` — nothing project-specific to configure.

Requires the `CARGO_REGISTRY_TOKEN` secret (`secrets: inherit` with an org-level
secret, or pass explicitly).

### Inputs

| Input           | Default        | Description                                              |
| --------------- | -------------- | -------------------------------------------------------- |
| `tag`           | pushed tag ref | Version tag (set explicitly for `workflow_dispatch`)     |
| `publish-flags` | _(none)_       | Flags for `cargo publish` (e.g. `--no-default-features`) |
| `setup-protoc`  | `false`        | Install protoc before building                           |
| `toolchain`     | `1.99.1`       | Rust toolchain version                                   |

## NPM Publish (`npm-publish.yml`)

Publishes `@muvon/<repo>` to npm so the binary is installable with
`npx @muvon/<repo>`. The package contains no binary: it ships a ~80-line
launcher (`npm/cli.js`) that downloads the matching release archive from
GitHub on first run, caches it under `~/.cache/muvon/<repo>/<version>/`, and
execs it. No postinstall script, no per-platform packages, no npm bandwidth.

Everything is derived — nothing to configure per repo:

| package.json field | Source                              |
| ------------------ | ----------------------------------- |
| `name`             | `@muvon/<repo>`                     |
| `version`          | release tag                         |
| `description`      | `server.json` `description`         |
| `mcpName`          | `server.json` `name`                |
| `bin`              | `<repo>` → `cli.js`                 |
| `homepage`         | `server.json` `websiteUrl`          |
| readme             | the repo's `README.md` at the tag   |

`mcpName` is what the MCP registry checks to prove ownership of the npm
package, so npm must be published **before** `mcp-publish.yml` runs.

Requires the `NPM_TOKEN` secret (org-level + `secrets: inherit`) with publish
rights on the `@muvon` scope. Skips if the version is already on npm.

Supported platforms are the release matrix targets: darwin arm64/x64, linux
musl arm64/x64, windows msvc arm64/x64. A platform without a release asset
fails with an explicit error rather than a silent fallback.

### Usage

```yaml
jobs:
  release:
    uses: muvon/ci-workflow/.github/workflows/release.yml@master
    with:
      tag: ${{ inputs.tag }}
      artifacts: 'release-*'
      draft: false
      npm-args: '["mcp"]'   # adds the npx entry to server.json

  publish-npm:
    needs: release
    uses: muvon/ci-workflow/.github/workflows/npm-publish.yml@master
    secrets: inherit
    with:
      tag: ${{ inputs.tag }}

  publish-mcp:
    needs: [release, publish-npm]
    uses: muvon/ci-workflow/.github/workflows/mcp-publish.yml@master
    with:
      tag: ${{ inputs.tag }}
```

`release.yml`'s `npm-args` input takes the JSON array of args passed to the
binary (`["mcp"]` → `npx @muvon/octobrain mcp`). When set, the release's
`server.json` gets an `npm` package entry ahead of the `mcpb` ones, so
registry clients prefer npx.

### Publishing by hand

The workflow just calls `npm/pack.sh`, so the same package can be built and
published locally for any already-released tag:

```sh
cd ~/Work/dev/muvon/octofs
sh ../ci-workflow/npm/pack.sh 0.8.1      # version defaults to server.json's
npm publish --access public ./npm-dist   # --dry-run to inspect first
```

The binaries come from the GitHub release at runtime, so nothing needs to be
built locally — only the release for that tag has to exist.

## IndexNow (`indexnow.yml`)

Submits new or changed pages of a website to [IndexNow](https://www.indexnow.org)
(Bing, Yandex, …) on every default-branch push:

- Builds the site (`bun install --frozen-lockfile` + `bun run build`)
- Hashes each page's text content (title, description, visible text, alt text),
  so rebuilds with new bundle hashes don't count as changes
- Submits only pages whose hash differs from the previous run, via
  [`indexnow/indexnow.ts`](indexnow/indexnow.ts)
- Force-pushes the state (`state.json`, per-URL hashes) to the orphan `indexnow`
  branch — the protected default branch is never written to

Pages come from the prerendered `build/` directory. SSR sites pass `serve`: the
workflow starts that command, waits for `base-url/sitemap.xml`, and reads the
pages listed there.

The site must serve the key at `https://<host>/<key>.txt`.

### Usage

```yaml
# .github/workflows/indexnow.yml
on:
  push: { branches: [master, main] }

jobs:
  indexnow:
    permissions:
      contents: write # push the state to the `indexnow` branch
    uses: muvon/ci-workflow/.github/workflows/indexnow.yml@master
    with:
      host: getvext.app
      key: f07164d86378b580e722acd4882247e5
```

### Inputs

| Input         | Default                 | Description                                                         |
| ------------- | ----------------------- | ------------------------------------------------------------------- |
| `host`        | _(required)_            | Public site host                                                    |
| `key`         | _(required)_            | IndexNow key                                                        |
| `bun-version` | `1.3.14`                | Bun version for install and build                                   |
| `serve`       | _(none)_                | SSR sites: command serving the build on `base-url`                  |
| `base-url`    | `http://localhost:4173` | Where `serve` listens                                               |

Dry run from a site's repo after `bun run build` (prints what would be
submitted, writes nothing):

```sh
INDEXNOW_HOST=getvext.app INDEXNOW_KEY=<key> bun ../ci-workflow/indexnow/indexnow.ts
```

Reference setups: `muvon/vext-web` (prerendered), `muvon/cointrapper-web` (SSR).

## Shipping a Rust project

The full pattern — CI on every push/PR, release on tag. Project-specific jobs
(binary builds, docker, etc.) stay in the project and hand artifacts to the
common release via `actions/upload-artifact`:

```yaml
# .github/workflows/ci.yml
on:
  push: { branches: [master, main, develop] }
  pull_request:
    branches: [master, main, develop]
    types: [opened, synchronize, reopened, closed]
  schedule: [{ cron: '17 4 * * 1' }]
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  rust:
    if: github.event.action != 'closed'
    uses: muvon/ci-workflow/.github/workflows/rust-ci.yml@master
  brief:
    uses: muvon/ci-workflow/.github/workflows/brief.yml@master
    secrets: inherit
```

```yaml
# .github/workflows/release.yml
on:
  push:
    tags: ['[0-9]+.[0-9]+.[0-9]+*']
  workflow_dispatch:
    inputs:
      tag: { description: 'Tag to release', required: true, type: string }

jobs:
  publish-crate:
    uses: muvon/ci-workflow/.github/workflows/rust-publish.yml@master
    secrets: inherit
    with:
      tag: ${{ inputs.tag }}

  release:
    needs: publish-crate
    uses: muvon/ci-workflow/.github/workflows/release.yml@master
    with:
      tag: ${{ inputs.tag }}
      draft: false
```

Keep `CHANGELOG.md` updated per version (`## [X.Y.Z]` headings) — the release
body comes from it. Reference setups: `muvon/octolib` (library, simple),
`muvon/octomind` (binary matrix builds, docker, homebrew).