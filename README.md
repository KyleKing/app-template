# app-template

A [copier](https://copier.readthedocs.io) template for Node 26 web applications built with Hono (routing), Vento (server-rendered templates), and htmx (interactivity). It shares TypeScript between the server and the browser and manages CSS without a framework or React.

```sh
copier copy --trust gh:kyleking/app-template your-project-name
```

## What you get

| Path | Purpose |
| --- | --- |
| `src/app.ts` | Hono app with canonical JSON request logging, error handling, and static file serving |
| `src/routes.ts` | Where your page routes go. Seeded once, never overwritten |
| `src/api.ts` | JSON endpoints under `/iapi`, starting with `/healthz` |
| `src/templates/` | Vento engine, `renderPage` helper, and a base layout |
| `src/utils/` | Zod-validated env config, error handler, and HTML whitespace trimming |
| `scripts/compile.ts` | Bundles the server with esbuild and builds a single executable with `node --build-sea` |
| `shared/` | Isomorphic modules transpiled to `public/shared/` for the browser |
| `styles/` | Design tokens and base styles, concatenated by `scripts/build-css.ts` |
| `tests/e2e/` | Playwright fixtures that fail a test on any console error or on CSS coverage below 90% |
| `hk.pkl`, `biome.json`, `dprint.json` | Pre-commit hooks, linting, and formatting |
| `package.json`, `tsconfig.json` | pnpm scripts, `#src/*` and `#shared/*` import aliases, and `tsc` settings |
| `.github/workflows/ci.yml` | Tests, type check, format check, lint, and headless Chrome e2e |

## Questions

| Variable | Default | Description |
| --- | --- | --- |
| `development_branch` | `main` | Branch CI runs against |
| `project_name` | — | Lowercase, hyphens allowed. Names the binary, the package, and the nav brand |
| `project_description` | — | Shown on the generated home page and README |
| `author_name` | `Kyle King` | |
| `author_email` | `dev.act.kyle@gmail.com` | |
| `repository_provider` | `https://github.com` | |
| `author_username` | `kyleking` | |
| `repository_namespace` | `{{ author_username }}` | |
| `repository_url` | derived | Accept the default |
| `copyright_date` | current year | |

`hk_version` is internal (`when: false`) and pins the same hk release in `hk.pkl` and `mise.toml`.

## Files the template will not overwrite

`copier update` re-renders everything except these, which a project takes over immediately:

- `README.md`
- `src/routes.ts`
- `src/templates/pages/home.vto`
- `src/templates/partials/nav.vto`

Add a new page by writing a `.vto` file under `src/templates/pages/` and registering it in `src/routes.ts`. Add a stylesheet by dropping it in `styles/components/`; `scripts/build-css.ts` globs the directory, so no list needs editing. Same for `shared/*.ts` and `scripts/build-shared.ts`.

## Git object format

This template has no `git_object_format` question and assumes a sha1 repository. A sha256 repository needs `GIT_DEFAULT_HASH=sha256` for `copier update`, and a sha1 repository cannot switch later without a history rewrite. See [git-object-format.md](https://github.com/KyleKing/my_go_template/blob/main/docs/git-object-format.md).

## Development

This repository is trunk-based: commit small Conventional Commits straight to `main` and push, with no feature branches or pull requests for the maintainer's own changes. The push is the release step, because the Bump Version workflow cuts a release for every `feat` or `fix` commit, so fetch and rebase before pushing. Contributors other than the maintainer fork the repository and open a pull request. Generated projects have no release workflow.

Rendered output for every case in [ctt.toml](./ctt.toml) is committed under `.ctt/`, so a template change shows up as a reviewable diff of generated projects:

```sh
mise run ctt          # regenerate .ctt/default and .ctt/demo
mise run ctt-demo     # regenerate only .ctt/demo
git diff .ctt         # review what changed for a generated project
```

`.ctt/default` is the bare scaffolding a new project starts from. [`.ctt/demo`](./.ctt/demo/README.md) is the same scaffolding with a runnable htmx comments demo committed on top; ctt renders over it without deleting files the template does not emit, so the demo survives regeneration. Run it with:

```sh
cd .ctt/demo && mise run build && pnpm dev
```

hk runs from the git root, and a `.ctt/` case has no repository of its own. To run a case's checks, give it a throwaway one:

```sh
cd .ctt/default && mise run build && git init -q && mise exec -- hk check --all; rm -rf .git
```

Both directories are checked by the same [CI workflow](./.github/workflows/ci.yml) that a generated project gets.

## Known gaps

- **CI never runs the Playwright suite.** Both this repo's workflow and the one a generated project gets
  dropped their e2e step because installing Chromium hung on the runner (see `ci: drop e2e from CI`, and
  the caching attempt before it). Every generated project therefore ships `tests/e2e/`, a
  `playwright.config.ts`, and an `hk` hook that runs them locally, while CI does not. Until that is
  solved, an e2e regression only surfaces on a developer's machine
- **`copier update` re-seeds the files it promised not to overwrite.** `_skip_if_exists` skips a file
  that is already present, so a project that deliberately deleted `src/routes.ts` or `src/templates/`
  gets them back on every update. `tlr` hits this. Fixing it properly means gating those paths on an
  answer rather than on the file existing
- **Two tags point at each release.** `0.2.0` and `v0.2.0` both sit on the same commit. Copier picks its
  target by PEP 440 sort, so this is harmless while the pair stays in sync and confusing the moment one
  gets bumped without the other. Pick one form

## Upstreaming improvements from a project

Generated files split in two. Universal scaffolding (`src/app.ts`, `src/utils/`, the build scripts, the hk and CI config) is shared by every project, so an improvement made downstream belongs back in `app_template/`, with any `{{ jinja }}` variables the rendered file had filled in restored. Project-specific content (`README.md`, `src/routes.ts`, pages, nav) stays in the project; those are protected by `_skip_if_exists` and must not be pushed into the template.
