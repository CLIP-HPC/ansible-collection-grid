# Archon factory

This directory configures [Archon](https://archon.diy)'s bundled SDLC queues for this
repository. With the shared gates of the `vbc-factory` pack in
[`vbc-it/archon-factory`](https://github.com/vbc-it/archon-factory) they take an issue
a maintainer opens to a reviewed pull request:

1. `archon-intake` triages the issue and labels it with its route (`archon-ready`,
   `archon-plan`, `archon-investigate`, `archon-needs-contract`, `archon-blocked`).
2. `archon-build-queue` implements it in a worktree, runs the local checks in
   [`engineering.md`](engineering.md), opens a draft pull request and reviews it.
3. `vbc-factory-ready-gate` keeps the pull request in draft until the `ci / check`
   job is green at its head, and marks it ready only then.
4. `vbc-factory-review-gate` hands the pull request to the merge queue only once
   GitHub reports its required reviews as given (`reviewDecision` is `APPROVED`). Until
   then the merge queue does not see it, so nobody is asked to merge a pull request
   that still waits for its approval.
5. `archon-merge-queue` reads CI. Red that the change caused goes back to the build
   queue. It merges nothing on its own: `merge_lane` is `manual`, so it asks a
   maintainer, and `main` needs one approving review.

An issue from anyone not in `sdlc/policy/maintainers.json` gets
`archon-needs-maintainer` and starts nothing until a maintainer adds `archon-triage`.

The files here follow the `ansible-collection` profile of `vbc-it/archon-factory`. In
each Markdown file, the part above `<!-- factory:profile:end -->` is the profile's and
changes there; only the part below it belongs to this repository.

## Files

| Path | Purpose |
|---|---|
| `packs/sdlc.yaml` | Settings of the bundled pack: CI source, lanes, protected paths. |
| `sdlc/policy/maintainers.json` | Whose issues are triaged and whose reviews count. Keep it equal to `CODEOWNERS`. |
| `sdlc/policy/*.md` | This repository's additions to the pack's triage, rulings, review and merge policy. |
| `engineering.md` | The checks a run makes before its work is pushed. |

The gates are not copied here. Runs and bindings read them from a checkout of
`vbc-it/archon-factory` on the factory host, `~/projects/archon-factory` below.

Archon reads the settings and policy files from `origin/main`. A change to them takes
effect once it is merged.

## Host setup

The queues run on one host that has Archon, Podman, `uv`, `pre-commit`, a checkout of
`vbc-it/archon-factory` and outbound internet access: the Molecule scenarios pull Rocky
Linux images from `quay.io` and install from the public CVMFS, EOS, HTCondor, IGTF, UMD
and WLCG repositories. They need no registry login, grid certificate or other
credential. Nothing starts until its trigger bindings are registered there. From a
checkout that tracks `main`:

```bash
archon validate workflows
git -C ~/projects/archon-factory pull --ff-only
archon trigger whoami
archon pack bindings sdlc \
  --repo github.com/CLIP-HPC/ansible-collection-grid \
  --host "$(hostname -s)" --run-as <id from whoami> \
  --cwd "$PWD" --out ~/.archon/bindings/ansible-collection-grid \
  --only intake,intake-issues,intake-labels,build-queue,build-after-intake,build-after-answer,build-pick,build-pick-after-build,merge-queue,merge-after-build,merge-after-checks,merge-after-answer,merge-pick,build-after-merge-return,discoveries
```

Every gate binding below launches its workflow with `~/projects/archon-factory` as the
workflow source, as `--workflow-source` does for a run by hand, and with this
repository's checkout as its working directory.

The ready gate needs two more bindings, written by hand next to the generated ones: a
run-ended binding that starts `vbc-factory-ready-gate` when `archon-build-queue` ends
`ready`, and a `check.changed` wake binding for its `checks` wait. Both set the input
`required_checks` to `ci / check`, the job of the reusable `ansible-collection.yml`
workflow that reports on every pull request and fails when any other job does.

The review gate sits between the build and the merge queue, so two generated bindings
change and one is added:

- `merge-after-build-ready`: launch `vbc-factory-review-gate` instead of
  `archon-merge-queue`, map `number` from the build run as the ready gate's binding
  does, and set the launch input `merge_queue_binding` to the absolute path of the
  `merge-queue` binding file.
- A new fire-only binding, for example `vbc-factory-…-review-gate.json`, with the same
  shape as the `merge-queue` binding: it launches `vbc-factory-review-gate` with the
  inputs `repo_host`, `repo_path` and `merge_queue_binding` (the `merge-queue` binding
  file).
- `merge-pick`: set its `merge_queue_binding` input to that review-gate binding file.
  Every 30 minutes the backstop then starts the review gate, not the merge queue, for
  each item the merge stage has. That is how an approval given later reaches the merge
  queue.

`require_review` stays at its default `true`: `main` requires a review, so an empty
review decision does not occur, and if the rule were removed the gate would still wait
for an approval.

Give the review-gate bindings their own resource, such as
`vbc-factory:github.com/CLIP-HPC/ansible-collection-grid:review-gate`, so a gate pass
never waits behind the merge run it starts. The `merge-after-checks` and
`merge-after-answer` bindings stay as generated: they only start merge runs on items
the gate already handed over. The pack's guide at
<https://archon.diy/guides/sdlc-operations/> explains how to register bindings and how
many runs to allow at once.

Allow one build run at a time for this repository. Every Molecule scenario starts
privileged systemd containers with the fixed names `container_rockylinux9` and
`container_rockylinux10`, so two builds on one host would destroy each other's
containers.

Molecule runs here with Podman through the `containers.podman` collection; Docker and
`DOCKER_HOST` play no part. On a Mac, the Podman machine must be running and able to
run privileged `linux/amd64` containers, which it does under emulation on Apple
silicon.

The wake watcher and timer jobs record the Archon binary's versioned path. After an
Archon upgrade, install them again:

```bash
ARCHON_WEBHOOK_SOURCES=$HOME/.archon/sources.json archon workflow wake schedule install
archon trigger schedule install --config <each timer binding file>
```

## Operating it

```bash
archon workflow attention          # what waits for a person
archon state get work/<issue>      # where an issue stands
archon workflow run vbc-factory-ready-gate --workflow-source ~/projects/archon-factory \
  --input number=<issue> --input required_checks="ci / check" --item issue-<issue>
archon workflow run vbc-factory-review-gate --workflow-source ~/projects/archon-factory \
  --input number=<issue> --input merge_queue_binding=<merge-queue binding file> \
  --item issue-<issue>
```

To stop work on an issue, cancel its run with
`archon workflow cancel --item issue-<issue>`, or answer its question with `park`.
