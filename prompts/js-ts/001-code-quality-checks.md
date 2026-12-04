Add these commands to `package.json`:

- `typecheck` – verifies type correctness in the app, does not emit any files
- `fmt:check` – runs code formatter in "check" mode (does not do any write ops)
- `lint:check` – runs code linter in "check" mode (does not do any write ops)
- `fmt` – runs code formatter in "write" mode (auto-updates files)
- `lint` – runs code linter in "write" mode (auto-updates files)

`fmt` and `fmt:check` must cover JS/TS, Markdown (`.md`, `.mdx`), JSON (`.json`, `.jsonc`), TOML (`.toml`), CSS (`.css`, `.scss`, `.less`) and HTML (`.html`) files across the whole project. Do not scope them to `src/` or to JS/TS only.

The formatter must skip files that tools generate, so `fmt` never fights with the tool that writes them. This includes lockfiles (e.g. `pnpm-lock.yaml`), build and test output (e.g. `dist/`, `storybook-static/`, `coverage/`) and generated changelogs. Check what the formatter already ignores by default, and add the rest to its ignore config.

Create a github actions workflow that runs on every PR push and every push (merge) to main. Call it "quality check". It should do: 

1. `fmt:check`
2. `lint:check`
3. `typecheck`