# Template files

Each directory at the root of this repository is one Ludus Packer template.
Two Ludus sources mount this repository as their `templates/` submodule:
`dotknewt/ludus-templates` (templates only) and `dotknewt/awesome-ludus`
(blueprints). There is no separate checkout: work in the `templates/`
directory of the `ludus-templates` checkout, which is this repository.

Keep only template directories at the root, next to `README.md`, `DEVELOPER.md`,
`LICENSE` and this file. Ludus registers every root directory as a template.

## Change a template

1. **Get on `main`.** A submodule starts on a detached commit. In
   `templates/`, run `git switch main` and `git pull --ff-only`. Done when
   `git status -sb` shows `main` level with `origin/main` and no changes.
2. **Edit and commit here.** Run Git inside `templates/`; the commit belongs
   to this repository, not to the source that mounts it. Done when
   `git status --short` in `templates/` is empty.
3. **Push this repository.** A source can only pin a commit that is on
   GitHub. Pushing needs the operator's authorization; if it is missing,
   stop here and report the unpushed commit. The submodule remote is an
   HTTPS URL, so a push fails with "could not read Username" until the push
   URL is set once per working copy:
   `git remote set-url --push origin git@github.com:dotknewt/ludus-template-files.git`.
   Done when `git status -sb` shows `main` level with `origin/main`; only
   then continue.
4. **Bump the pointer in both sources.** In the `ludus-templates` checkout
   and in the `awesome-ludus` checkout:

   ```sh
   git submodule update --init --remote templates
   git add templates
   git commit -m "Update templates"
   ```

   Done when `git submodule status templates` prints the same commit in both
   checkouts, with no `+` or `-` prefix.
5. **Check awesome-ludus.** Run
   `python3 -m unittest tests.test_blueprint_templates_static` there. It
   compares blueprint `template:` values with the `vm_name` of every
   template, so a rename or removal fails here until the blueprints follow.
6. **Report.** Give the commit of this repository, the two pointer commits,
   and which of the three are pushed. Pushing the sources also needs
   authorization.

## Worktrees and fresh clones

A new worktree or clone of either source has an empty `templates/`. Run
`git submodule update --init` in it before reading or testing templates.

## On the Ludus server

A registered source sees a new pointer after `ludus source sync <sourceID>`.
An installed template definition is replaced only with `--force`; a built
image changes only after `ludus templates build`. Server actions need the
operator's authorization.
