# Contributing to Oxleaf

Thank you for your interest in Oxleaf. This guide holds for every repository of the
[Oxleaf organization](https://github.com/oxleaf) that has no `CONTRIBUTING.md` of its own.

**Bug fixes and performance improvements are welcome. A pull request for a new feature without
prior agreement is closed.**

Oxleaf is designed by its maintainers around a clear
[vision](https://github.com/oxleaf/cms/blob/main/VISION.md), and new features are planned on the
[roadmap](https://github.com/oxleaf/cms/blob/main/ROADMAP.md). We keep the scope small on purpose:
every feature is code someone maintains for years.

## Security problems

Never report a security problem in a public issue or pull request. Read
[SECURITY.md](SECURITY.md) and report it privately from the **Security** tab of the repository.

## Report a bug or a performance problem

Open an issue in the repository where the problem is, with the bug or performance form.

- Search the open and closed issues first.
- Report one problem per issue.
- Give the fewest steps that show it. A small public repository or a failing test helps most.
- For performance, give numbers: before and after, how you measured, and on what machine.

Issues are not for feature requests or support questions.

## Before you open a pull request

- **A small, clear fix:** open the pull request. An issue first is not needed.
- **A larger change, or a change in behaviour:** open an issue first, and wait until a maintainer
  labels it `status/accepted`.
- **A feature:** only for an issue labelled `kind/feature` and `status/accepted`. Other feature
  pull requests are closed.
- Keep one change per pull request. A refactor goes in a pull request of its own.

## Branches and releases

- `main` is the only long-lived branch. Fork the repository, work on a short-lived branch
  (`fix/…`, `feature/…` or `chore/…`), and open your pull request against `main`.
- A pull request lands with a merge commit once CI is green and a maintainer has approved it. Only
  the maintainers merge.
- Releases are [SemVer](https://semver.org) tags on `main`: `v0.1.0-alpha.1`, then `-beta.1`, then
  `v0.1.0`. Each repository has its own version line.

## Set up and checks

Each repository pins its tools, such as Rust in `rust-toolchain.toml`
([rustup](https://rustup.rs) installs the right version for you), and lists its checks in its
`AGENTS.md`. CI runs the same checks. Run them before you push.

## Tests

- A bug fix adds a test that fails without the fix.
- A performance change shows its numbers in the pull request.

## Commits and pull requests

Every repository installs the
[`git-conventions`](https://github.com/oxleaf/skills/blob/main/skills/git-conventions/SKILL.md)
skill in `.agents/skills/`, which holds these rules for your agent.

- Commit subjects follow [Conventional Commits](https://www.conventionalcommits.org), with the area
  in brackets: `fix(rounding): keep the sign of a negative amount`, `perf(rates): …`, `docs: …`.
- Write the pull request description yourself: what changes, why, and how you tested it.

## Using AI tools

Oxleaf itself is built with agents, so use AI tools as much as you like. Just no slop: understand
what you submit and stand behind it. Mass-generated issues and pull requests are closed.

## Be kind

Be friendly and to the point. The maintainers may close, lock or delete anything, and block anyone,
that does not help Oxleaf.

## No support

Oxleaf is free and open source and comes as is. The maintainers give no support and make no promises
about replies or fixes. Issues are for bugs and performance only.

## License

The Oxleaf repositories are MIT licensed; each has its own `LICENSE`. By contributing, you agree
that your contribution is licensed under the same terms.
