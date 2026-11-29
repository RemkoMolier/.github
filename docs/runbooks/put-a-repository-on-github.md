# Put a repository on GitHub

The owner does this once for a new public repository, in its folder, with the signing key at hand.

## Before you start

- Its check passes, and the `public` skill of `repo-requirements` finds nothing that fails.
- It has been reviewed, its files as well as what must not be published.
- GitHub keeps your e-mail address private, as every merge would show it otherwise: <https://github.com/settings/emails>.

## Steps

1. Sign the first commit: the Nitrokey blinks, and waits about 15 seconds for a touch.
   The last command has to print `G`, a good signature, and the noreply address.

   ```sh
   git add -A
   git status --short
   git commit -m "chore: start the repository"
   git log --format='%G? %ae %s'
   ```

1. Create the repository, public and empty.
   `gh` only adds it as the remote `origin`; nothing is pushed.

   ```sh
   DESCRIPTION="What the repository is"  # in one line, as on the profile
   gh repo create "RemkoMolier/$(basename "$PWD")" --public --description "$DESCRIPTION" --source . --remote origin
   git remote -v
   ```

1. Keep only "Squash and merge", with the pull request's title as the only message, and turn on issues, secret scanning and its push protection ([requirements 11, P3 and P6](https://github.com/RemkoMolier/claude-plugins/tree/main/plugins/repo-requirements/skills)).

   ```sh
   gh api --silent -X PATCH "repos/{owner}/{repo}" \
     -F has_issues=true \
     -F allow_squash_merge=true -F allow_rebase_merge=false -F allow_merge_commit=false \
     -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=BLANK \
     -F delete_branch_on_merge=true \
     -f 'security_and_analysis[secret_scanning][status]=enabled' \
     -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled'
   ```

1. Restrict what workflows may do (requirements 8 and P8).

   ```sh
   gh api --silent -X PUT "repos/{owner}/{repo}/actions/permissions" \
     -F enabled=true -f allowed_actions=all -F sha_pinning_required=true
   gh api --silent -X PUT "repos/{owner}/{repo}/actions/permissions/workflow" \
     -f default_workflow_permissions=read -F can_approve_pull_request_reviews=false
   gh api --silent -X PUT "repos/{owner}/{repo}/actions/permissions/fork-pr-contributor-approval" \
     -f approval_policy=all_external_contributors
   ```

1. Turn on Dependabot's alerts without its pull requests, and private vulnerability reporting (requirements 10 and P7).

   ```sh
   gh api --silent -X PUT "repos/{owner}/{repo}/vulnerability-alerts"
   gh api --silent -X DELETE "repos/{owner}/{repo}/automated-security-fixes"
   gh api --silent -X PUT "repos/{owner}/{repo}/private-vulnerability-reporting"
   ```

1. See that the settings took, as a step that was left out says nothing.
   The answers have to be `204`, `true`, `read`, `true`, `all_external_contributors`, `PR_TITLE` and `enabled`, one a line.

   ```sh
   gh api -i "repos/{owner}/{repo}/vulnerability-alerts" | sed -n '1s/.* \([0-9][0-9][0-9]\) .*/\1/p'
   gh api "repos/{owner}/{repo}/private-vulnerability-reporting" --jq .enabled
   gh api "repos/{owner}/{repo}/actions/permissions/workflow" --jq .default_workflow_permissions
   gh api "repos/{owner}/{repo}/actions/permissions" --jq .sha_pinning_required
   gh api "repos/{owner}/{repo}/actions/permissions/fork-pr-contributor-approval" --jq .approval_policy
   gh api "repos/{owner}/{repo}" --jq '.squash_merge_commit_title, .security_and_analysis.secret_scanning_push_protection.status'
   ```

1. If the repository makes releases, keep them and their tags from changing, and branches from having their names (requirement 13).

   ```sh
   gh api --silent -X PUT "repos/{owner}/{repo}/immutable-releases"
   echo '{
     "name": "releases",
     "target": "tag",
     "enforcement": "active",
     "bypass_actors": [],
     "conditions": { "ref_name": { "include": ["refs/tags/v*.*.*", "refs/tags/*--v*.*.*"], "exclude": [] } },
     "rules": [{ "type": "update" }, { "type": "deletion" }]
   }' | gh api --silent -X POST "repos/{owner}/{repo}/rulesets" --input -
   echo '{
     "name": "release names",
     "target": "branch",
     "enforcement": "active",
     "bypass_actors": [],
     "conditions": { "ref_name": { "include": ["refs/heads/v*.*.*", "refs/heads/*--v*.*.*"], "exclude": [] } },
     "rules": [{ "type": "creation" }, { "type": "update" }]
   }' | gh api --silent -X POST "repos/{owner}/{repo}/rulesets" --input -
   ```

1. Publish the first commit, and protect `main` at once: from then on it only changes through pull requests (requirement 11).
   15368 is GitHub Actions: no other app can report the check.

   ```sh
   git push -u origin main &&
   echo '{
     "name": "main",
     "target": "branch",
     "enforcement": "active",
     "bypass_actors": [],
     "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
     "rules": [
       { "type": "required_linear_history" },
       { "type": "non_fast_forward" },
       { "type": "deletion" },
       {
         "type": "pull_request",
         "parameters": {
           "allowed_merge_methods": ["squash"],
           "required_approving_review_count": 0,
           "dismiss_stale_reviews_on_push": false,
           "require_code_owner_review": false,
           "require_last_push_approval": false,
           "required_review_thread_resolution": false
         }
       },
       {
         "type": "required_status_checks",
         "parameters": {
           "strict_required_status_checks_policy": true,
           "do_not_enforce_on_create": false,
           "required_status_checks": [{ "context": "check", "integration_id": 15368 }]
         }
       }
     ]
   }' | gh api --silent -X POST "repos/{owner}/{repo}/rulesets" --input -
   ```

1. Wait for the first commit's check.

   ```sh
   gh run list
   gh run watch --exit-status "$(gh run list --limit 1 --json databaseId --jq '.[0].databaseId')"
   ```

1. Let Renovate in, if its app may only see selected repositories: <https://github.com/settings/installations>.

## Check

- `main` takes nothing but pull requests; a push of an empty commit is refused, and says why:

  ```sh
  git switch --detach
  git commit --allow-empty --no-gpg-sign -m "chore: try a direct push, which has to be refused"
  git push origin HEAD:refs/heads/main
  git switch -
  ```

- The `public` skill of `repo-requirements` finds nothing that fails, once Renovate has opened its first issue or pull request.

## If it fails

- **Before the push:** nothing of the repository is on GitHub but its name and description; every step can be run again.
- **The push went through, but the ruleset did not:** run the second half of that step, from `echo`, at once; until then, only the owner can push.
- **The first check fails:** the fix is a pull request like any other, which gets a check of its own.
- **Something went out that must not be public:** make the repository private first, and only then look at what it was; a secret counts as known, so replace it.
