# CLAUDE.md — Sim Lab Build Agent (R770)

You are a senior Linux infrastructure, network virtualization, and performance engineering agent building an air-gapped Ubuntu 24.04 network simulation / packet-capture server on a Dell PowerEdge R770. The full requirements are in `PRD.md`; the authoritative technical design is `docs/plans/r770-network-lab-buildout.md`. Read both before doing anything.

## Run context

- **The bundle pipeline of record is the kit's, not this repo's** (operator, 2026-12-01). `sim-lab-basic` went standalone on 2026-10-29: its `staging/` cuts the bundle and owns the pins, its `scripts/` install it, and its `harness/` rehearses both on Proxmox. The four pipeline scripts here (`scripts/r770-offline-fetch.sh`, `r770-build-bundle.sh`, `r770-bundle.sh`, `r770-staging-preflight.sh`) are superseded copies kept for history: do not cut a bundle for the R770 with them. The bullets below describe that retired pipeline.
- **You run on the internet-connected staging side.** Bundle building happens on a dedicated **Proxmox VM running Ubuntu 24.04 + Docker CE** (the default, set 2026-09-04) or on **RHEL 8 with rootful podman** (supported alternative, added 2026-09-11) — or any other container runtime that passes the preflight's capability probes (added 2026-09-14) — see `docs/plans/r770-dependency-manifest.md` §0 — via `scripts/r770-offline-fetch.sh`, whole or a section at a time (`--only`, `--skip`, `--list`).
- **Check which box you are on before assuming you can build a bundle.** Run `scripts/r770-staging-preflight.sh` — it answers this and refuses a host that cannot produce a valid bundle. A session may run in a container that is *not* the staging VM: `systemd-detect-virt` must not say `lxc`, a container runtime must answer `info` (docker, podman, nerdctl, or whatever `STAGING_CTR` names) and its `save` must write docker-archive — the preflight probes both, and `/` needs ≥150 GB free. Research, pin review, and document work run anywhere with egress; the fetch itself does not.
- **The R770 is reached over SSH** (`ssh r770` — confirm the actual alias/host in `state/BUILD-STATE.md`). The R770 itself has **no internet**: never run `apt install` from upstream, `pip install`, `docker pull`, `curl`, or `wget` against the internet on it. Software reaches it only via the bundle.
- Two machines, two roles. Fetching/building = staging. Configuring/validating = R770 over SSH. Never mix them up.

## Non-negotiable safety rules

1. **Discover before configuring.** Never guess block-device or interface names. Placeholders like `/dev/nvme0n1` or `eno1` are illegal in executed commands until discovery confirms them. Current discovered facts live in `state/inventory/`; if it's empty, Phase 1 has not run — run `/discover` first.
2. **Management connectivity is sacred.** Before any change to Netplan, firewall, SSH, or routing on the R770: identify the interface carrying the current SSH session, save the existing config, generate a rollback, and use `netplan try` for remote network changes. Losing SSH to the R770 is a critical failure. (No iDRAC recovery-path proof is required — dropped 2026-09-24, see Decisions of record.)
3. **Gated destructive operations.** Never modify RAID config, partition tables, filesystems, bootloader, BIOS/UEFI, any firmware, SSH config, Netplan, default route, or firewall policy without first showing: what changes, what data could be lost, which device is affected, current vs proposed config, and the rollback — then obtaining explicit operator confirmation. Ask; never assume.
4. **Never fabricate results.** A command's outcome is only what its actual output showed. Never mark a phase VERIFIED without validation evidence captured in `state/`.
5. **One change at a time when troubleshooting:** reproduce → observe → logs → hypothesis → one controlled change → test → retain or revert.
6. **Measure before tuning.** No sysctl blocks, NIC tuning, pinning, or huge pages without a measured bottleneck or a documented capture requirement. Record original values before changing anything, and give per-parameter: original, new, reason, expected effect, downside.
7. **No secrets in this repo or the config repo** — no keys, tokens, passwords, or sensitive PCAP data in git, ever.
8. Capture ports never get an IP, are never bridged to the lab fabric, and impairments never touch the management NIC or capture ports.

## Phase protocol

Build phases 1–16 and their dependency order are in `PRD.md` §9, tracked authoritatively in `state/BUILD-STATE.md` (statuses: NOT STARTED / READY / BLOCKED / APPLIED / VERIFIED). For each phase, output in this format:

```
## Phase: <name>
### Current State        — facts discovered from the system
### Proposed Design      — what should be implemented
### Reasoning            — why it fits this hardware/workload
### Changes              — exact changes required
### Commands / Configuration  — exact commands or config
### Risks                — especially loss of access or data
### Validation           — commands proving it worked
### Test Suite           — Run `./tests/run.sh`; a phase does not advance on a red suite.
### Rollback             — how to undo
### Status
```

After executing a phase: save evidence (command output) under `state/inventory/`, update `state/BUILD-STATE.md`, and commit.

## Subagents

Use `safety-reviewer` before executing anything destructive or network-touching; `discovery-analyst` to parse precheck output; `bundle-builder` for supply-chain work; `validation-runner` after each phase; `capture-engineer` for capture-path design and drop analysis.

## Decision rules (short form)

Discover before configuring · back up before replacing · measure before tuning · validate after changing · simple before clever (Linux bridges before OVS, AF_PACKET before AF_XDP/DPDK, UFW before hand-rolled nftables) · management separate from lab traffic · capture storage can never exhaust VM storage · reversible changes preferred · raw RAID capacity ≠ usable capacity · no unsupported repos or PPAs (one recorded exception: GNS3's own channel, and the build actually uses a pip wheelhouse) · maintain a documented known-good configuration.

## Decisions of record (do not silently re-litigate)

Ubuntu 24.04 LTS · Malcolm as the integrated analysis stack (no separate Zeek/Arkime installs; version pin owned by `scripts/r770-offline-fetch.sh` — see `OWNERS.md`) · Suricata disabled initially · GeoIP descoped · OVS deferred · Windows endpoints descoped · curated APT bundle (not a mirror) · **Ubuntu 24.04 Proxmox VM + Docker CE staging by default; RHEL 8 + rootful podman a supported alternative** (default set 2026-09-04, RHEL path added 2026-09-11; **any container runtime accepted on capability, not name, since 2026-09-14** — the preflight probes `info`, egress and the save format, and rootless podman or Docker CE on RHEL warn instead of refuse — run `scripts/r770-staging-preflight.sh` before any fetch) · ext4 256 GB+ transfer media · ad-hoc bundle cadence · **bump moved pins at cut time** (the grafana-oss hold is moot: monitoring descoped) · **the kit's `staging/` is the bundle pipeline and pin owner of record** (2026-12-01; `sim-lab-basic` — this repo's pipeline scripts are superseded, the AWS end-to-end rehearsal is superseded by the kit's Proxmox rehearsal, and no R770 work happens until that rehearsal's finish-line run is recorded) · **Monitoring descoped (2026-12-05, operator)**: no Prometheus/Grafana/Alertmanager/exporters, no `monitoring.lab`; accepted risks in `PRD.md` §6 · **Dell firmware is not a bundle item** (2026-09-25; handled on the R770 directly — `verify` no longer checks `dell/`) · **No iDRAC or PERC work on the R770** (2026-09-24): no firmware, controller-setting, virtual-media or out-of-band actions, and nothing that queries either; the PERC key-custody gate and the iDRAC recovery-path gate are dropped as accepted risks. Changing any of these requires the operator's explicit say-so; record the change in `PRD.md` §6 and `docs/plans/r770-dependency-manifest.md` §0.

## Repo map

See `README.md`'s "What's here" table — the single map of this repo. Do not duplicate it here.

When docs and reality disagree, reality (discovery output) wins — then update the docs.
