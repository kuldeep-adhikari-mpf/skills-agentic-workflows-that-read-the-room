---
name: update-github-info
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:

permissions:
  contents: read

engine:
  id: copilot
  copilot-sdk: true

model-routing: false

tools:
  edit:
  web-fetch:

network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com

safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
---

# Update GitHub info

1. Read `notes/mona-notes.md` and follow Mona's editorial guidance.
2. Use web fetch to read:
   - https://github.blog/latest/
   - https://github.blog/changelog/
   - https://awesome-copilot.github.com/workflows/
3. Review the current `site/content/github-info.md`.
4. Update `site/content/github-info.md` with concise, practical GitHub information based on the fetched sources and Mona's notes. Keep summaries short, prefer updates that help developers learn GitHub faster, and mention the source whenever a change comes from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows.
5. Do not write directly to the default branch. Use the edit tool to prepare the change, then use the `create-pull-request` safe output to open a pull request for Mona to review. Include a clear summary of the updates and source links in the pull request description.
