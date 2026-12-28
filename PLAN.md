# Zod Task Factory design

## What we build

A pipeline that reads `colinhacks/zod` at a fixed commit and emits **≥5 feature-development tasks** as Harbor 0.25.x packages, each proven by Harbor `nop` = 0.0 and `oracle` = 1.0.

- Base: zod `v4.6.7` = `b500a2ee95134f81d74da7911d7378dd2853d042` (must build + pass tests in Docker first; fall back to v4.6.6 if not).
- Pipeline language: Python (Harbor is Python). Tasks run in zod's own toolchain: Node, pnpm, vitest.
- Rules: features only (no bug fixes), must not already exist upstream, 5 tasks differing in behaviour, no network/credentials in tests.

### Task package (one folder per task)
The format is frozen from `tasks/golden-zod-semver`. **`TASK_FORMAT.md` is the source of truth.**
Reward: any regression fails → 0; else share of feature tests passing.

### Pipeline stages
1. **Snapshot**: clone at base commit and index the source, public API and existing tests.
2. **Propose**: the LLM suggests about 12 feature ideas grounded in the code. Drop any that already exist upstream (grep the source and changelog), then pick the 5 that differ most in behaviour.
3. **Generate**: for each idea, produce the solution patch, new vitest tests and instruction.md.
4. **Validate**: run in Docker. Without the patch the new tests must fail and the existing ones pass; with the patch everything passes. Then run `harbor run -a nop` and `-a oracle`.
5. **Repair**: on failure, feed the logs back to the generator, up to 3 tries. Each fix is logged.
6. **Mutation check**: break the solution on purpose and confirm the tests catch it.
7. **Package**: write the Harbor folders, f2p/p2p JSON and a validation report.

### Environment finding
- **What's broken upstream:**
  - At v4.6.7, zod's declared package manager is `nub@0.8.3`. We avoided it as a precaution: zod's `release.yml` records a 2026-09-21 incident where a stolen nubjs/nub push credential was used to publish packages. Cite that workflow comment and don't claim nub@0.8.3 itself is compromised.
  - Every `package.json` script calls `nub`, so `pnpm build` and `pnpm test` fail with "nub: not found".
  - It has no pnpm workspace file.
  - Its lockfile fails `--frozen-lockfile`.
- **Our fix:** a reproducible build with **pnpm only**:
  - the workspace file is written and git-excluded
  - the lockfile is restored after install
  - `git status` is clean
- **Result:** 8323/8323 tests green.
- **Kept out of p2p:** tests that only exercise the toolchain (resolution/attw, docs).
- **Test ID:** `<project>::<file>::<fullName>`. Each feature must pass in both the `zod` and `compile-mode` projects.

## Sources
- Harbor docs: https://docs.harborframework.com/ (task format, `harbor task init`, examples/tasks/hello-world, adapters/swebench)
- Repo: https://github.com/colinhacks/zod
