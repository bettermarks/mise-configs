# Contributing to Bettermarks mise configs

## Work on these configs

The root [`mise.toml`](mise.toml) includes both configs and pins Node.js and pnpm for this checkout. Install [mise](https://mise.jdx.dev/) and set `NPM_PKG_GITHUB_COM_AUTH_TOKEN` in your environment to a token with read access to the private `@bettermarks` packages on GitHub Packages. Then run:

```sh
mise install
pnpm install --frozen-lockfile
pnpm format:check
```

Run `pnpm format` to apply formatting fixes.

## Release changes

All configs share one version. For a consumer-facing change, run `pnpm change` and commit the generated `.changeset/*.md` file in the same PR as the change. Choose `patch` for a fix, `minor` for a backwards-compatible addition, or `major` for a breaking change. Write the summary for users of the configs: it becomes part of the release notes.

```sh
pnpm change status # Preview the combined version bump
pnpm change check  # Validate existing intents
```

Merging a change into `main` does **not** release it. GitHub Actions runs `pnpm version -r` and opens or updates a single `release/mise-configs` PR with the accumulated changes. Review `package.json` and `CHANGELOG.md` in that PR. Don't bump the version by hand.

Merging the release PR tags the merged commit as `vX.Y.Z` and creates a GitHub Release from that version's changelog entry. Nothing is published to npm. The initial `0.0.0` is an unreleased baseline.
