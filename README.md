# Bettermarks mise configs

Shared [mise](https://mise.jdx.dev/) configuration for Bettermarks projects. Include the files you need and keep tool versions in your project's `mise.toml`.

## Use in another project

If `mise-configs` and your project are sibling directories, add this at the top of your project's `mise.toml`, before any table headers:

```toml
include = [
  "../mise-configs/configs/base.toml",
  "../mise-configs/configs/pnpm.toml",
]
```

Adjust the paths to match your checkout. If your project doesn't use pnpm, omit the second entry.

- [`configs/base.toml`](configs/base.toml) requires mise 2026.8.6 or newer.
- [`configs/pnpm.toml`](configs/pnpm.toml) configures pnpm authentication for `@bettermarks` packages on `https://npm.pkg.github.com/`. It does not configure registry routing.

To install private packages, set `NPM_PKG_GITHUB_COM_AUTH_TOKEN` in your environment to a token with read access to those packages. Keep the token out of version control.

For development and release instructions, see [CONTRIBUTING.md](CONTRIBUTING.md).
