# Flare VM template

Template name (`vm_name`): `no-flare-vm-template`

## Required before building

The build runs the
[`badsectorlabs.ludus_flarevm`](https://github.com/badsectorlabs/ludus_flarevm)
role. Add it as the Ludus user that builds the template, or the build fails:

```sh
ludus ansible role add badsectorlabs.ludus_flarevm
```

## Install and build

```sh
ludus source add https://github.com/dotknewt/ludus-templates --templates no-flare-vm-template
ludus templates build -n no-flare-vm-template
```

Watch the build with `ludus templates logs -f` and check the result with
`ludus templates list`.
