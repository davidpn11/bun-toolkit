---
name: bun-release-update
description: Check new stable Bun releases against bun-toolkit, give a concise impact and adaptation plan, and update the runtime and affected APIs. Use when checking Bun updates, upgrading bun-toolkit to a Bun release, or adapting commands to new Bun features. Supports review-only requests.
---

# Bun release update

Keep bun-toolkit current with stable Bun releases. Give a short, sourced plan before editing, then complete the update unless the user requested only a check or plan. A recurring workflow means repeatable on invocation; create scheduling or publishing automation only when requested.

## Establish the version range

- Read `package.json` for the exact `packageManager` pin, `bun --version` for the installed runtime, and `bun.lock` for resolved `@types/bun` and `bun-types`. These are separate versions. Do not hardcode today's latest release in this skill.
- Check `https://github.com/oven-sh/bun/releases/latest` and Bun's official blog at `https://bun.sh/blog` or `https://bun.com/blog`. Resolve the target stable tag and publication date once for this run. Exclude canary and prereleases unless requested. Use semantic version ordering, not string ordering.
- Read the full official notes for every stable release after the repo pin through the target, including patch releases. Consult official API docs or tagged source for signatures, defaults, removed behavior, and gaps in the notes. Link sources beside the claims they support.
- If already current, report that and make no version churn. Do not downgrade a repo ahead of the latest stable release. If sources are unavailable or disagree, state the uncertainty and do not guess a version or claim the review is complete.

## Map changes to this repo

Read `docs/releasing.md`, `docs/architecture.md`, and `docs/testing.md` for current conventions. Search the code for each affected symbol and its callers. Include `node:*` APIs, Web APIs, build tools and test behavior, not just `Bun.*` calls.

Use these paths as starting points, and confirm them against the current tree:

| Bun change | Likely code to inspect |
| --- | --- |
| Image decoding, encoding, formats, transforms | `src/tools/image/` |
| Hashing, crypto, password algorithms | `src/tools/hash/`, `src/tools/password/` |
| JSON, JSONC, JSON5, JSONL, YAML, TOML, XML | `src/tools/convert/`, `src/config/loader.ts`, markdown front matter |
| Compression, decompression, archives | `src/tools/compress/` |
| Markdown parsing, HTML, terminal rendering | `src/tools/md/` |
| HTTP, WebSockets, TLS, fetch, DNS | `src/shared/serve.ts`, `src/tools/serve/`, markdown preview, `src/commands/update.ts` |
| Glob, file IO, streams, subprocesses | `src/shared/`, affected tool callers and scripts |
| Compile, bytecode, module loading, plugins | `scripts/build.ts`, `scripts/test-dist.ts`, `src/config/virtual-module.ts`, `.github/workflows/` |
| Runtime types, type checker, test runner, installs | `package.json`, `bun.lock`, `bunfig.toml`, tests, CI, and `website/package.json` when affected |

Classify relevant changes as required compatibility or security work, useful feature adoption, or no action with a brief reason. For new APIs, name the concrete CLI workflow they enable. Extend an existing tool when it fits; propose unrelated new commands separately. A Bun release does not require a wrapper for every new API.

Distinguish CLI flags, config, output data, and TUI behavior from the exported TypeScript API in `src/public.ts`. Trace each proposed change through its tests, fixtures, help, docs, config schemas and exports. Preserve established behavior unless an upstream change requires migration. Label inferred impact as an inference until code or a reproducer confirms it. Security fixes may require a rebuilt binary even when no source API changes are needed.

## Apply the smallest complete update

- Give a concise plan naming the target, required changes, useful additions, affected paths and checks. For an update request, continue into implementation without another approval checkpoint. For a check or plan-only request, stop after the assessment.
- Run checks with the exact target Bun version. Prefer an isolated installation when the installed version differs; do not silently upgrade the user's global Bun. Verify the runtime used by child processes and builds too. If the target cannot be run, report the blocker and do not present a pin change alone as a validated upgrade.
- Update `packageManager` as the single runtime pin. CI and `src/version.ts` derive it. Review resolved Bun types and refresh them only as needed for the target; `@types/bun: latest` in the manifest does not establish what is installed. Keep unrelated dependencies and lock entries out of the diff.
- Fix shared code once and adapt affected callers. Check hardcoded format lists, algorithm lists, schema enums and defaults against new capabilities. Add focused regression tests for changed behavior, then update affected CLI help, config, TUI, public types and tool docs.
- Update current version claims in `README.md`, `docs/getting-started.md`, and `docs/ci-pipeline.md`, plus other active claims found by searching the old version. `src/version.test.ts` checks the README and getting-started guide. Preserve historical changelog entries and example versions. Follow `docs/releasing.md` for generated assets, inspecting whether they actually change.
- Add a changeset for the runtime upgrade and user-visible adaptations. Use the existing release tooling for changelog/version generation when requested. Do not edit Homebrew release checksums or publish a release as part of local adaptation.

## Verify and report

Run `bun run check`, `bun test`, and `bun run test:dist` with the target runtime. The binary embeds Bun, so source tests alone are insufficient. Fix failures caused by the update. Separate pre-existing failures from regressions using evidence. Report local platform coverage; do not claim the macOS/Linux/Windows CI matrix passed unless its results were observed. Run website checks only when website code or its build behavior changed.

Keep the final report around 150 words, with this shape:

- Checked date, repo Bun, installed Bun, target Bun and release date, with the official release link.
- Relevant changes and required adaptations, with source links and affected paths. Say explicitly when no API changes are required.
- Useful additions implemented or proposed, or no applicable new features. Omit unrelated release-note details.
- Changes made and remaining tasks in priority order. For a plan-only request, list the concrete work still needed.
- Checks run and results, plus skipped checks, blockers or compatibility risks.

When there is no newer stable release, reduce this to the version comparison, source and any verification limits.
