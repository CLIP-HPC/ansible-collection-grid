# grid [![Build Status](https://travis-ci.org/hephyvienna/ansible-role-grid.svg?branch=master)](https://travis-ci.org/hephyvienna/ansible-role-grid) [![Ansible Role](https://img.shields.io/ansible/role/40989.svg)](https://galaxy.ansible.com/hephyvienna/grid)

Ansible role for installation of grid repositories, certificates and voms definitions for WLCG/LCG site.

Inspired by the [Ansible Role UMD](https://github.com/EGI-Foundation/ansible-role-umd) by EGI-Foundation.

## Requirements

-   EL9
-   EPEL

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

    grid_install_wlcg_repo: true

Install the [WLCG repository](http://linuxsoft.cern.ch/wlcg/) release package and GPG key.
Set to `false` when the repository is provided elsewhere (e.g. Satellite); the `wlcg-repo`
package is then removed (the GPG key is left in place).

    grid_wlcg_repo_includepkgs: []

Packages dnf may take from the WLCG repository, written as `includepkgs` into the `[wlcg]`
section of `/etc/yum.repos.d/wlcg-el<N>.repo` (globs allowed). Empty (the default) leaves the
repository unrestricted and removes an `includepkgs` line set before. The repository has
`priority=1`, so dnf ignores packages of the same name in other repositories, even newer ones:
on an XRootD server the WLCG `xrootd` packages hide a newer XRootD from EPEL. Limit it to the
packages you need from it, e.g. on a storage element that only needs the VOMS files:

    grid_wlcg_repo_includepkgs:
      - wlcg-repo
      - wlcg-iam-lsc-*
      - wlcg-iam-vomses-*
      - wlcg-lsc-*
      - wlcg-vomses-*
      - desy-voms-all

With `grid_node_type` set, also include the `ui` or `wn` meta package, `HEP_OSlibs` and the
packages they pull in from the WLCG repository.

    grid_install_umd_repo: true

Install the [UMD 5 repository](https://repository.egi.eu/sw/production/umd/) release package and GPG keys.
Set to `false` when the repository is provided elsewhere (e.g. Satellite); the `umd-release`
package is then removed (the GPG keys are left in place).

    grid_enable_certificates: true | false | 'cvmfs'

Enable grid certificates. 'cvmfs' implies the usage of certificates
from the CVMFS repositoru grid.cern.ch

    grid_igtf_packages:
      - ca-policy-egi-core
      - ca-policy-lcg

IGTF CA policy RPMs to install from the `EGI-trustanchors` repository. They pull in the
`ca_*` packages of the CAs. (Older versions of this README named it `grid_ca_polices_pkgs`,
which the role never read.)

    grid_igtf_package_state: latest

State of `grid_igtf_packages`. With `latest`, every run of the role upgrades them to the newest
IGTF release, which also installs new `ca_*` packages and upgrades the existing ones, so nodes
can validate servers whose certificates come from newly added CAs. Set to `present` to keep the
installed release. When the CA packages change, the role runs `fetch-crl` once (if
`grid_enable_fetch_crl` is true), so new CAs get their CRLs before the next `fetch-crl.timer`
run. A failed `fetch-crl` run doesn't fail the play; its exit code and errors are printed.

    grid_igtf_auto_update: false

Also upgrade the CA packages between Ansible runs: installs `dnf-automatic`, writes
`/etc/dnf/automatic.conf` and enables `dnf-automatic.timer`. The configuration applies
updates with up to an hour of random delay, and its `[base]` section sets
`includepkgs` to `grid_igtf_packages` and `ca_*`, so `dnf-automatic` upgrades only the CA
packages; `dnf` and `dnf.conf` are not affected. The role then owns `/etc/dnf/automatic.conf`,
so leave it `false` on hosts that use `dnf-automatic` for other packages. Setting it back to
`false` doesn't remove `dnf-automatic` or stop its timer. Updates made by `dnf-automatic` don't
run `fetch-crl`; new CAs get their CRLs at the next `fetch-crl.timer` run (every 6 hours).

    grid_fetch_crl_options: {}

Options for fetch-crl, passed as a dictionary and written as `key = value` lines to
`/etc/fetch-crl.d/10-site.conf`. Possible keys include:
-   agingtolerance: 24
-   nosymlinks: true
-   nowarnings: true
-   noerrors: false
-   http_proxy: <undef>
-   httptimeout: 30
-   parallelism: 4
-   logmode: syslog

Details for the parameters see [Nikhef Wiki](https://wiki.nikhef.nl/grid/FetchCRL3). Example:

    grid_fetch_crl_options:
      http_proxy: http://proxy.example.org:3128
      parallelism: 4

    grid_vos: []

A list of Virtual Organisations (VOs) to be configured. The detail of the configuration is
taken from the [EGI Operation Portal](https://operations-portal.egi.eu/)

    grid_use_cvmfs_for_voms_certs: false

Use the VOMS configuration from the CVMFS repository grid.cern.ch instead of installing
the `wlcg-iam-vomses-*` and `wlcg-iam-lsc-*` RPMs. Sets `X509_VOMSES` and `X509_VOMS_DIR`
in `/etc/profile.d/voms.sh` and links `/etc/vomses` to the CVMFS copy, because
`voms-clients-java` ignores `X509_VOMSES`. Requires grid.cern.ch to be mounted.

    grid_host_certificate: {}

Install host certificate. The certificates is provided as hash
-   cert: path to host certificate
-   key: path to private host key. It should be secured with ansible-vault


## Task Entry Points

`main.yml` runs `install.yml` and then `configure.yml`. To install packages in an image
build and configure at first boot, run them separately with `tasks_from`:

-   `install.yml`: IGTF repository and CA packages, `dnf-automatic` (`grid_igtf_auto_update`),
    WLCG/UMD repositories, VOMS packages (`grid_vos`), `fetch-crl` and the `wn`/`ui` metapackage
    with HEP_OSlibs (`grid_node_type`). Starts no services; when the CA packages change, it runs
    `fetch-crl` once at the end of the play.
-   `configure.yml`: fetch-crl configuration and timer, `dnf-automatic` configuration and timer
    (`grid_igtf_auto_update`), VOMS profile and `/etc/vomses` link
    (`grid_use_cvmfs_for_voms_certs`), host certificate.

Pass the same `grid_enable_fetch_crl`, `grid_igtf_packages`, `grid_igtf_auto_update`,
`grid_use_cvmfs_for_voms_certs`, `grid_vos`, `grid_node_type` and repository variables to both.

    - name: Install grid packages
      ansible.builtin.include_role:
        name: clip.grid.grid
        tasks_from: install.yml

## Example Playbook

Configuration for a server without CVMFS

    - hosts: servers
      roles:
        - name: grid
          vars:
            grid_vos:
              - cms
              - alice
              - belle
            grid_host_certificate:
              cert: server.crt
              key: server.key

Configuration for a worker node with CVMFS

    - hosts: workers
      roles:
        - name: grid
          vars:
            grid_vos:
              - cms
              - alice
              - belle
            grid_enable_certificates: cvmfs
        - role: cvmfs
        - role: grid_worker
          vars:
            grid_worker_role: wn

## License

MIT

## Author Information

Written by [Dietrich Liko](http://hephy.at/dliko) in May 2019

[Institute for High Energy Physics](http://www.hephy.at) of the
[Austrian Academy of Sciences](http://www.oeaw.ac.at)
