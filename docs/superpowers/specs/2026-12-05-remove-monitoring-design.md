# Remove the monitoring stack — design

**Date:** 2026-12-05 · **Decided by:** operator, in session · **Size:** small project, two repos

## Intent

The operator does not want any monitoring of the lab's resources. Everything
behind `monitoring.lab` goes: Prometheus, Grafana, Alertmanager,
blackbox-exporter, cAdvisor and node_exporter, the `monitoring.lab` site, and
every live document that promises them.

## Goals

- The lab portal and the lab certificate name no `monitoring.lab`.
- No config for a monitoring service remains in `simlab-build`.
- The live requirements and plans say monitoring is descoped, with the date,
  and no longer list it as a phase, a success criterion or a mitigation.
- The kit (`sim-lab-basic`), which cuts the bundle and installs on the R770,
  carries no monitoring package and no stale monitoring wording.

## Non-goals

- Rewriting history. `state/inventory/`, `work/plans/archive/`, dated specs
  and plans under `docs/superpowers/`, and past entries in the
  `state/BUILD-STATE.md` log stay as written.
- Changing the superseded pipeline copies in `simlab-build`
  (`scripts/r770-offline-fetch.sh`, `r770-build-bundle.sh`, `r770-bundle.sh`,
  `r770-staging-preflight.sh`) or the tests and `OWNERS.md` rows that keep
  those copies consistent with themselves. They cut no bundle for the R770.
- Renaming the bundle files `docker/monitoring-image-list.txt` and
  `docker/monitoring-images.tar.gz`. The kit already kept those names on
  purpose when it trimmed its images (2026-09-21): its verifier and
  `r770-docs-deploy.sh` depend on them, and they now carry only the
  mkdocs-material image that builds `docs.lab`.
- Replacing monitoring with anything. No substitute alerting is built.

## Accepted risk (anti-goal: hiding it)

Monitoring carried three protections that now have no automatic owner:

1. Capture-drop alerts. Drop accounting remains, by hand, through
   `/capture-check` (ethtool, Arkime stats, Zeek `capture_loss`).
2. Disk 70/80/90 % and storage burn-rate alerts. The `raw/` PCAP free-space
   floor still protects the box; nothing warns before it acts.
3. The disk-latency tripwire for the shared RAID-1 volume (PRD §11 risk 4).

The documents must say these are accepted, not silently drop them.

## What was found

- **simlab-build** still carries the whole stack: `config/monitoring/`,
  `config/nginx/monitoring.lab.conf`, a portal link, a five-name certificate,
  wiki pages that point analysts at Grafana, and Phase 14 "Monitoring/alerting
  + capture validation suite". `scripts/r770-portal.sh` never installed the
  `monitoring.lab` vhost.
- **The kit** already deploys no monitoring: three vhosts
  (`malcolm.lab`, `gns3.lab`, `docs.lab`), a three-name certificate, and its
  portal step removes a leftover `monitoring.lab.conf`. What remains is one
  apt package in the bundle list (`prometheus-node-exporter`, never installed
  by the kit), a stale comment, and test leftovers.

## Approaches

1. **Remove from live files, record the decision, keep history** — chosen.
   Honest record of what was built and rehearsed; the gate stays green.
2. **Remove every mention everywhere, including evidence and the superseded
   fetch script.** Rejected: it falsifies rehearsal evidence and rewrites a
   script the operator has retired, for no effect on the R770.
3. **Disable but keep the config "in case".** Rejected: the operator asked
   for elimination, and dormant config is how it comes back.

## Design

### simlab-build

- Delete `config/monitoring/` and `config/nginx/monitoring.lab.conf`.
- `config/portal/index.html`: drop the monitoring link, the hosts-line name
  and the Grafana/Prometheus password hints.
- `scripts/r770-lab-ca.sh`: default names become
  `portal.lab malcolm.lab docs.lab gns3.lab` (four). `tests/lab-ca.bats`,
  `README.md` and `tests/README.md` follow ("four-name").
- `config/nginx/snippets/lab-auth.conf`: comment no longer names Prometheus,
  Alertmanager or Grafana.
- Analyst wiki (`access.md`, `index.md`, `malcolm.md`, `gns3.md`): no Grafana;
  drop checks point at Arkime stats and Zeek `capture_loss`.
- `PRD.md`: new §6 entry "Monitoring descoped (2026-12-05)" with the accepted
  risks; §2, §3, §7, §9, §10, §11, §12 stop promising monitoring.
- `docs/plans/r770-dependency-manifest.md` §0: the decision; §1 and §3 mark
  the monitoring items descoped.
- `docs/plans/r770-network-lab-buildout.md`, `r770-install-runbook.md`,
  `r770-staging-runbook.md`, `r770-offline-supply.md`: monitoring removed or
  marked descoped where they describe the target; pipeline descriptions of
  the superseded fetch script are left.
- `state/BUILD-STATE.md`: Phase 14 becomes "Capture validation suite";
  a dated log entry records this change.
- `CLAUDE.md` decisions of record: monitoring descoped; the grafana pin
  exception is noted as moot. `.claude/commands/validate.md` loses the
  `monitoring` area; `.claude/commands/bundle.md` and
  `.claude/agents/bundle-builder.md` lose the Grafana hold.
- `docs/CODEMAPS/`: config, architecture maps updated.

### sim-lab-basic (the kit)

- `staging/r770-offline-fetch.sh`: remove `prometheus-node-exporter` from the
  apt list.
- `config/nginx/snippets/lab-auth.conf`: comment fixed.
- `tests/no-credentials.bats`, `tests/no-internet.bats`,
  `tests/portal-deploy.bats`: monitoring leftovers removed where the test
  still means the same thing without them.
- Nothing else: file names stay, history stays.

## Verification

`./tests/run.sh` green in both repos (in this cloud container:
`env PATH=/usr/sbin:/usr/bin:/sbin:/bin tini -s -- ./tests/run.sh`), and a
grep of live files for the monitoring names returns only the retained items
listed under Non-goals.

## Left to the builder

Exact wording of each document edit; whether a wiki section is deleted or
rewritten; which kit test leftovers can go without weakening the test.
