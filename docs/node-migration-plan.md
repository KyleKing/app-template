# Plan: move app-template from Deno to Node

Status: plan, 2026-11-11. Delete this file in the change that ships the release, and keep `docs/migrating-to-node.md` (step 6) as the standing guide.

## Problem

The template's runtime, test runner, formatter, linter, type checker, transpiler, and compile step are all Deno. Deno is retired for these projects, so every generated app needs a new base. The parts worth keeping are independent of the runtime: Hono, Vento, htmx, zod-validated env, isomorphic `shared/` modules, CSS built without a framework, the Playwright fixtures that fail on a console error or on CSS coverage under 90%, hk, Biome, mise, and the template-owned `AGENTS.md`.

## Options considered

| Option | For | Against |
| --- | --- | --- |
| Node 26, no bundler | Runs `.ts` directly, built-in test runner, Playwright's supported runtime | Import aliases need a `#` prefix, erasable syntax only |
| Bun 1.4 | One tool for run, test, bundle, compile. Keeps `@/` aliases | Playwright does not list Bun as supported |
| Node runtime, Bun tooling | Fast installs and transpile | Two tools to pin |

Decision: Node 26, no bundler, pnpm. The first consumer (`web-look`) is a Playwright tool, which settles it. Checked on Node 26.13: `node file.ts` runs, `node --test` runs a `.ts` test, and `--permission` and `--build-sea` exist.

## Replacement map

| Deno piece | Node replacement | Note |
| --- | --- | --- |
| `deno run x.ts` | `node x.ts` | Imports need the `.ts` extension. No enums, namespaces, or parameter properties |
| `deno.json` tasks | `package.json` scripts | mise tasks call them |
| Import map `@/`, `~/` | `imports`: `#src/*`, `#shared/*` | Node requires the `#` prefix |
| `deno.lock`, `nodeModulesDir` | `pnpm-lock.yaml` | CI installs with `--frozen-lockfile` |
| `deno test`, `@std/assert`, `@std/testing` | `node --test`, `node:assert/strict`, `node:test` | Pass the `*_test.ts` globs explicitly |
| `deno bench` | `tinybench` | Node has no built-in bench. hk keeps its bench step |
| `deno check` | `tsc --noEmit` | `erasableSyntaxOnly`, `allowImportingTsExtensions`, `verbatimModuleSyntax` |
| `deno fmt` | dprint | `dprint.json` already loads the TypeScript plugin. Carry over width 120 and no semicolons |
| `deno lint` | Biome | List any `deno lint` rule Biome lacks in the migration guide |
| `@deno/emit` in `build-shared.ts` | `typescript` `transpileModule` | Set `rewriteRelativeImportExtensions` so browser imports end in `.js` |
| `Deno.readDir`, `writeTextFile`, `watchFs`, `env`, `args` | `node:fs/promises`, `process.env`, `process.argv` | 14 files use `Deno.*` |
| Hono on `Deno.serve` | `@hono/node-server` 2.1 | Static files from `@hono/node-server/serve-static` |
| Vento from `deno.land/x` | `ventojs` 2.4 from npm | |
| `jsr:@logtape/logtape` | `@logtape/logtape` from npm | |
| `deno run npm:playwright test` | `pnpm exec playwright test` | |
| `--allow-*` flags | `node --permission` flags | Record any Deno permission with no Node equivalent |
| `deno compile` | Open, see below | |
| `deno = "latest"` in mise | `node = "26"`, `pnpm` | |

`node:module`'s `stripTypeScriptTypes` also transpiles and needs no dependency, but it is experimental on 26.13 and leaves `.ts` import specifiers in place, so it is the wrong tool for browser output.

## Open decision

`deno compile` produced one binary for the `prod` task. Node's `--build-sea` needs a single bundled script, which conflicts with "no bundler". Recommended: drop the compiled binary and run `node scripts/app-server.ts` in production. Confirm with Kyle before step 2.

## Steps

1. Spike in `.ctt/default`: convert the generated project by hand until `hk check --all` and the e2e suite pass on Node. Record every surprise in the migration guide draft
1. Port the changes back into `app_template/`: `package.json.jinja` replaces `deno.json.jinja`, plus `tsconfig.json`, `mise.toml.jinja`, `hk.pkl.jinja`, `ci.yml.jinja`, the three scripts, the tests and benches, `README.md.jinja`, `AGENTS.md`, and the copier `_message_after_copy`
1. Regenerate with `mise run ctt-default` and run the ladder in the output
1. Write `scripts/migrate-to-node.ts` in the template: a codemod that rewrites `@/` to `#src/`, `~/` to `#shared/`, `@std/assert` to `node:assert/strict`, and adds `.ts` to relative imports, then prints every remaining `Deno.` call site with its file and line
1. Rehearse on `.ctt/demo`. That case keeps its own routes, nav, home page, and README (`_skip_if_exists`), so it stands in for a real consumer: run `copier update`, run the codemod, fix what it prints, and run the ladder
1. Write `docs/migrating-to-node.md` from the rehearsal: the commands in order, the replacement map, and each manual fix the demo needed
1. Add a copier `_migrations` entry for the new version that deletes `deno.json` and `deno.lock` and prints a pointer to the guide
1. Release as `v1.0.0` with a `BREAKING CHANGE` footer. `.cz.toml` has no `major_version_zero`, so check what `cz bump --dry-run` proposes before tagging
1. Update `~/.claude/rules/typescript.md`, which still says the runtime is Deno

## Done when

- `.ctt/default` and `.ctt/demo` both pass `hk check --all` and the chrome e2e project on Node 26
- `grep -rn "Deno\.\|deno" app_template` returns nothing
- A fresh `copier copy` into an empty directory passes the same ladder with only the commands in `_message_after_copy`
- `copier update` from `v0.4.1` on a copy of the old demo, followed by the guide's steps, reaches a green ladder
- `web-look` is generated from the release

## Consumers

A search of `~/Developer` (four levels deep) found no `.copier-answers.yml` naming this template and no other `deno.json`. Kyle names the projects to migrate. Each one follows the guide on its own branch, and each reports the manual fixes it needed so the guide and the codemod improve.

## Not verified

- That subpath imports (`#src/*`) resolve `.ts` files under type stripping
- That `tinybench` covers what the existing `*_bench.ts` files measure
- The mapping from each `--allow-*` flag to a Node permission flag
- That Biome and dprint agree on every file type once `deno fmt` is gone
