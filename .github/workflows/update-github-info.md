---
name: update-github-info
description: Refresh Mona's GitHub Info page with practical, sourced updates from GitHub sources.
intent: Keep Mona's GitHub Info page accurate and practically useful by proposing concise, sourced updates for review.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
    - copilot
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Then
use web-fetch to read each of these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify recent official updates that are useful to developers and not already
covered by the page. Preserve its existing editorial direction and structure.
Make only concise, practical, factual changes to `site/content/github-info.md`.
For every new fact drawn from a source, include a direct link to the relevant
Blog, Changelog, or Awesome Copilot workflow entry. Do not invent details or
copy source text.

If any required file or source cannot be read, do not make speculative
changes; report the task as incomplete. If there are no meaningful new updates,
leave the page unchanged and call `noop` with a brief reason.

When the page has meaningful changes, use the configured `create-pull-request`
safe output once. Open a non-draft pull request with a concise summary and the
source links, and request Mona's review. Do not write directly to the default
branch or claim that the changes are published or merged.
