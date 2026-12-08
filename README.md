# Billie Co-op open source

The standard stack for Billie Co-op's open-source repos. When the stack changes, this file changes first and the repos catch up.

## Stack

| Tool | Use |
|---|---|
| [mise](https://mise.jdx.dev) | Pins Node, Bun and Zig in `mise.toml` |
| [Bun](https://bun.com) | Installs and runs scripts. Libraries are still published for Node, browsers and Bun |
| [Vite+](https://viteplus.dev) | `vp check` (Oxlint, Oxfmt), `vp test` (Vitest, on Node), `vp pack` (tsdown, ESM and types) |
| [TypeScript 7](https://www.typescriptlang.org) | `tsc -b` over project references; Effect packages use `effect-tsgo` |
| GitHub Actions | `ci.yml` on push and pull request (Node 22 and 24), `docs.yml`, `release.yml` |
| Release | One shared workflow: dry run first, pack with Bun, publish with npm trusted publishing and provenance, then a GitHub release |
| Docs | A Vite and React site on GitHub Pages; TypeDoc where API reference matters |
| Zig | Zig pinned by mise, `zig build test` and `zig fmt --check`; a release is a git tag |

- New repos start on Oxlint and Oxfmt; existing repos keep Biome until Oxfmt reaches 1.0.

## Publishing

Every npm package publishes the same way, with the same steps. A repo's `release.yml` differs only in the package's name and folder.

1. Bump the version in the package's `package.json` in a pull request, with its `CHANGELOG.md` entry, and merge it to `main`.
2. Run the Release workflow by hand from `main`, as a dry run (the default).
3. Run it again with dry run unticked.

The workflow refuses to run off `main` or for a version that's already tagged or on npm. It runs `verify`, packs with Bun, and publishes the tarball with npm trusted publishing and provenance: prereleases to `next`, the rest to `latest`. Then it tags `v<version>` and makes a GitHub release.

When a repo's `release.yml` changes, every repo's changes with it. Once `billie-coop/.github` exists, the workflow moves there as one copy every repo calls.

## A new repo

```
my-lib/
  mise.toml          node, bun (zig if any)
  package.json       workspaces, catalog, scripts
  bunfig.toml        exact pins, 14-day minimum release age
  vite.config.ts     lint, format, test and pack settings
  tsconfig.json      project references
  AGENTS.md  README.md  LICENSE  CHANGELOG.md
  .github/workflows/ ci.yml  docs.yml  release.yml
  packages/my-lib/   src/  test/  package.json
  apps/website/      docs site
```

Every repo has the same scripts:

```jsonc
"dev":       "bun run --filter website dev",
"check":     "vp check",
"typecheck": "tsc -b",
"test":      "vp test",
"build":     "bun run --filter '*' build",
"verify":    "vp check && tsc -b && vp test && bun run build"
```

Each package builds with `"build": "vp pack"`. Zig parts add `"test:zig": "zig build test"`, so `verify` covers both.

## Repos

Tools we use ourselves, put out in case they're useful to someone else.

- [hereabouts](https://github.com/billie-coop/hereabouts): internationalization for JavaScript and TypeScript, built on Unicode CLDR.
- [seaq](https://github.com/billie-coop/seaq): text search for JavaScript.
- [serenity-now](https://github.com/billie-coop/serenity-now): a sanity checker for TypeScript monorepos.

Coming soon: nadia, a GPU UI framework for Zig apps; space-elevator, App Store and Google Play listings kept as files, with a diff before every write and one ship command.
