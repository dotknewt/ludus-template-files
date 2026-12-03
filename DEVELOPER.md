# Developing ludus-template-files

## Rule for the repository root

Ludus registers every directory directly under a source's `templates/` as a
template. Keep only template directories at the root of this repository, next
to `README.md`, `DEVELOPER.md`, `LICENSE` and `AGENTS.md`.

## Changing a template

There is usually no separate checkout of this repository: work in the
`templates/` directory of a ludus-templates checkout, which is this
repository.

1. **Get on `main`.** A submodule starts on a detached commit. In
   `templates/`, run `git switch main` and `git pull --ff-only`. Done when
   `git status -sb` shows `main` level with `origin/main` and no changes.
2. **Edit and commit here.** Run Git inside `templates/`; the commit belongs
   to this repository, not to the source that mounts it. Done when
   `git status --short` in `templates/` is empty.
3. **Push this repository.** A source can only pin a commit that is on
   GitHub. The submodule remote is an HTTPS URL, so a push fails with "could
   not read Username" until the push URL is set once per working copy:
   `git remote set-url --push origin git@github.com:dotknewt/ludus-template-files.git`.
   Done when `git status -sb` shows `main` level with `origin/main`; only
   then continue.
4. **Bump the pointer in both sources.** In the
   [ludus-templates](https://github.com/dotknewt/ludus-templates) checkout
   and in the [awesome-ludus](https://github.com/dotknewt/awesome-ludus)
   checkout:

   ```sh
   git submodule update --init --remote templates
   git add templates
   git commit -m "Update templates"
   ```

   Done when `git submodule status templates` prints the same commit in both
   checkouts, with no `+` or `-` prefix.
5. **Update the template table.** When a template is added, renamed or
   removed, or gains or loses a README, update the template table in the
   ludus-templates README in that pointer commit.
6. **Check awesome-ludus.** Run
   `python3 -m unittest tests.test_blueprint_templates_static` there. It
   compares blueprint `template:` values with the `vm_name` of every
   template, so a rename or removal fails here until the blueprints follow.

## Worktrees and fresh clones

A new worktree or clone of either source has an empty `templates/`. Run
`git submodule update --init` in it before reading or testing templates.

## On the Ludus server

A registered source sees a new pointer after `ludus source sync <sourceID>`.
An installed template definition is replaced only with `--force`; a built
image changes only after `ludus templates build`.

## Template documentation

Put everything a user must know to build or use a template correctly in a
`README.md` inside the template's directory, even when another repository
owns the detail (for example a role that must be added before the build).
State the required steps there and link to the owner for reference material.
List the new README under "Template guides" in the root README. Notes for
people changing a template go in a `DEVELOPER.md` next to it.
