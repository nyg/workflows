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
