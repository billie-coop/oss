# Billie Co-op open source

The standard stack for Billie Co-op's open-source repos. When the stack changes, this file changes first and the repos catch up.

## Stack

| Tool | Use |
|---|---|
| [mise](https://mise.jdx.dev) | Pins Node, Bun and Zig in `mise.toml` |
| [Bun](https://bun.com) | Installs and runs scripts. Libraries are still published for Node, browsers and Bun |
| [Vite+](https://viteplus.dev) | `vp check` (Oxlint, Oxfmt), `vp test` (Vitest, on Node), `vp pack` (tsdown, ESM and types) |
| [TypeScript 7](https://www.typescriptlang.org) | `tsc -b` over project references; Effect packages use `effect-tsgo` |
| GitHub Actions | `ci.yml` on push and pull request (Node 22 and 24, and the change-file check), `release.yml` run by hand, `docs.yml` run by the release |
| Release | [charlotte](https://github.com/billie-coop/charlotte): change files on pull requests; one Release workflow, dry run first, cuts the version, changelog, tag and GitHub release, then deploys to npm (trusted publishing and provenance) and the docs, and records each deploy |
| Docs | A Vite and React site on GitHub Pages, deployed with each release; TypeDoc where API reference matters |
| Zig | Zig pinned by mise, `zig build test` and `zig fmt --check`; a release is a tag cut by charlotte, with the version in `build.zig.zon` |

- Every repo lints and formats with `vp check`. [Biome](https://biomejs.dev) is excellent, and served seaq, serenity-now and hereabouts well; we're consolidating on one stack to see how it goes.
- Code style, set in each repo's `vite.config.ts`:
  - **Tabs:** each reader sets the indent width they read best.
  - **Double quotes:** the same as JSON, and the formatter's default.
  - **Semicolons:** no surprises from automatic semicolon insertion.
  - **Trailing commas:** adding or moving a line changes only that line in the diff.
  - **Lines up to 80 characters:** the formatter's default, so calls, arrays and ternaries split onto lines of their own instead of being packed together.
- A repo-wide reformat goes in a pull request of its own, and its commit on `main` is listed in `.git-blame-ignore-revs`, so `git blame` and GitHub's blame skip it.

## Releasing

Every repo releases with [charlotte](https://github.com/billie-coop/charlotte), set up the way charlotte releases itself. Each published package, npm or Zig, is a product in `.charlotte/config.json` with its own version and tag. A repo with one package keeps its tag style (`v<version>`); in a repo with more, each product has its own prefix, such as `zig-v<version>` for a Zig package.

1. A pull request that changes a package adds a change file: `bun run charlotte add <product>:patch --note "…"` (`minor`, `major`, or `none` for a change users won't notice). The note is what users read in the changelog. CI's Change files check (`charlotte check`) fails without one.
2. Merge it to `main`. There's no version-bump pull request.
3. Run the Release workflow by hand from `main`, as a dry run (the default).
4. Run it again with dry run unticked.

The workflow runs `verify`, then charlotte: `version` (the version in the package's files, its `CHANGELOG.md` section, the change files used up), `commit` and `push` (the release commit and its tag on `main`) and `release` (the GitHub release). Then `charlotte deploy` runs the product's targets:

- `npm`: `.github/scripts/publish-npm.sh` packs with Bun, installs the tarball in an empty project and tries it, then publishes with npm trusted publishing and provenance: prereleases to `next`, the rest to `latest`. It runs only in CI, refuses a version already on npm and has no rollback.
- `docs`: `.github/scripts/deploy-docs.sh` runs `docs.yml` at the release tag and waits, so the docs match what's on npm. `docs.yml` runs only on dispatch.

A Zig product has no targets: its tag is the release.

charlotte records each deploy in `.charlotte/deploys/<product>.json` on `main`. Deploy only through `charlotte deploy`, or the record goes stale. The dry run cuts the release on the runner, shows its diff and goes as far as `npm publish --dry-run`; it pushes nothing, so it may try a branch. A real release runs only from `main`, and a major one also needs the workflow's major box ticked. `bun run charlotte status` shows the version, the next release and the pending change files.

`@billie-coop/charlotte` is a root devDependency, pinned exactly, run as `bun run charlotte`. It's our own package, so `bunfig.toml` exempts it from the 14-day minimum release age.

A repo's `release.yml` and scripts differ only in the product, the package's name and its folder. charlotte's own are the model, except that charlotte runs from its own source. When they change, every repo's change with them. Once `billie-coop/.github` exists, the workflow moves there as one copy every repo calls.

## A new repo

```
my-lib/
  mise.toml          node, bun (zig if any)
  package.json       workspaces, catalog, scripts
  bunfig.toml        exact pins, 14-day minimum release age (charlotte excepted)
  vite.config.ts     lint, format, test and pack settings
  tsconfig.json      project references
  AGENTS.md  README.md  LICENSE  CHANGELOG.md
  .charlotte/        config.json  changes/  deploys/
  .github/workflows/ ci.yml  docs.yml  release.yml
  .github/scripts/   publish-npm.sh  deploy-docs.sh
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
"verify":    "vp check && tsc -b && vp test && bun run build",
"charlotte": "charlotte"
```

Each package builds with `"build": "vp pack"`. Zig parts add `"test:zig": "zig build test"`, so `verify` covers both.

## Agents and pull requests

- Run Bun through mise, with mise activated or as `mise x -- bun …`: a global Bun can be the wrong version.
- PR screenshots are PR attachments, uploaded with `gh pr edit --attach` and laid out in a before/after table. Never commit them (no `.github/pr-screenshots` or similar).

## Repos

Tools we use ourselves, put out in case they're useful to someone else.

- [charlotte](https://billie-coop.github.io/charlotte/): versions, tags and changelogs per product in a monorepo, from change files, and the deploys that ship them.
- [space-elevator](https://billie-coop.github.io/space-elevator/): App Store and Google Play listings kept as files, with a diff before every write and one ship command.
- [serenity-now](https://billie-coop.github.io/serenity-now/): a sanity checker for TypeScript monorepos.
- [hereabouts](https://billie-coop.github.io/hereabouts/): internationalization for JavaScript and TypeScript, built on Unicode CLDR.
- [seaq](https://billie-coop.github.io/seaq/): text search for JavaScript.

The list is in the same order as the footer on every co-op site. The code is at `github.com/billie-coop/<name>`.

Coming soon: nadia, a GPU UI framework for Zig apps.
