---
name: update-github-info
description: Update GitHub info from blog sources and create a pull request for Mona review
emoji: 📰

on:
  schedule:
    - cron: '0 0 * * *'  # Daily at midnight UTC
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

tools:
  github:
    mode: gh-proxy
    toolsets: [default]

engine: copilot-sdk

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

You are an AI agent helping maintain a website with GitHub guidance content.

## Your Task

Review GitHub's official sources and update the website's GitHub info based on latest announcements and documentation.

## Steps

1. **Read repository guidelines**: First, read `notes/mona-notes.md` to understand the editorial guidelines and style expectations.

2. **Fetch latest content**: 
   - Fetch https://github.blog/latest/ to get the latest GitHub blog posts
   - Fetch https://github.blog/changelog/ to get the GitHub changelog updates

3. **Analyze the fetched content**: Look for practical, developer-focused content that aligns with Mona's editorial angle (GitHub collaboration basics, GitHub Copilot, GitHub Actions, and recent blog/changelog stories).

4. **Update the content file**: 
   - Review `site/content/github-info.md` to understand the current structure
   - Identify what practical GitHub information from the latest sources is worth adding or updating
   - Update `site/content/github-info.md` with new sections that highlight recent and relevant GitHub announcements
   - Keep updates short, practical, and actionable
   - Always mention the source (GitHub Blog or GitHub Changelog) when referencing changes

5. **Create a pull request**: 
   - If you've made meaningful updates, create a pull request with the changes for Mona to review
   - Use a clear, descriptive PR title that explains what GitHub info was updated
   - Include in the PR body which sources were checked and why these updates were included
   - If no meaningful updates are needed, return `noop`

## Guidelines

- Keep all updates short and practical
- Focus on content that helps developers learn GitHub faster
- Always mention the source (GitHub Blog or Changelog) when making changes
- Ensure changes are submitted through a pull request for Mona's review before going live
- Do not make changes if there are no new, relevant updates to add
