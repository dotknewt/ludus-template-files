# Commando VM template

Template name (`vm_name`): `no-commando-vm-template`

## Required before building

The build runs the
[`badsectorlabs.ludus_commandovm`](https://github.com/badsectorlabs/ludus_commandovm)
role. Add it as the Ludus user that builds the template, or the build fails:

```sh
ludus ansible role add badsectorlabs.ludus_commandovm
```

## Install and build

```sh
ludus source add https://github.com/dotknewt/ludus-templates --templates no-commando-vm-template
ludus templates build -n no-commando-vm-template
```

Watch the build with `ludus templates logs -f` and check the result with
`ludus templates list`.
