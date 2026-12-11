# Project context

## Observed architecture

This repository serves a static site from `public/`, with HTML, CSS, images, fonts, and static metadata. `scripts/update_videos.py` is a Python script that reads a YouTube Atom feed and can rewrite video markup and structured metadata in `public/index.html` and the date in `public/sitemap.xml`. The scheduled workflow runs it and may commit the generated changes to `main`.

No application framework, package manifest, declared Python dependency set, or automated test suite was observed in the repository at the time this document was written. The script imports Python standard-library modules. No local build command is documented or established by the inspected files.

## Commands and boundaries

- Inspect changes: `git status --short` and `git diff --check`.
- Review a proposed documentation patch: `git diff --stat` and inspect the complete diff.
- Python syntax-only check, without running the script: `python3 -c "import ast, pathlib; ast.parse(pathlib.Path('scripts/update_videos.py').read_text())"`.

Do not run `scripts/update_videos.py` as a documentation check: it makes an external feed request and can write public content and metadata. No package installation or build is required for documentation-only work.

## Deployment and scheduled automation

The observed `.github/workflows/deploy.yml` workflow has three triggers: pushes to `main`, manual `workflow_dispatch`, and cron schedule `17 */6 * * *` (minute 17 every six hours). It runs the Python feed-refresh script; if tracked files change, it configures a GitHub Actions bot identity, commits with `git commit -am`, and pushes. It then checks whether a Cloudflare Pages project exists, attempts to create it on HTTP 404, and runs the Pages deploy action against `public/` on branch `main`. No pull-request trigger is declared in this workflow.

The workflow declares `contents: write` and concurrency group `bravix-site-${{ github.ref_name }}` with `cancel-in-progress: true`. These are operational considerations: the job can write to repository contents and can cancel an in-progress run in the same concurrency group. This documentation records observed behavior; it does not authorize or propose changing the workflow.

A push or merge to `main` is production-sensitive and can start the workflow. Separately, the scheduled job may update and push feed-derived content. Recheck the remote `main` before branching and immediately before pushing a pull-request branch; if `main` advanced, preserve the bot's changes and rebase without overwriting generated content. Pull requests do not trigger this workflow based on the inspected trigger declaration. A merge to `main` requires separate owner release approval.

## Known unknowns

- Whether repository branch protection is enabled and which rules apply was not verified.
- No PR-triggered validation workflow or dedicated test command was observed; this does not establish that none exists outside the inspected workflow.
- External service behavior, credentials, account configuration, and production deployment outcomes were not tested.
- The precise contents of future feed updates and their effect on generated files cannot be predicted from this context document.
