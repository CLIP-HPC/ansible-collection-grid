# Engineering conventions for factory runs

`AGENTS.md` is the full policy. This file is the short list a run follows before its
work is pushed. Answers to what a run may do without asking are in
`.archon/sdlc/policy/rulings.md`.

## Checks before a push

1. Prepare the environment once per checkout:

   ```bash
   uv sync --locked
   source .venv/bin/activate
   export ANSIBLE_HOME="$PWD/.ansible" ANSIBLE_LOCAL_TEMP="$PWD/.ansible/tmp"
   ```

   Molecule's docker driver talks to the daemon `DOCKER_HOST` names, or
   `/var/run/docker.sock` without it. It ignores `docker context`. Check that daemon
   before the first scenario:

   ```bash
   echo "DOCKER_HOST=${DOCKER_HOST:-unset}"
   docker info --format '{{.ServerVersion}} {{.Architecture}}'
   ```

   The factory host sets `DOCKER_HOST` for runs. Do not change it in a run.

2. Run `pre-commit run --all-files`. Every hook must pass; commit what a hook fixed.
3. For each role with a changed file under `roles/<role>/`, run every scenario that
   `.github/molecule-scenarios.yml` lists for the role, except the ones `rulings.md`
   leaves to CI:

   ```bash
   cd roles/<role>
   INSTANCE_ID="$(openssl rand -hex 4)" timeout 3600 molecule test -s <scenario> \
     2>&1 | tee "$ARTIFACTS_DIR/molecule_<role>_<scenario>.log"
   ```

   Run the scenarios one after another in the foreground. A role that is not listed in
   that file runs all of its scenarios. On an arm64 host the amd64 test images run under
   emulation, so a scenario can take several times as long as in CI. That is expected,
   not a hang.
4. A scenario passes only when its log shows no `fatal:` line, no testinfra `FAILED` or
   `ERROR`, and `changed=0` in the idempotence step.
5. A broken host is not a scenario result. When `docker info` fails, the daemon reports
   an error, or `timeout` ends a scenario, do not push and do not leave the scenario to
   CI. Stop the round and report the command, the error and the log, so a maintainer
   can repair the host.
6. An `exec format error` means the daemon cannot run the image's platform. Check
   `DOCKER_HOST` first: it usually points at the wrong daemon. Only when the daemon
   `DOCKER_HOST` names cannot run the image either, record the exact error and leave
   the scenario to CI.

## What the run records

`implementation.md` gets a section "Local checks" with, for each scenario: the command,
the commit it ran at, and passed, failed, left to CI (with the rule), or not runnable on
this host (with the error). The pull request description repeats it as a checklist.

## Conventions reviewers check first

- Variables are named `role_<rolename>_...` and every one is in `defaults/main.yml`.
- Modules are called by their fully qualified name.
- A change to one role touches no other role.
- A new behaviour comes with a testinfra assertion and a README entry.

<!-- factory:profile:end -->

## This repository

The profile above assumes Molecule scenarios under `roles/<role>/molecule/`, run with
the docker driver and listed in `.github/molecule-scenarios.yml`. This collection keeps
its scenarios in one place and runs them with Podman, so these points replace the
matching rules above.

- **Podman, not Docker (rules 1, 5 and 6).** The shared create and destroy steps in
  `extensions/molecule/default/` start the containers with `containers.podman`, and
  Ansible connects to them through `containers.podman.podman`. `DOCKER_HOST` and
  `docker info` play no part. Check the Podman engine before the first scenario
  instead:

  ```bash
  echo "CONTAINER_HOST=${CONTAINER_HOST:-unset}"
  podman info --format '{{.Version.Version}} {{.Host.Arch}}'
  podman ps -a --filter name=container_ --format '{{.Names}}'
  ```

  The last command must print nothing. The factory host sets up Podman (on macOS, the
  Podman machine) for runs; do not change it in a run. Rules 5 and 6 apply with
  `podman info` in place of `docker info` and the Podman connection in place of
  `DOCKER_HOST`. The containers are `linux/amd64`
  (`extensions/molecule/inventory/group_vars/containers.yml`), so on an arm64 host they
  run under emulation.
- **Which scenarios (rule 3).** Each role has one scenario, named after the role, in
  `extensions/molecule/<role>/`: `cvmfs`, `eosxd`, `grid` and `htcondor_ce`. `vobox`
  has none; a change to it runs no scenario, and the record says so. There is no
  `.github/molecule-scenarios.yml`. Run from the repository root, not from
  `roles/<role>`, as CI does:

  ```bash
  molecule dependency -s <role>
  timeout 3600 molecule test -s <role> \
    2>&1 | tee "$ARTIFACTS_DIR/molecule_<role>.log"
  ```

  `molecule dependency` comes first: with `shared_state` the shared create step runs
  before the scenario's own dependency step, and it needs `containers.podman` from
  `tests/requirements.yml`. Besides the scenarios of roles with a changed file under
  `roles/<role>/` or `extensions/molecule/<role>/`:
  - a change to `roles/grid/` also runs `htcondor_ce`, whose prepare step applies the
    `grid` role;
  - a change to a shared file, that is `extensions/molecule/` outside a role's
    directory, `tests/requirements.yml`, `pyproject.toml` or `uv.lock`, runs every
    scenario, as CI does.
- **One scenario at a time on a host.** The container names come from the shared
  inventory (`container_rockylinux9`, `container_rockylinux10`) and do not use
  `INSTANCE_ID`. Two scenarios on one host, from this run or another, would share and
  destroy each other's containers. A container left over from an earlier run is a
  broken host under rule 5.
- **Passing (rule 4).** The scenarios verify with Ansible assertions in
  `extensions/molecule/<role>/verify.yml`, not with testinfra. A scenario passes when
  its log shows no `fatal:` line, `failed=0` in every play recap, and `changed=0` in
  the idempotence step.
- **Conventions.** Role variables are prefixed with the role name, not with `role_`:
  `grid_vos`, `cvmfs_repositories`. A new behaviour comes with an assertion in the
  role's `verify.yml` (the `eosxd` scenario has none yet; the change adds it) and a
  README entry.
