# Security policy

This policy holds for every repository of the [Oxleaf organization](https://github.com/oxleaf)
that has no `SECURITY.md` of its own.

Please do not report a security problem in a public issue, pull request or comment.

## Report a vulnerability

Use GitHub's private vulnerability reporting: open the **Security** tab of the repository where the
problem is and choose **Report a vulnerability**. Only the maintainers see the report.

Tell us:

- what an attacker can do, and what they need first: an account, a role, a token, or only network
  access;
- the version, tag or commit you use;
- the fewest steps or the smallest code that show it.

## What happens next

Oxleaf is free and open source, and it comes as is, without a warranty (see the `LICENSE` of the
repository). The maintainers look at reports when they can. There is no promised response time and
no promise of a fix. When a fix ships, we publish an advisory and credit you unless you ask us not
to.

Please do not share details before a fix is out.

## Supported versions

Security fixes go to `main` and the next release of the repository. Only the latest release is
supported.

## Scope

Problems in a dependency are not a vulnerability in Oxleaf. Report those to their maintainers. Tell
us too when Oxleaf uses the dependency in a way that makes it worse.
