<!-- Generated: 2026-09-26 | Files scanned: 92 | Token estimate: ~650 -->
# Architecture — R770 Sim Lab Build

Two machines, two roles. Nothing crosses between them except the bundle on ext4 media.

```
internet ──▶ STAGING  (Ubuntu VM + Docker CE, or RHEL 8 + rootful podman)
              scripts/r770-staging-preflight.sh   may THIS host build a bundle?
              scripts/r770-offline-fetch.sh       11 stages (+ 0 preflight) → bundle-YYYYMMDD/, site/ included
              scripts/r770-bundle.sh              MANIFEST.sha256 write + verify
              scripts/r770-build-bundle.sh        one command wrapping the three above
                      │  transfer media (ext4), verifier travels inside the bundle
                      ▼
             R770     (Ubuntu 24.04, no internet, reached over ssh)
              scripts/r770-precheck.sh            Phase 1 discovery, read-only
              <bundle>/r770-bundle.sh verify --strict   gate before anything installs
              scripts/r770-phase3-run.sh          Phase 3 storage, via r770-storage-apply.sh
              the rest from <bundle>/site/scripts/:
              r770-malcolm-deploy.sh              load, install, configure, auth, bind-loopback, start, health, verify
              r770-lab-ca.sh                      internal CA + the one .lab certificate
              r770-portal.sh                      nginx portal: portal/malcolm/docs.lab behind one login
              r770-ufw.sh                         GATED firewall: 22 + 443 on the mgmt interface only
              docs/plans/r770-install-runbook.md  Phases 2–16, operator-driven
```

Rehearsal loop (staging VM only): `r770-airgap-sim.sh block` → deploy from the bundle → `unblock`.
Egress is dropped in both OUTPUT and DOCKER-USER so containers are cut off too.

## Sources of truth
- `PRD.md` requirements, problem/hypothesis form since 2026-09-14 (§1–§3, §5); §6–§12 are cited by number from `CLAUDE.md` and `OWNERS.md` and guarded by `tests/references.bats`
- `docs/plans/r770-network-lab-buildout.md` design · `docs/superpowers/specs/` durable designs, including the **proposed, not yet approved** account-provisioning spec (2026-09-14) that would land in Phases 4, 8, 10, 13, 14
- `OWNERS.md` one owner per fact; version pins live only in `scripts/r770-offline-fetch.sh`
- `state/BUILD-STATE.md` phase status · `state/inventory/` evidence (append-only)
- `work/plans/` one-shot plans: `active/` in flight, `archive/` executed (frozen)

## Phase chain (state/BUILD-STATE.md)
1 discover → 2 firmware/RAID → 3 storage → 4 base OS → 5 mgmt network → 6 docker →
7 kvm/bridges → 8 gns3 → 9 capture ports → 10 malcolm → 11 mirror feed →
12 wan impairment → 13 portal/tls/docs → 14 capture validation → 15 backup → 16 validation

## Guardrails
- `CLAUDE.md` rules 1–8; `.claude/settings.json` denies disk-destroying tools outright
- `./tests/run.sh` is the one gate; CI runs it on every push to main and every PR
- `.claude/hooks/session-start.sh` installs shellcheck in remote sessions only
- Agents (`.claude/agents/`): safety-reviewer before anything destructive, bundle-builder,
  discovery-analyst, validation-runner, capture-engineer

See also: scripts.md · config.md · tests.md · dependencies.md
