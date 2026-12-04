# FlareVM Norwegian template

Template name (`vm_name`): `no-flare-vm-template`

## Required before building

The build runs `dotknewt.ludus_flarevm`, the
[dotknewt/ludus_flarevm](https://github.com/dotknewt/ludus_flarevm) fork of
[badsectorlabs/ludus_flarevm](https://github.com/badsectorlabs/ludus_flarevm).
The fork retries the wait for the Flare install up to 20 times
(`ludus_flarevm_wait_max_retries`), because each Boxstarter reboot uses one
retry and the upstream limit of 5 fails long installs. The fix is proposed
upstream in
[badsectorlabs/ludus_flarevm#2](https://github.com/badsectorlabs/ludus_flarevm/pull/2).

Add the role as the Ludus user that builds the template, or the build fails.
The directory name sets the installed role name:

```sh
git clone https://github.com/dotknewt/ludus_flarevm dotknewt.ludus_flarevm
ludus ansible role add -d ./dotknewt.ludus_flarevm
```

Add `-f` to replace an installed copy.

## Install and build

```sh
ludus source add https://github.com/dotknewt/ludus-templates --templates no-flare-vm-template
ludus templates build -n no-flare-vm-template
```

Watch the build with `ludus templates logs -f` and check the result with
`ludus templates list`.
