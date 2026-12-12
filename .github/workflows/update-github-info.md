---
name: update-github-info
description: Update the GitHub information page from the latest GitHub Blog and Changelog releases.
intent: Keep the GitHub information page current with concise, practical updates from official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
  copilot-requests: write
engine: copilot-sdk
strict: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    branch-prefix: update/github-info/
    draft: true
---

# Update GitHub Information

Update `site/content/github-info.md` with recent, practical GitHub information for Mona to review.

## Inputs

Read `notes/mona-notes.md` and follow its editorial guidance.

Use the `web-fetch` tool to fetch and review these official sources:
- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

## Task

1. Read the current `site/content/github-info.md`.
2. Use relevant updates from the GitHub Blog, GitHub Changelog, and Awesome Copilot workflows to update the page with short, practical summaries.
3. Keep updates relevant to the page's existing themes and editorial angle.
4. Mention the source whenever a change comes from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows.
5. Make only focused changes to `site/content/github-info.md`; do not modify other files.
6. If there is no material, accurate update, call `noop` with a brief reason and make no pull request.

## Pull Request

When the page has a meaningful update, use the `create-pull-request` safe output to open a pull request for Mona to review.

- Address the pull request to Mona for review.
- Use a concise title and summary.
- Explain which official sources informed the update.
- Do not write directly to the main branch.
