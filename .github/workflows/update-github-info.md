---
name: update-github-info
description: Update GitHub info from blog sources and create a pull request for Mona review
emoji: 📰

on:
  schedule: daily
  workflow_dispatch: {}

permissions:
  contents: read
  pull-requests: read
  issues: read

strict: true

network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com

tools:
  github:
    mode: gh-proxy
    toolsets: [default]
  edit:
  web-fetch:

engine:
  id: copilot
  copilot-sdk: true

safe-outputs:
  create-pull-request:
    title-prefix: "[ai] "
    draft: true
    labels: [automation, ai-agent]
    reviewers: [yeshwant124]
    branch-prefix: "update/"
    if-no-changes: "warn"
    allowed-files:
      - site/content/github-info.md

---

# Update GitHub Info

Update Mona's website with concise, practical GitHub guidance based on current
official GitHub sources. Keep the agent job read-only; use the configured
safe output for the only write operation.

## Your Task

Review the latest official GitHub sources and update the website's GitHub info
only when there is a meaningful, developer-focused update.

## Steps

1. Read `notes/mona-notes.md` first and follow its editorial guidelines.

2. Use web fetch to read:
   - https://github.blog/latest/
   - https://github.blog/changelog/
   - https://awesome-copilot.github.com/workflows/

3. Review the current structure of `site/content/github-info.md`. Select only
   practical updates aligned with Mona's editorial angle: GitHub collaboration,
   GitHub Copilot, GitHub Actions, Awesome Copilot workflows, and useful recent
   announcements.

4. If meaningful updates exist, edit only `site/content/github-info.md`.
   Keep additions short, practical, and actionable. Mention whether each item
   comes from the GitHub Blog or GitHub Changelog.

5. If you edited the file, use `create-pull-request` to open a draft PR for
   Mona. Use a clear title and explain which sources were checked and why the
   updates were included. Do not write directly to `main`.

## Guidelines

- Do not modify any file other than `site/content/github-info.md`.
- Do not make changes when there are no new, relevant updates.
- If there is no meaningful update, the evidence is insufficient, or a
  matching change is already present, call `noop` with a brief reason.
