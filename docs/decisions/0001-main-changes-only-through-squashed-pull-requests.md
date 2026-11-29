---
status: accepted
date: 2026-11-29
---

# Main changes only through squashed pull requests

## Context and Problem Statement

`main` should hold only signed commits that the check passed on, in a line.
Work on a pull request, by an agent for example, should not need a signing key.
That leaves open who signs what reaches `main`, and whether the owner may push there directly.

## Considered Options

- Squash: the forge makes one signed commit of a pull request, and nobody pushes to `main`
- Squash, and signed commits that the owner pushes to `main`
- Fast-forward: the owner signs a pull request's commits at the merge, and pushes them to `main`
- Rebase or merge commits

## Decision Outcome

Chosen option: "Squash", because every change takes the same way, and nobody needs a key or an exception from the rules for it.
With direct pushes, the rules would have to tell the owner's commits from others, and GitHub's rule for signed commits can block the squash of unsigned ones.
A fast-forward takes the key and a push for every merge.
A rebase makes unsigned commits, and a merge commit is not linear.
What the rules have to ask for is [requirement 11](https://github.com/RemkoMolier/claude-plugins/blob/main/plugins/repo-requirements/skills/minimum/requirements.md#11-protected-main), and [merge a pull request](../runbooks/merge-a-pull-request.md) has the steps.

### Consequences

- Good, because every commit on `main` is signed, and the check passed on its content, as the pull request has the check.
- Good, because the way is the same for the owner, an agent and Renovate.
- Good, because the rules apply to everyone, without an exception for the owner.
- Bad, because the signature is the forge's: it says that the forge made the commit, not that the owner's key approved it.
- Bad, because a pull request's commits become one, and its title that commit's message, which cannot be corrected later: the check tests the title.
  Nothing tests a message that is written while merging, so a pull request is merged with the runbook's command, not on the website.
- Bad, because the smallest change takes a pull request, which has to be brought up to date when `main` has moved.
- Bad, because whoever may write to the repository can merge a pull request of their own, and one that changes the check itself; whoever may administer it can change the rules.
