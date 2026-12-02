# Rulings

Standing answers for factory runs. They replace the interactive confirmations
`AGENTS.md` asks of an agent working with a developer.

- **May a run create a branch, commit, push and open a draft pull request without
  asking?** Yes. An issue a maintainer opened or promoted, and that intake routed, is
  the authorization. The run uses the branch Archon gave it and asks for neither a
  branch name nor a ticket number. When the issue names an `RFC-<n>` or `ISD-<n>`
  identifier, commit subjects and the pull request title carry it as a prefix.
- **May a run merge, tag or release?** No. Those are a maintainer's actions.
- **May a run edit `CHANGELOG.md` or the `galaxy.yml` version?** No. Both change only
  in a release. An acceptance criterion that asks for a changelog entry is answered in
  the pull request description instead.
- **Commit style?** One line, `type(scope): description`, where the scope is the role
  name or `collection`. Every commit leaves the role and its Molecule scenarios
  runnable.
- **Which Molecule scenarios does a run execute before it pushes?** Those in
  `.archon/engineering.md`, except the ones this repository's part below leaves to CI.
  The pull request description lists every scenario left to CI.
- **May a run add a Molecule scenario?** Yes, when the item needs one. It adds the
  scenario to `.github/molecule-scenarios.yml` in the same pull request, which makes
  it a protected-path change a maintainer approves.
- **May a run change another role to make its own change work?** No. It records the
  overlap as a discovery and stops on it.

<!-- factory:profile:end -->

## This repository

- **Scenarios a run never executes.** None. All four scenarios (`cvmfs`, `eosxd`,
  `grid`, `htcondor_ce`) run on public Rocky Linux images from `quay.io` and install
  from public upstream repositories (CVMFS, EOS, HTCondor, IGTF, UMD, WLCG). They need
  no grid host certificate, VOMS credential, EOS instance (the `eosxd` scenario uses
  the placeholder `eos.domain.com`) or 1Password lookup, only outbound internet access.
- **Changelog.** This repository's changelog is `CHANGELOG.rst`. The ruling on
  `CHANGELOG.md` above applies to it.
- **Adding a scenario.** There is no `.github/molecule-scenarios.yml`. CI finds every
  scenario under `extensions/molecule/` by itself and maps it to the role of the same
  name. A run adds a scenario only for a role that has none (today `vobox`), as
  `extensions/molecule/<role>/` with the role's exact name, reusing the shared
  `config.yml`, `inventory/` and `default/`. A change to those shared files is a
  protected-path change a maintainer approves.
