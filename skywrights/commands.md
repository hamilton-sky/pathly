# Commands and rules of this repo

Agents read this before they plan or build. `skywrights check` reads the lines that start with a name and a colon.

Test: cd pathly-engine && python -m pytest -q
Test workflow: ci.yml
Protected: pathly-engine/runners/
Reviewer: claude
Mode: report

- **Test** runs all tests from the top of the repo.
- **Test workflow** is the file in `.github/workflows/` that runs them on every pull request.
- **Protected** files change only when an approved plan names them.
- **Reviewer** is `claude` or `codex`, and a model after it if you like.
- **Mode** is `report`, which blocks nothing, or `block`.
