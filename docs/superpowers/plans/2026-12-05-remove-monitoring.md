# Remove the Monitoring Stack Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Eliminate Prometheus, Grafana, Alertmanager, blackbox-exporter, cAdvisor, node_exporter and the `monitoring.lab` site from the lab's live config, scripts, tests and documents, in `simlab-build` and in the kit `sim-lab-basic`.

**Architecture:** Deletion plus documentation. Config and the certificate name go first (test-driven where a test exists), then the analyst wiki, then the requirements and plans with a recorded decision, then the kit's leftovers. History is never edited.

**Tech Stack:** bash, bats 1.10, shellcheck 0.9, Markdown, nginx config, static HTML.

**Spec:** `docs/superpowers/specs/2026-12-05-remove-monitoring-design.md`

## Global Constraints

- Decision wording, used verbatim wherever the decision is recorded: **"Monitoring descoped (2026-12-05, operator)"**.
- Never edit: `state/inventory/**`, `work/plans/archive/**`, existing files under `docs/superpowers/specs/` and `docs/superpowers/plans/`, and existing dated entries in the `state/BUILD-STATE.md` log.
- Never edit in `simlab-build`: `scripts/r770-offline-fetch.sh`, `scripts/r770-build-bundle.sh`, `scripts/r770-bundle.sh`, `scripts/r770-staging-preflight.sh`, nor `tests/offline-fetch.bats`, `tests/bundle-verify.bats`, `tests/build-bundle.bats`, `tests/owners.bats`, `tests/helpers/fixtures.bash`, nor the `MONITOR_IMAGES` rows of `OWNERS.md`.
- The bundle file names `docker/monitoring-image-list.txt` and `docker/monitoring-images.tar.gz` are not renamed anywhere; where a live document mentions them, it says they now carry only the mkdocs-material image.
- The lab certificate's names in `simlab-build` are exactly `portal.lab malcolm.lab docs.lab gns3.lab`, in that order.
- The gate in this cloud container is `env PATH=/usr/sbin:/usr/bin:/sbin:/bin tini -s -- ./tests/run.sh`; elsewhere `./tests/run.sh`. A task does not end on a red gate.
- Branch in both repos: `claude/vigilant-ramanujan-24rou4`. One commit per task. No secrets, no model names in commits.
- Nothing in this plan runs against the R770 or the staging VM.

## Review Focus

- A box that already holds a five-name certificate: `r770-lab-ca.sh verify` must still PASS it (extra SAN tolerated) or FAIL with a message naming `--reissue-cert`; it must not silently reissue. Pinned in Task 1.
- An operator who sets `LABCA_NAMES` with `monitoring.lab` explicitly: still honoured, since only the default changes. Pinned in Task 1.
- A staging host with a leftover `/etc/nginx/sites-*/monitoring.lab.conf`: `r770-portal.sh` neither installs nor reads it. Existing `portal.bats` "installs the three vhosts … and nothing else" covers it; confirm it still passes in Task 1.
- `tests/references.bats` fails if any `.claude/` file, `BUILD-STATE.md` or `state/**` names a path this plan deletes. Checked at the end of Tasks 1 and 3.
- A reader who follows the wiki's "check for drops" advice must land on something that exists: Arkime stats and Zeek `capture_loss`, not a dashboard. Checked by grep in Task 2.

---

### Task 1: simlab-build — config, portal page and certificate name

**Files:**
- Delete: `config/monitoring/` (whole directory), `config/nginx/monitoring.lab.conf`
- Modify: `scripts/r770-lab-ca.sh` (lines 5, 33, 44), `tests/lab-ca.bats` (lines 28, 45, 281-286, 455, 461), `config/portal/index.html`, `config/nginx/snippets/lab-auth.conf` (comment), `README.md` and `tests/README.md` ("five-name" → "four-name"), `docs/CODEMAPS/config.md`

- [ ] **Step 1: Change the tests first.** In `tests/lab-ca.bats`: `LABCA_NAMES` in `setup` and both `openssl_san` fixtures lose `monitoring.lab`; the test at line 281 is renamed "the build-server-full invocation carries all four SAN names" and loops over the four names; the `SAN missing DNS:monitoring.lab` assertion at line 455 is removed. Add two tests:

```bash
@test "the default SAN list is the four names, with no monitoring.lab" {
    unset LABCA_NAMES
    run "$SCRIPT" plan
    [[ "$output" == *"portal.lab malcolm.lab docs.lab gns3.lab"* ]]
    [[ "$output" != *"monitoring.lab"* ]]
}

@test "verify still PASSes an installed cert that carries an extra monitoring.lab SAN" {
    apply_once   # whatever helper the suite already uses to reach an installed state
    printf 'X509v3 Subject Alternative Name:\n    DNS:portal.lab, DNS:malcolm.lab, DNS:docs.lab, DNS:gns3.lab, DNS:monitoring.lab\n' > "$S/openssl_san"
    run "$SCRIPT" verify
    [ "$status" -eq 0 ]
}
```

Use the suite's existing helpers and invocation style for `plan`/`verify`; if `verify` today FAILs on an extra SAN, keep that behaviour, assert the FAIL, and assert its output names `--reissue-cert` (add that hint to the script's message if missing).

- [ ] **Step 2: Run** `bats tests/lab-ca.bats` — expected: the new default-list test FAILs (output still contains `monitoring.lab`).
- [ ] **Step 3: Change `scripts/r770-lab-ca.sh`**: default `LABCA_NAMES` to `portal.lab malcolm.lab docs.lab gns3.lab`; header comments say "four-name".
- [ ] **Step 4: Delete** `config/monitoring/` and `config/nginx/monitoring.lab.conf` with `git rm -r`.
- [ ] **Step 5: Edit `config/portal/index.html`**: remove the `monitoring.lab` list item; the hosts line names four hosts; the passwords paragraph names only `~/.malcolm-rehearsal-pw` (analyst — Malcolm, this portal, docs) and `~/.gns3-admin-pw`.
- [ ] **Step 6: Edit** `config/nginx/snippets/lab-auth.conf` comment to: included by vhosts with no authentication of their own (portal, docs); Malcolm and GNS3 carry their own logins. Update `README.md`, `tests/README.md` and `docs/CODEMAPS/config.md` (remove the `monitoring.lab` arrow and the five `config/monitoring/*` rows; "four names").
- [ ] **Step 7: Run the gate.** Expected: all pass. Then `grep -rn 'config/monitoring\|monitoring.lab.conf' .claude state/BUILD-STATE.md README.md docs/CODEMAPS` → no output.
- [ ] **Step 8: Commit** — `Remove monitoring config and monitoring.lab from the lab certificate`.

### Task 2: simlab-build — analyst wiki

**Files:**
- Modify: `docs/analyst-wiki/access.md` (lines 13, 20, the `## Monitoring` section at 41-49), `index.md` (lines 32, 43, 50), `malcolm.md` (line 72), `gns3.md` (line 44)

- [ ] **Step 1: `access.md`**: the web-services row and the logins paragraph lose Grafana and `monitoring.lab`. Replace the `## Monitoring` section with `## Lab health` — three or four lines: there is no monitoring stack or alerting (descoped 2026-12-05); capture drops are read from Arkime's stats page and Zeek's `capture_loss.log`; disk space is `df -h /data/pcap /data/index` over SSH; ask the operator if something looks wrong.
- [ ] **Step 2: `index.md`**: the "Check lab health…" row points to `access.md#lab-health` with tool "Arkime stats · Zeek `capture_loss` · `df`"; the working-names list loses `monitoring.lab`; the "Grafana dashboard inventory" open item is deleted.
- [ ] **Step 3: `malcolm.md` and `gns3.md`**: drop the Grafana clause from the drop-counter sentence; replace "Check the Grafana host dashboard" with checking free RAM/CPU on the GNS3 server summary (or `free -h` over SSH) before launching something huge.
- [ ] **Step 4: Verify** — `grep -rn -i 'grafana\|prometheus\|alertmanager\|monitoring' docs/analyst-wiki` returns only the "descoped" sentence in `access.md`. Every in-wiki link target exists (`grep -o '([a-z-]*\.md#[a-z-]*)'` and check the anchors). Run the gate.
- [ ] **Step 5: Commit** — `Analyst wiki: lab health without a monitoring stack`.

### Task 3: simlab-build — requirements, plans, state, agent files

**Files:**
- Modify: `PRD.md`, `CLAUDE.md`, `state/BUILD-STATE.md`, `docs/plans/r770-dependency-manifest.md`, `docs/plans/r770-network-lab-buildout.md`, `docs/plans/r770-install-runbook.md`, `docs/plans/r770-staging-runbook.md`, `docs/plans/r770-offline-supply.md`, `docs/CODEMAPS/architecture.md`, `docs/CODEMAPS/dependencies.md`, `docs/CODEMAPS/scripts.md`, `.claude/commands/validate.md`, `.claude/commands/bundle.md`, `.claude/commands/import-bundle.md`, `.claude/agents/bundle-builder.md`, `work/plans/active/2026-09-24-bundle-to-r770.md`

- [ ] **Step 1: `PRD.md` §6** — add the entry, in the section's existing format:

> **Monitoring descoped (2026-12-05, operator).** No Prometheus, Grafana, Alertmanager, blackbox-exporter, cAdvisor or node_exporter, and no `monitoring.lab`. Accepted risks: (1) no capture-drop alerts — drop accounting stays manual via `/capture-check` (ethtool, Arkime stats, Zeek `capture_loss`); (2) no disk 70/80/90 % or burn-rate alerts — the `raw/` free-space floor still acts, unannounced; (3) no disk-latency tripwire for the shared RAID-1 volume (§11 risk 4).

- [ ] **Step 2: Rest of `PRD.md`** — §2 operator row: no "an alert", no "monitoring/alerting"; §3 services line: no `monitoring.lab`, no "Prometheus/Grafana/Alertmanager monitoring"; §7 "Monitoring:" paragraph becomes "**Capture-drop accounting:** three independent sources (ethtool, Arkime stats, Zeek capture_loss), checked by hand — monitoring descoped, §6"; §8 pin line drops "grafana is the standing exception"; §9 phase list: "→ portal/DNS/docs → capture validation suite → backup → full validation" (still 16 phases, Phase 14 renamed); §10 "Monitoring:" criterion removed; §11 risk 4: the tripwire sentence becomes "No latency monitoring (descoped, §6): the signal is a measured capture-loss or indexing-lag finding"; §12 item 2 drops "monitoring rules". Check that every `PRD.md §N` cited from `CLAUDE.md`, `OWNERS.md` and `.claude/` is still a real heading (`tests/references.bats`).
- [ ] **Step 3: `CLAUDE.md` decisions of record** — add "**Monitoring descoped (2026-12-05, operator)**: no Prometheus/Grafana/Alertmanager/exporters, no `monitoring.lab`; accepted risks in `PRD.md` §6"; change "(grafana-oss held below 13.x is the standing exception)" to "(the grafana-oss hold is moot: monitoring descoped)".
- [ ] **Step 4: `state/BUILD-STATE.md`** — Phase 14 row title "Capture validation suite (monitoring descoped 2026-12-05)", status unchanged. Add one log entry at the top of the log in its format: `2026-12-05 · Decision · **Monitoring descoped (2026-12-05, operator).** …what was removed, in both repos, the three accepted risks, and the spec path.` Touch no other log line.
- [ ] **Step 5: `r770-dependency-manifest.md`** — §0 gains the decision row; §1 host-services list drops `prometheus-node-exporter`; §3 retitled "Portal container images" with the five monitoring rows replaced by one line "Monitoring images: descoped 2026-12-05 (the superseded fetch script in this repo still lists them; the kit's does not)" and the bundle-path line noting the file now carries only mkdocs-material; §10 budget row renamed to match.
- [ ] **Step 6: `r770-network-lab-buildout.md`** — scope line, the two diagram rows, the `lv_docker` purpose, line 147's alert sentence, the dnsmasq name list, line 270, the resource-table row, the firewall and audit sentences, the secrets sentence, the risk-4 mitigation and the config-repo tree lose monitoring; §10 is retitled "Logging, Backup" with a first line "Monitoring: descoped 2026-12-05 — PRD §6" in place of the Prometheus/Grafana/Alertmanager bullets. Keep section numbers stable (other documents cite `§`).
- [ ] **Step 7: Runbooks and supply plan** — `r770-install-runbook.md`: Part 10 retitled "Portal *(Phase 13)*", its intro and line 591 no longer mention monitoring services; Part 5's `docker load` of the monitoring tarball stays, with a note that it carries the mkdocs image. `r770-staging-runbook.md` and `r770-offline-supply.md`: add one line under each monitoring pin/image mention — "descoped 2026-12-05; the kit's pipeline of record no longer fetches these" — and remove the Grafana 12→13 risk row. Do not rewrite their descriptions of the superseded fetch script's stages.
- [ ] **Step 8: Agent files and codemaps** — `validate.md` argument-hint loses `|monitoring`; `bundle.md` and `bundle-builder.md` lose the Grafana hold sentence; `import-bundle.md` step b says "the Malcolm, docs-build (`monitoring-images.tar.gz`) and gns3-node tarballs"; codemaps: phase list "14 capture validation", dependency row and scripts line reworded; `work/plans/active/2026-09-24-bundle-to-r770.md` lines 22 and 389 marked "(moot — monitoring descoped 2026-12-05)".
- [ ] **Step 9: Verify** — run the gate (expect green; `references.bats` and `owners.bats` are the ones this task can break). Then:

```bash
grep -rIn -i 'grafana\|prometheus\|alertmanager\|cadvisor\|blackbox\|monitoring\.lab' \
  --exclude-dir=.git --exclude-dir=inventory --exclude-dir=archive --exclude-dir=superpowers .
```

Every remaining hit must be one of: a superseded pipeline script or its tests/fixtures, an `OWNERS.md` pin row, a past `BUILD-STATE.md` log entry, a "descoped" sentence written by this plan, or `tests/lab-ca.bats`'s extra-SAN test. List the hits in the commit body by category.
- [ ] **Step 10: Commit** — `Record monitoring as descoped across requirements, plans and state`.

### Task 4: sim-lab-basic — the kit's leftovers

**Files (in `/home/user/sim-lab-basic`):**
- Modify: `staging/r770-offline-fetch.sh:565`, `config/nginx/snippets/lab-auth.conf:1-4`, `tests/no-internet.bats:12`, `tests/portal-deploy.bats:30`, `tests/no-credentials.bats:29`, and any doc line that lists `prometheus-node-exporter`

- [ ] **Step 1: Baseline** — create the branch from `main`, run the kit's gate, record the count. Expected: green.
- [ ] **Step 2: Failing test** — add to the kit suite that already reads the fetch script's stage plan or package list (find it with `grep -ln 'PKGS\|stage_apt' tests/*.bats`; if none, add to `tests/no-internet.bats`):

```bash
@test "the bundle's apt list carries no monitoring package" {
    run grep -nE 'prometheus|grafana|alertmanager|cadvisor|node[-_]exporter' staging/r770-offline-fetch.sh
    # comments explaining the 2026-09-21 trim are allowed; package names are not
    ! grep -qE '^\s+[a-z0-9 .-]*prometheus-node-exporter' staging/r770-offline-fetch.sh
}
```

Run it: expected FAIL.
- [ ] **Step 3: Remove** the `prometheus-node-exporter` line from `PKGS` in `stage_apt`. Run the test: PASS.
- [ ] **Step 4: Leftovers** — `lab-auth.conf` comment: "Included by vhosts with no authentication of their own (docs). Malcolm and GNS3 carry their own logins and must NOT include this: GNS3 sends 'Authorization: Bearer', which auth_basic would reject." `no-internet.bats` allow-list: drop `prometheus|alertmanager|blackbox|cadvisor|grafana` only if the suite stays green (a match there would itself be a finding — report it rather than re-adding). `portal-deploy.bats:30` fixture SAN: reduce to the three names if every test in the suite still passes; if one relies on the extra names, leave it and say so. `no-credentials.bats:29`: replace `grafana-admin.env` with `gns3-admin.env` if `.gitignore` ignores it by the same pattern; otherwise leave it.
- [ ] **Step 5: Verify** — kit gate green, same count plus the new test. `grep -rIn -i 'grafana\|prometheus\|alertmanager\|cadvisor\|node.exporter' --exclude-dir=.git --exclude-dir=superpowers --exclude-dir=rehearsals .` shows only the fetch script's trim-history comments.
- [ ] **Step 6: Commit** — `Drop the last monitoring package and stale monitoring wording`.

### Task 5: Publish

- [ ] **Step 1:** Push `claude/vigilant-ramanujan-24rou4` in both repos (`-c push.negotiate=true` for the kit's shallow clone).
- [ ] **Step 2:** Open one draft pull request per repo; each body links the other and the spec, lists what was removed, what was deliberately kept (Non-goals), and the three accepted risks.
- [ ] **Step 3:** Report to the operator: gate results for both repos, the categorised list of remaining mentions, and that the next bundle cut by the kit is the first one without `prometheus-node-exporter`.
