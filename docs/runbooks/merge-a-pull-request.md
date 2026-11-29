# Merge a pull request

The owner does this, in a clone of the repository.

## Before you start

- The pull request is ready, reviewed, and its check passed.
- GitHub keeps your e-mail address private, as the commit on `main` would show it: <https://github.com/settings/emails>.

## Steps

1. Name the commit that was reviewed, and see that it is still the pull request's last one.
   The second command prints `as reviewed`, and the third one that the check passed.

   ```sh
   PR=1 REVIEWED=0123456789abcdef0123456789abcdef01234567  # the number, and the whole commit id
   test "$(gh pr view "$PR" --json headRefOid --jq .headRefOid)" = "$REVIEWED" && echo "as reviewed"
   gh pr checks "$PR" --required
   gh pr view "$PR" --json mergeStateStatus --jq .mergeStateStatus
   ```

1. If the last line is `BEHIND`, `main` has moved: bring the pull request up to date, and start again when its check has passed.
   It has a new commit then, to be looked at like the others.

   ```sh
   gh pr update-branch "$PR"
   ```

1. Read the title: it becomes the message of the commit on `main`, and cannot be corrected there.

   ```sh
   TITLE=$(gh pr view "$PR" --json title --jq .title) && echo "$TITLE"
   ```

1. Squash exactly this commit, with this title and the number.

   ```sh
   gh pr merge "$PR" --squash --match-head-commit "$REVIEWED" --subject "$TITLE (#$PR)" --body ""
   ```

## Check

- `main` has exactly the reviewed content, if nothing else was merged since; the last command prints `same content`:

  ```sh
  git fetch origin main "pull/$PR/head"
  git diff --exit-code "$REVIEWED" origin/main && echo "same content"
  ```

- Its commit is signed, has the title and the number as its message, and shows no address but GitHub's noreply one; the first line is `true`:

  ```sh
  gh api "repos/{owner}/{repo}/commits/main" --jq '.commit | .verification.verified, .message, .author.email'
  ```

## If it fails

- **GitHub refuses the merge:** nothing has changed; what it says is usually that the branch is behind, or that its last commit is another one.
- **The wrong change is on `main`:** it stays in the history.
  Revert it in a pull request, with `git revert --no-commit` and a message of the type `revert`.
- **The message on `main` is no Conventional Commit:** every check fails from then on, as it looks at the whole history.
  A pull request has to take that one commit out of what `cog check` looks at.
