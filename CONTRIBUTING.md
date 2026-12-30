# Contributing to KILOZED

Thank you for your interest in KILOZED. This guide applies to all repositories in the KILOZED organization unless a repository provides its own.

## Ways to Contribute

- Report design, fit, or print problems and documentation errors through the repository's issues.
- Suggest improvements through issues before starting substantial work, so the change can be discussed first.
- Suggest new features for KILOZED-E in the pinned [Ideas for KILOZED-E](https://github.com/KILOZED/mechanical/issues/8) issue. KILOZED keeps its current design; see [Design Scope](https://github.com/KILOZED/system/blob/main/docs/product-architecture.md#design-scope).
- Submit corrections and improvements through pull requests.

## Engineering Standards

Project-wide engineering standards are maintained in the [system repository](https://github.com/KILOZED/system):

- [Product Architecture](https://github.com/KILOZED/system/blob/main/docs/product-architecture.md)
- [Part Numbering](https://github.com/KILOZED/system/blob/main/docs/part-numbering.md)
- [Revision Policy](https://github.com/KILOZED/system/blob/main/docs/revision-policy.md)

Each design repository documents its own structure in `docs/repository-structure.md`.

## Pull Requests

- Keep each pull request focused on one coherent change.
- Follow the repository structure and naming conventions: lowercase, hyphen-separated directory and documentation filenames.
- Update documentation and the repository's `CHANGELOG.md` when the change affects users or released designs.
- Native design source files are the design authority. When changing a design, update the source files, not only the exported files.

## Commit Messages

Write a short summary in the imperative mood, for example `Correct badge opening clearance`. Add a body after a blank line when the reason for the change is not obvious.

## Developer Certificate of Origin

All contributions must be signed off under the [Developer Certificate of Origin](https://developercertificate.org/) (DCO). By signing off, you certify that you have the right to submit the contribution under the repository's license.

Sign off each commit with:

```sh
git commit -s
```

This adds a line to the commit message:

```text
Signed-off-by: Your Name <your.email@example.com>
```

Contributions that are not signed off cannot be accepted.

## License

KILOZED hardware designs and documentation are licensed under the CERN Open Hardware Licence Version 2 — Strongly Reciprocal (`CERN-OHL-S-2.0`). By contributing, you agree that your contribution is licensed under the license of the repository you contribute to. Contributors retain copyright in their contributions.

The license does not grant rights to the KILOZED name or logo.

## Code of Conduct

Participation in the KILOZED project is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).
