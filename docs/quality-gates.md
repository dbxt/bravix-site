# Quality gates and release safety

## Current checks

No automated test suite, package-based lint command, or pull-request validation workflow was observed in the repository files inspected. The deploy workflow is not a PR test suite. For documentation-only changes, use targeted checks: inspect the exact diff, run `git diff --check`, verify referenced local documentation paths, and record the tested commit and command exit codes. Do not add frameworks or claim checks that were not run.

For changes that touch Python, a syntax-only check can be run with `python3 -c "import ast, pathlib; ast.parse(pathlib.Path('scripts/update_videos.py').read_text())"`; this does not exercise network behavior. Do not run the feed-refresh script as a routine test: it contacts an external feed and may change public files.

## Integrity and release

Treat `main` as the protected baseline regardless of whether repository protection settings have been verified. Its integrity matters because pushes trigger the live deployment workflow, and the scheduled workflow also refreshes feed-derived data and may push commits to `main`. Do not push directly to `main` or overwrite scheduled bot changes. Fetch and compare remote `main` before creating a branch and immediately before pushing a PR branch; if it has advanced, rebase safely while preserving the newer changes.

The workflow is triggered by push to `main`, manual dispatch, and schedule `17 */6 * * *`; it does not declare a pull-request trigger. It has repository `contents: write` permission and concurrency cancellation enabled for a ref-name group. Merging a PR to `main` can therefore initiate real deployment and feed refresh. Owner approval of the code review is not release approval: obtain separate explicit owner approval for the exact revision before any merge. Do not dispatch the workflow, deploy, contact external services, or incur spend without authorization.

## Requirements and evidence

Keep approved task requirements in the owner-designated contract or issue; see [`requirements/README.md`](requirements/README.md). Preserve existing baselines and scope. Report outcomes honestly, including blocked checks, environment limitations, and known scheduler drift. By default, allow one targeted remediation round before escalating unresolved issues; this stop rule does not waive requirements.
