# Releasing Tomorrow Theme for Pi

Push an annotated `vX.Y.Z` tag at a reviewed commit on `main` after updating
`package.json` and adding a nonempty `## X.Y.Z - YYYY-MM-DD` section to
`CHANGELOG.md`. Ordinary pushes to `main` and pull requests only run CI.

CI packs once, installs the tarball offline and replays the fixture in the
minimum and reference Pi CLIs against the installed themes. When changing
a CLI version, update its SHA-256 from the official Pi release as well.

Before approving, check the commit, version, release notes and SHA-256 in
the Actions summary. The `checked-release` artifact is available for seven
days. Select **Review deployments → npm → Approve and deploy**. The job
publishes that archive with npm provenance, checks the registry download
and latest version, then publishes and verifies the GitHub release.

For a read-only rehearsal, run `gh workflow run release.yml --ref main`.
It cannot test the approval gate or npm authorization. If npm succeeds
but GitHub fails, rerun the failed job with the original artifact. Never
move a published tag or replace an archive with different bytes.

## One-time setup

Restrict the GitHub `npm` environment to tags matching `v*.*.*`. Require
review by `FuqingZh`, allow self-review and disable admin bypass. Bind npm
to that environment and workflow using maintainer 2FA:

```sh
npm trust github pi-tomorrow-theme --repo=FuqingZh/pi-tomorrow-theme \
  --file=release.yml --env=npm --allow-publish
```

Do not add an npm token to the repository. If a binding already exists,
inspect it with `npm trust list pi-tomorrow-theme` before changing it.
