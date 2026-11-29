# Working in this repository

My defaults for my repositories on GitHub.
[README.md](README.md) says what is in it.

- **Check every change** with `mise run check`; it must pass before a change is proposed.
- **This repository meets my requirements** for public repositories, those of the `repo-requirements` plugin of [claude-plugins](https://github.com/RemkoMolier/claude-plugins): `/repo-requirements:public` shows where it stands.
- **Commits** follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `type(scope): description`, such as `docs(markdown): explain lazy numbering`.
  `mise run check` checks the whole history with cocogitto.
- **GitHub settings** are not changed by an agent: say what to set, and let me do it.
- **Pull requests** reach `main` as one squashed commit, which GitHub signs and whose message is the pull request's title: it follows Conventional Commits, and cannot be corrected later ([merge a pull request](docs/runbooks/merge-a-pull-request.md)).
  Commits on a branch need no signature, and an agent's have none (`git commit --no-gpg-sign`).
