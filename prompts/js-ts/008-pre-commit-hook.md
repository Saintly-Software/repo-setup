Add a git pre-commit hook that lints and formats staged files.

- Use [lefthook](https://lefthook.dev). Add it as a root dev dependency, pinned to an exact version.
- If pnpm blocks lefthook's install script, allow it in `pnpm-workspace.yaml` (`allowBuilds`). The script installs the git hook on `pnpm install` and does nothing when `CI` is set, so CI and Docker builds are unaffected. Do not add a `prepare: lefthook install` script; it fails in builds that have no `.git` directory.
- Put the hook config in `lefthook.yml` at the repo root.
- The hook must only touch staged files (`{staged_files}`), never the whole repo.
- Run the linter and formatter in "write" mode, and use `stage_fixed: true` so their fixes are re-staged.
- Restrict each command with a `glob` to the file types its tool supports, so unsupported files are never passed to it. The formatter's glob must cover every file type `fmt` formats, so the hook formats the same files as CI checks. Use lefthook's `exclude` to skip the generated files `fmt` ignores (e.g. `pnpm-lock.yaml`), since a staged lockfile still matches the glob.
- The linter must fail the commit on the same problems the "quality check" workflow fails on. Do not make it stricter or looser than CI.
- Keep the hook fast. Do not run typechecking, tests, builds or whole-project checks; those stay in CI.
- If the repo has an `actionlint` command, add a hook command that runs actionlint on staged workflow files (`.github/workflows/*.{yml,yaml}`).
- If the repo has a `yaml:lint` command, add a hook command that runs yamllint on staged `.yml` / `.yaml` files. Run it after the formatter so it checks the formatted files.
- Both are check-only. Pass the staged files to the tool directly with the same config as the `package.json` command, which checks the whole project.
- If the repo has other languages with their own formatter (e.g. `rustfmt` for Rust, `ruff format` for Python), add a command for each, also limited to staged files.

Test it before committing: stage a badly formatted file and check that the commit contains the fixed version, then stage a file with a lint error and check that the commit is blocked. Delete the test files afterwards.

Add a line to the README saying `pnpm install` sets up the hook, what it runs, and how to skip it (`git commit --no-verify` or `LEFTHOOK=0`).
