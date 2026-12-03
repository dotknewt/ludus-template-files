# Developing ludus-template-files

## Rule for the repository root

Ludus registers every directory directly under a source's `templates/` as a
template. Keep only template directories at the root of this repository, next
to `README.md`, `DEVELOPER.md`, `LICENSE` and `AGENTS.md`.

## Changing a template

1. Commit the change here and push it.
2. In each of the two sources that mount this repository
   ([ludus-templates](https://github.com/dotknewt/ludus-templates) and
   [awesome-ludus](https://github.com/dotknewt/awesome-ludus)), update the
   submodule pointer:

   ```sh
   git submodule update --init --remote templates
   git add templates
   git commit -m "Update templates"
   ```

3. When a template is added, renamed or removed, or gains or loses a README,
   update the template table in the ludus-templates README in that pointer
   commit.

## Template documentation

Put everything a user must know to build or use a template correctly in a
`README.md` inside the template's directory, even when another repository
owns the detail (for example a role that must be added before the build).
State the required steps there and link to the owner for reference material.
List the new README under "Template guides" in the root README. Notes for
people changing a template go in a `DEVELOPER.md` next to it.
