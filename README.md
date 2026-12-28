# workflows

Reusable GitHub Actions workflows for my repositories.

## Update GoatCounter script

Opens a pull request when GoatCounter publishes a numbered `count.vN.js` newer than the repository's vendored copy.

- It finds the version of the vendored copy by its git blob SHA among the `public/count.vN.js` files of [arp242/goatcounter](https://github.com/arp242/goatcounter/tree/main/public), so the run fails if the copy was edited.
- It downloads the newest version from `gc.zgo.at` and checks that it is the same file as in arp242/goatcounter.
- It opens one pull request per version, on the branch `chore/goatcounter-count-vN`. A version that already has a pull request, open or closed, gets no new one.

```yaml
name: Update GoatCounter script

on:
  schedule:
    - cron: '23 6 1 * *'
      timezone: 'Europe/Zurich'
  workflow_dispatch:

permissions: {}

jobs:
  update:
    permissions:
      contents: write
      pull-requests: write
    uses: nyg/workflows/.github/workflows/update-goatcounter.yml@<commit SHA> # v1.0.0
    with:
      script: public/count.js
```

A pull request opened with `GITHUB_TOKEN` starts `pull_request` workflows only after someone with write access approves them in the pull request. In a repository where GitHub Actions may not create pull requests, enable "Allow GitHub Actions to create and approve pull requests" under Settings > Actions > General.

## pnpm CI

Checks a pnpm project on Ubuntu. The job `verify` runs `pnpm install --frozen-lockfile`, then the `lint`, `typecheck`, `test` and `build` scripts, skipping those that `package.json` does not define. pnpm comes from `packageManager` in `package.json` and Node from a `.node-version` file, so Renovate updates both in the calling repository.

```yaml
name: CI

on:
  pull_request:
  push:
    branches:
      - master

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  ci:
    uses: nyg/workflows/.github/workflows/pnpm-ci.yml@<commit SHA> # v1.x.0
```

GitHub names the check after the calling job and the called job: with the job `ci` above, it is `ci / verify`. A ruleset that requires the check must use this name.

## Electrobun CI

Checks an Electrobun app written with Bun. The job `verify` runs `bun install --frozen-lockfile`, then the `typecheck`, `lint`, `test` and `build` scripts on Ubuntu. The job `test-windows` runs the `test` script on Windows. The `typecheck` script must prepare the Electrobun toolchain itself, e.g. `bunx electrobun prepare && tsc --build`.

```yaml
name: CI

on:
  pull_request:
  push:
    branches:
      - master

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  ci:
    uses: nyg/workflows/.github/workflows/electrobun-ci.yml@<commit SHA> # v1.x.0
```

GitHub names the checks after the calling job and the called job: with the job `ci` above, they are `ci / verify` and `ci / test-windows`. A ruleset that requires the checks must use these names.

## Electrobun release

Releases an Electrobun app from `master`, for macOS on Apple Silicon and Windows x64.

- It bumps the version in `package.json` with `npm version`, updates `CHANGELOG.md` with git-cliff, then commits, tags and pushes to `master`.
- It builds the app with `bunx electrobun build --env=stable` on macOS and Windows runners.
- It publishes a GitHub release with `<repo>-<version>-macos-arm64.dmg`, a single-file `<repo>-<version>-windows-x64-setup.exe` and a portable `<repo>-<version>-windows-x64-scoop.zip`. The release notes are the git-cliff changelog of the version followed by install instructions for each platform.
- It sends the repository dispatch event `update-<repo>-cask` to [nyg/homebrew-tap](https://github.com/nyg/homebrew-tap), with `version` and `dmg_sha256` in the payload.
- It writes `bucket/<repo>.json` in [nyg/scoop-bucket](https://github.com/nyg/scoop-bucket) and pushes it.

`<repo>` is the name of the calling repository, which must also be the app name in `package.json`. The license in the Scoop manifest comes from `package.json`.

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      bump:
        description: 'Version bump type'
        required: true
        type: choice
        options:
          - patch
          - minor
          - major

concurrency:
  group: release
  cancel-in-progress: false

permissions: {}

jobs:
  release:
    permissions:
      contents: write
    uses: nyg/workflows/.github/workflows/electrobun-release.yml@<commit SHA> # v1.x.0
    with:
      bump: ${{ inputs.bump }}
      display-name: Crypto Tools
      scoop-description: A collection of cryptocurrency tools for Kraken and Binance exchanges.
    secrets:
      RELEASE_TOKEN: ${{ secrets.RELEASE_TOKEN }}
```

`display-name` is the app name Electrobun builds, as `app.name` in `electrobun.config.ts`. `RELEASE_TOKEN` must be able to push to `master` of the calling repository past its ruleset, send a repository dispatch to nyg/homebrew-tap and push to nyg/scoop-bucket.

## pnpm GitHub Pages

Builds a pnpm project and deploys its `dist` directory to GitHub Pages. The job `build` runs `pnpm install --frozen-lockfile`, then the `lint` and `test` scripts, skipping those that `package.json` does not define, then the `build` script. The job `deploy` publishes the site to the `github-pages` environment. pnpm comes from `packageManager` in `package.json` and Node from a `.node-version` file, so Renovate updates both in the calling repository.

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - master
  workflow_dispatch:

concurrency:
  group: pages
  cancel-in-progress: false

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    uses: nyg/workflows/.github/workflows/pnpm-pages.yml@<commit SHA> # v1.x.0
    with:
      build-env: |
        VITE_HIT_URL=${{ vars.HIT_URL }}
```

`build-env` is optional. Each `NAME=value` line becomes an environment variable of the `build` script, so the calling repository's `vars` reach the build.

The repository's Pages source must be GitHub Actions. The called workflow sets no concurrency group, so the calling workflow sets `pages`.

## Maven CI

Checks a Maven project on Ubuntu. The job `verify` runs `mvn verify`, then `mvn sonar:sonar` when the calling workflow passes `SONAR_TOKEN`. The Sonar settings come from the project's `pom.xml`. The JDK comes from a `.tool-versions` file in the calling repository, such as `java temurin-25.0.4+7.0.LTS`, so Renovate updates it there.

```yaml
name: Java CI

on:
  push:
    branches: [master]
  pull_request:
    branches: [master]
  workflow_dispatch:

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  ci:
    uses: nyg/workflows/.github/workflows/maven-ci.yml@<commit SHA> # v1.x.0
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

`xvfb` is optional. With `xvfb: true` under `with:`, the job installs Xvfb and runs `mvn verify` under `xvfb-run`, for tests that need a display.

Pass `SONAR_TOKEN` by name: `secrets: inherit` would hand every secret of the calling repository to this workflow. The check is `ci / verify`, as for pnpm CI.

## Python CI

Checks a Python project made of plain scripts on Ubuntu. The job `verify` installs `requirements.txt` with pip, compiles every `.py` file, then runs each script listed in `scripts` with `--help`, which fails when one of its imports does. Python comes from a `.tool-versions` file in the calling repository, such as `python 3.14.10`, so Renovate updates it there.

```yaml
name: CI

on:
  pull_request:
  push:
    branches:
      - master

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  ci:
    uses: nyg/workflows/.github/workflows/python-ci.yml@<commit SHA> # v1.x.0
    with:
      scripts: download-tickets.py suggest-coupons.py
```

`scripts` is optional. The check is `ci / verify`, as for pnpm CI.

## Rust release

Releases the binary of a Cargo package from `master`, for Linux and macOS, both on x86_64 and arm64.

- It reads the version of `package` from its `Cargo.toml` and stops if the release `<tag-prefix>v<version>` already exists, so a release starts with a version bump.
- It runs `cargo clippy` with warnings as errors and `cargo test`, both with `--locked`.
- It builds `x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl`, which are static, `aarch64-apple-darwin` and `x86_64-apple-darwin`. Each is built on a runner of that architecture, except `x86_64-apple-darwin`, which is cross-compiled on Apple Silicon.
- It publishes a GitHub release with the binaries, named `<package>-<target>`, a `SHA256SUMS` file and generated notes. The tag points at the commit the workflow ran on.

The binary must have the name of the package. A release that is not a pre-release is GitHub's latest release, so `https://github.com/<owner>/<repo>/releases/latest/download/<package>-<target>` always serves the newest binary.

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      prerelease:
        description: 'Pre-release'
        type: boolean
        default: false

concurrency:
  group: release
  cancel-in-progress: false

permissions: {}

jobs:
  release:
    permissions:
      contents: write
    uses: nyg/workflows/.github/workflows/rust-release.yml@<commit SHA> # v1.x.0
    with:
      package: sh-setup
      working-directory: setup
      tag-prefix: sh-setup-
      prerelease: ${{ inputs.prerelease }}
```

`working-directory` defaults to the repository root and `tag-prefix` to nothing.
