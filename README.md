# Bettermarks mise configs

Shared [mise](https://mise.jdx.dev/) configuration for Bettermarks projects. Include the files you need and keep tool versions in your project's `mise.toml`.

## Usage

```toml
include = [
  "git::https://github.com/bettermarks/mise-configs.git//configs/base.toml?ref=<version>",
  "git::https://github.com/bettermarks/mise-configs.git//configs/pnpm.toml?ref=<version>",
]
```

- [`configs/base.toml`](configs/base.toml) requires mise 2026.8.6 or newer.
- [`configs/pnpm.toml`](configs/pnpm.toml) configures pnpm authentication for `@bettermarks` packages on `https://npm.pkg.github.com/`. It does not configure registry routing.

For development and release instructions, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Internal documentation

Bettermarks developers can start with [Environment Setup with mise](https://bettermarks.atlassian.net/wiki/spaces/DOP/pages/3433791504) or see the [mise Cookbook](https://bettermarks.atlassian.net/wiki/spaces/DOP/pages/3433922573) for examples using these configs locally and in GitHub Actions.
