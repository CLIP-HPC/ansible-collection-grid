# Review lens conduct

Additions to the SDLC pack's default review-lens conduct.

- **Scratch installs.** `uv sync --locked`, then `source .venv/bin/activate`. Molecule
  needs Docker and a unique `INSTANCE_ID` per run.
- **The bar.** A change that breaks a rule in `AGENTS.md` is a blocking finding. So is
  any of these:
  - no passing Molecule run recorded in `implementation.md` for a changed role at the
    pull request's head, unless the record says why the scenario cannot run on this
    host under `.archon/engineering.md` rule 6 or is left to CI under `rulings.md`. A
    failed daemon or a timed-out scenario does not count as cannot run;
  - a password or token in a command line, a log line or a diff, or a task that handles
    one without `no_log: true`;
  - a role variable that is defined but unused, missing from `defaults/main.yml`, or
    missing from the role's `README.md`;
  - new or changed behaviour with no testinfra assertion that fails without it;
  - a module or keyword that needs a newer ansible-core than `meta/runtime.yml` allows;
  - a templated systemd unit started without a `daemon_reload` first, or a task that
    fails in check mode on a host where the install phase has not run;
  - a real hostname, address or account in role defaults.

<!-- factory:profile:end -->

## This repository

- **Scratch installs.** Molecule here needs Podman, not Docker, and `INSTANCE_ID`
  changes nothing: run one scenario at a time, from the repository root, as the
  repository part of `.archon/engineering.md` describes.
- **The bar, read for this collection.** A "testinfra assertion" is an assertion in
  `extensions/molecule/<role>/verify.yml`. Role variables are prefixed with the role
  name (`grid_vos`), not with `role_`. `meta/runtime.yml` allows ansible-core
  `>=2.15.0`.
