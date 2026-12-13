# How we work at Nexstrides

These rules apply to every Nexstrides repository. A repository's own README adds how to run, test and release that product.

## The flow

1. **Start from an issue.** Open one (or pick one) and label it. Small fixes can skip this.
2. **Branch from `main`.** Use a short-lived branch named after the change: `feat/weekly-export`, `fix/login-redirect`, `chore/update-deps`, `docs/setup-guide`.
3. **Commit in small steps** with [Conventional Commit](https://www.conventionalcommits.org/) messages (below).
4. **Open a pull request early.** A draft is fine. Fill in the template and link the issue (`Closes #12`).
5. **Get it green.** Checks must pass before merging. Review your own diff before asking for a review.
6. **Squash-merge.** The pull request title becomes the commit on `main`, and the branch is deleted automatically.

`main` must always be releasable. Never push to it directly. If your branch falls behind, use **Update branch** on the pull request.

## Commit messages and pull request titles

```
type(optional scope): short summary in the imperative
```

| Type | Use for |
|---|---|
| `feat` | A new feature for users |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `refactor` | Code change that doesn't change behavior |
| `perf` | Performance improvement |
| `test` | Adding or fixing tests |
| `build` / `ci` | Build system, dependencies, CI workflows |
| `chore` | Anything else that doesn't touch the product |
| `revert` | Reverting an earlier change |

Add `!` after the type for a breaking change (`feat!: drop Windows 7 support`). Examples:

- `feat(inbox): show unread count per account`
- `fix: keep session after password change`
- `docs: explain how to run the API locally`

Because we squash-merge, **the pull request title is what lands on `main`**, so it must follow this format too.

## Pull requests

- Keep each one focused on a single change. Smaller pull requests get merged faster and break less.
- Say **what** changed, **why**, and **how you tested it**. Add screenshots for anything visible.
- Update the README or docs in the same pull request when behavior changes.
- Never commit secrets, passwords, tokens or customer data. Use `.env` files (ignored by git) locally and GitHub or Vercel secrets for deployments.
- Reviews: approval is not required while the team is one person. It becomes required as soon as a second engineer joins.

## Labels

| Label | Meaning |
|---|---|
| `bug`, `feature`, `chore`, `docs`, `security`, `dependencies` | What kind of work it is |
| `priority: high`, `priority: low` | How urgent it is (no label means normal) |
| `needs triage` | New and not yet reviewed |
| `blocked` | Waiting on something else |

## Releases

Each product's README explains how it is released. In general:

- **Web apps** deploy to production when a pull request is merged to `main`.
- **Desktop apps** use [semantic versioning](https://semver.org/): bump the version in the pull request that should ship, and the release workflow builds and publishes it.

## Security

Report vulnerabilities privately, never in a public issue. See [SECURITY.md](SECURITY.md).
