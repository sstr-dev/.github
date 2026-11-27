# Security policy

Thank you for helping keep the sstr-dev projects and their users safe.

## Reporting a vulnerability

Please **do not** open a public issue or discussion for security problems.

Report privately through GitHub instead:

1. Open the affected repository on GitHub, e.g.
   [modular-app](https://github.com/sstr-dev/modular-app).
2. Go to **Security → Report a vulnerability**.

For projects that are only on [Forgejo](https://code.sstr.dev/sstr-dev) (no
GitHub repository), report through
[sstr-dev/community](https://github.com/sstr-dev/community/security/advisories/new)
and name the project.

Please include:

- the project and the version or commit
- what an attacker can do, and under which conditions (e.g. logged in, same
  network)
- steps or a proof of concept to reproduce it
- any idea for a fix, if you have one

## What to expect

These are personal projects maintained in spare time, so this is best effort:

- an acknowledgement within about a week
- an assessment and, for confirmed issues, a fix or mitigation plan
- a published advisory with credit (unless you prefer to stay anonymous) once a
  fix is available

Please give a reasonable time to fix the problem before disclosing it publicly.

## Supported versions

Only the latest state of the default branch (and the latest release or container
image built from it) receives security fixes. Older versions are not patched;
please update first and check whether the problem still exists.

## Scope

In scope: code, configuration, and container images published in the sstr-dev
repositories.

Out of scope: vulnerabilities in third-party software these projects use (please
report them upstream), and issues in your own deployment that come from its
configuration (e.g. a service exposed to the internet without authentication).
