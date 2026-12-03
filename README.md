# dotknewt ludus-template-files

Packer templates for [Ludus](https://docs.ludus.cloud). Each directory at the
root of this repository is one Ludus template.

This repository is not a Ludus source. Two sources mount it as a git submodule
at `templates/`:

- [dotknewt/ludus-templates](https://github.com/dotknewt/ludus-templates):
  the templates alone.
- [dotknewt/awesome-ludus](https://github.com/dotknewt/awesome-ludus): the
  blueprints that use them.

Register one of those sources to install the templates. The template table
and build instructions are in the ludus-templates README.

## Rule for the repository root

Ludus registers every directory directly under a source's `templates/` as a
template. Keep only template directories at the root of this repository, next
to `README.md`, `LICENSE` and `AGENTS.md`.

## Changing a template

1. Commit the change here and push it.
2. In each of the two sources, update the submodule pointer:

   ```sh
   git submodule update --remote templates
   git add templates
   git commit -m "Update templates"
   ```

## History

The history was split from `templates/` in `dotknewt/ludus-templates`.

## License

[AGPL-3.0-or-later](LICENSE)
