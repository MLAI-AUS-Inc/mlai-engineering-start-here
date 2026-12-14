---
name: open-pr
description: Prepare or explicitly open a GitHub PR for MLAI work and draft a Slack request for human review.
---

# Prepare a pull request

Read the [shared rules](../../SKILLS.md#shared-rules) before acting.
Confirm the owning repository, target branch, intended commits and Plane
ticket. Inspect the complete diff and working tree. Preserve unrelated edits.
Search for an existing PR for the branch. If the ticket is missing, flag
the gap and never fabricate a link.

Check the repository’s validation instructions and review the results
against acceptance criteria. Report failures and unrun checks explicitly.
Use the [PR template](../../templates/pull-request.md). Link companion PRs
and explain any deployment order. State which documentation changed.

For a draft request return the text only. When authorised to publish,
push only the intended branch if requested or necessary for the requested
PR. Avoid force pushes. Reuse an existing PR where appropriate. Verify
the base, head commit, files, URL and actual check status. Distinguish
missing checks from passing checks.

Draft a short Slack message to Callum, Sam or Alan with the PR, Plane link,
validation and any specific review question. Send only when explicitly
asked. Leave merging and deployment outside this workflow.
