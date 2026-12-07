---
title: Privacy policy
---

# Privacy policy

Last updated: 7 December 2026

This policy covers the Atlassian Forge apps published by Emmanuel Paul ("we"): **Cloture**, and the
earlier Close Room test build (`closeroom-spike`).

## What the apps do with your data

- They run entirely on Atlassian's Forge platform, inside your Atlassian site, and are eligible for
  Atlassian's "Runs on Atlassian" program. No data is sent to any server outside Atlassian.
- They read Jira work items in the project you choose (such as summary, status, assignee, due date,
  labels and issue links) and the display names of the people on them.
- When a signed-in user asks, they create sample work items and links, mark a task prepared, sign a
  task off and move it to Done. These requests run with that user's own Jira permissions.
- **Cloture also acts on its own** in one case: when a task in the close project reaches Done
  without a sign-off recorded in Cloture, it moves the task back and adds a comment explaining why.
- The Rovo agent sends the user's question and the app's results to Atlassian Rovo, which processes
  them under Atlassian's terms.

## What Cloture stores

Cloture keeps a small sign-off ledger in Forge storage, which Atlassian hosts with your site's app
data:

- the project chosen as the close project, and the month being closed;
- for each close task, who marked it prepared and who signed it off, as Atlassian account IDs, with
  the time of each;
- how many times a sign-off of that task was refused.

It stores no names, email addresses or work item contents. Account IDs are personal data, so
Cloture declares that it stores personal data.

## What we do not do

- We do not send your data outside Atlassian.
- We do not use analytics, tracking or advertising.
- We do not sell or share your data.

## Data retention

The ledger stays in Forge storage while Cloture is installed. Uninstalling the app removes its
stored data under Atlassian's Forge data retention rules. Everything else stays in your Jira site,
under your organization's own retention settings.

## Contact

Questions or requests: open an issue at <https://github.com/emmanuelist/forge-apps-legal/issues>.

## Changes

If this policy changes, we will update this page and its date.
