Install [actionlint](https://github.com/rhysd/actionlint) to lint the github actions workflows in `.github/workflows/`. Pin it to an exact version.

Add an `actionlint` command to `package.json` that runs it against all workflow files. It does not write any files.

Add an `actionlint` step to the "quality check" workflow.

If the repo already has a pre-commit hook (`lefthook.yml`), add an `actionlint` command to it as `prompts/js-ts/008-pre-commit-hook.md` describes.
