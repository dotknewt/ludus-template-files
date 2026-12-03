# dotknewt ludus-template-files

Packer templates for [Ludus](https://docs.ludus.cloud). Each directory at the
root of this repository is one Ludus template.

This repository is not a Ludus source. Two sources mount it as a git submodule
at `templates/`:

- [dotknewt/ludus-templates](https://github.com/dotknewt/ludus-templates):
  the templates alone.
- [dotknewt/awesome-ludus](https://github.com/dotknewt/awesome-ludus): the
  blueprints that use them.

Register one of those sources to install the templates. The
[ludus-templates README](https://github.com/dotknewt/ludus-templates#readme)
has the register and build commands and the template table.

## Template guides

A template that needs more than a plain build has a `README.md` in its own
directory with everything required to build and use it. Read it before
building that template:

- [no-commando-vm](no-commando-vm/README.md)
- [no-flare-vm](no-flare-vm/README.md)
- [windows-11-24h2-x64-no-enterprise-tpm](windows-11-24h2-x64-no-enterprise-tpm/README.md)
- [windows-server-2025-x64-no-standard](windows-server-2025-x64-no-standard/README.md)
- [windows-server-2025-x64-no-standard-tpm](windows-server-2025-x64-no-standard-tpm/README.md)

## Development

See [DEVELOPER.md](DEVELOPER.md) to add or change a template.

## History

The history was split from `templates/` in `dotknewt/ludus-templates`.

## License

[AGPL-3.0-or-later](LICENSE)
