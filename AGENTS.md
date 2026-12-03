# Template files

Each directory at the root of this repository is one Ludus Packer template.
Two Ludus sources mount this repository as their `templates/` submodule:
`dotknewt/ludus-templates` (templates only) and `dotknewt/awesome-ludus`
(blueprints). There is no separate checkout: work in the `templates/`
directory of the `ludus-templates` checkout, which is this repository.

Before adding, changing, renaming or removing a template, read
[DEVELOPER.md](DEVELOPER.md) and follow "Changing a template" step by step,
including each "Done when" check. It also holds the rule for the repository
root and where template documentation goes.

## Rules for agents

- **Pushing needs the operator's authorization**, for this repository and for
  each of the two sources. If it is missing at step 3, stop there and report
  the unpushed commit; do not bump a pointer to a commit that is not on
  GitHub.
- **Server actions need the operator's authorization**: `ludus source sync`,
  installing a template with `--force`, and `ludus templates build`.
- **Report** the commit of this repository, the two pointer commits, and
  which of the three are pushed.
