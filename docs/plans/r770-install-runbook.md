# R770 Install Runbook — from bundle to running lab

> **Since 2026-10 the R770 install runs from the bundle's `kit/`.** Every
> bundle carries sim-lab-basic at `kit/` (the fetch's `kit` stage, required
> by `r770-bundle.sh verify --strict`). After `./r770-bundle.sh verify .`,
> run `sudo <bundle>/kit/scripts/r770-install.sh discover`, then `plan`, then
> `run --yes`. See sim-lab-basic's `docs/deployment-runbook.md`, "The
> installer". The hand-typed procedure below is the reference for what each
> step does. `site/scripts` is no longer the deploy path.

The R770 side of the air gap. Its counterpart is `r770-staging-runbook.md`,
which builds the bundle; this document installs it.

**Nothing here reaches the internet.** No `apt install` from upstream, no
`pip install`, no `docker pull`, no `curl`, no `wget`. If a step appears to
need the network, the step is wrong — stop and fix the bundle, not the box.

**Owned facts are referenced, never restated.** Versions come from the pin
block in `scripts/r770-offline-fetch.sh`; bundle sizes and cycle history from
`state/inventory/bundles.md`; hardware and phase status from
`state/BUILD-STATE.md`. See `OWNERS.md` before quoting any figure here.

---

## Where this runbook stops today

Read this before planning a window. The install is **not** a single sitting.

| Part | Phase | Needs first |
|---|---|---|
| 1–3 Receive, verify, APT repo | 3 → import | Phase 3 storage mounted (bundle lands on `/data/staging`) |
| 4–5 Docker + images | 6 | Part 3 |
| 6 VM base images | 7 | Part 3 |
| 7 GNS3 | 8 | Parts 4–6 |
| 8 Malcolm | 10 | Parts 4–5 |
| 9–11 Enrichment, portal, docs | 13, 14 | Part 8; lab CA (10.0) |

There is **no iDRAC gate** — the operator dropped it on 2026-09-24 (no iDRAC or
PERC work on the R770; see `PRD.md` §6). Phase 5 (management networking) is no
longer a precondition for these parts; its own risk is handled when it is built.

---

## Part 0 — Before the media leaves staging

Do not skip this because the bundle "looks fine". The gapped side can only
verify what the manifest asserts; trust is established on staging.

- [ ] Manual category staged: `gns3/appliances/` (Dell firmware is not a bundle item since 2026-09-25)
- [ ] **Manifest regenerated after those manual additions** —
      `./scripts/r770-bundle.sh manifest <bundle-dir>`. A manifest written
      before a file existed cannot see that file.
- [ ] Gate passed on staging: `./scripts/r770-bundle.sh verify <bundle-dir> --strict`
- [ ] Ubuntu ISO GPG signature verified on staging (staging runbook Step 5)
- [ ] Gate passed again **from the transfer media**, before it leaves
- [ ] Site AV/content scan per policy

---

## Part 1 — Receive and gate on the R770

### 1.1 Mount the media read-only first

Read-only until the gate passes. A bundle that fails verification must not be
writable by the box that just rejected it.

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINT      # identify the device — never assume
sudo mkdir -p /mnt/bundle
sudo mount -o ro /dev/<device> /mnt/bundle      # discovered name, not a placeholder
```

### 1.2 Run the gate

The verifier travels inside the bundle root and is covered by the manifest, so
it is gated by the same hashes as the payload.

```bash
cd /mnt/bundle/bundle-YYYYMMDD
./r770-bundle.sh verify .
```

| Exit | Meaning | Action |
|---|---|---|
| **0** | PASS | proceed |
| **2** | PASS WITH WARNINGS | disposition every warning in writing before proceeding |
| **1** | FAIL | **do not import.** The media is suspect; re-cut on staging |

Record the exact exit code and the summary line. "It passed" is not evidence.

### 1.3 Confirm the rollback exists

```bash
ls -d /data/staging/bundle-*          # the previous bundle is the rollback
```

The previous bundle stays on the box until this one has validated end to end.
Never delete it during an import.

### 1.4 Copy to local storage

```bash
sudo mkdir -p /data/staging
sudo cp -a /mnt/bundle/bundle-YYYYMMDD /data/staging/
cd /data/staging/bundle-YYYYMMDD
./r770-bundle.sh verify .            # gate again after the copy
sudo umount /mnt/bundle
```

Verifying after the copy catches a truncated or bit-flipped transfer. It costs
minutes; discovering it during a Malcolm deploy costs a bundle cycle.

The deploy scripts, configs and analyst wiki travel inside the bundle's
`site/` and are run from `/data/staging/bundle-YYYYMMDD/site/scripts/`.

---

## Part 2 — Preconditions

Confirm, do not assume:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT | grep -E '/var/lib/docker|/data|/srv'
df -h /var/lib/docker /data/pcap /data/index /srv/gns3 /srv/vms
systemd-detect-virt ; uname -r ; lsb_release -d
```

Every logical volume in the storage layout must be mounted at its intended
path **before** anything is imported. `docker load` into an unmounted
`/var/lib/docker` writes onto the root filesystem and fills it.

---

## Part 3 — APT: point the box at the local repo  *(GATED)*

**This edits `/etc/apt/sources.list.d/` and changes where the machine gets
software. Show current vs proposed and get explicit confirmation first.**

### 3.1 Place the repo

```bash
sudo mkdir -p /srv/repo
sudo cp -a /data/staging/bundle-YYYYMMDD/apt /srv/repo/
ls /srv/repo/apt/Packages.gz          # the flat-repo index must be present
```

### 3.2 Save the existing configuration — the rollback

```bash
sudo tar czf /root/apt-sources-$(date +%F).tar.gz \
    /etc/apt/sources.list /etc/apt/sources.list.d/
```

### 3.3 Replace the sources

```bash
sudo mv /etc/apt/sources.list.d /etc/apt/sources.list.d.upstream
sudo mkdir -p /etc/apt/sources.list.d
sudo sh -c ': > /etc/apt/sources.list'
echo 'deb [trusted=yes] file:/srv/repo/apt ./' | \
    sudo tee /etc/apt/sources.list.d/r770-local.list
echo 'Acquire::Languages "none";' | \
    sudo tee /etc/apt/apt.conf.d/99r770-no-translations
sudo apt update
```

The flat repo has no `Translation-*` files, so without this `apt update` prints
harmless `Translation-en` fetch errors on every run; this silences them.

`apt update` must succeed and must contact **only** `file:/srv/repo/apt`. Any
line mentioning an upstream host means a source survived — stop and fix it.

### 3.4 Disable the phone-home paths

```bash
sudo systemctl disable --now unattended-upgrades 2>/dev/null || true
sudo apt-get purge -y snapd
sudo chmod -x /etc/update-motd.d/* 2>/dev/null || true
```

Updates now arrive by bundle. That is deliberate, and it is the accepted cost
of the air gap.

**Rollback for Part 3:** restore the tarball from 3.2, delete
`/etc/apt/apt.conf.d/99r770-no-translations`, `apt update`.

---

## Part 4 — Docker Engine  *(Phase 6)*

The `docker-ce` debs ship in the bundle's `apt/`. Install from the local repo.

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl enable --now docker
docker info --format '{{.ServerVersion}} / {{.DockerRootDir}}'
```

`DockerRootDir` must read `/var/lib/docker` on its own logical volume.

Configure no registry mirrors — there is no registry to reach. Confirm:

```bash
docker info --format '{{.RegistryConfig.Mirrors}}'     # expect []
```

---

## Part 5 — Load the container images

Three independent list/payload pairs. Each is loaded, then its tags are
asserted against the list that travelled with it.

```bash
cd /data/staging/bundle-YYYYMMDD
docker load -i malcolm/malcolm-images-*.tar.gz
docker load -i docker/monitoring-images.tar.gz   # name kept; now carries only the mkdocs-material image
docker load -i gns3/docker-nodes/gns3-node-images.tar.gz
```

### Assert the tags — `docker load` lies by omission

`docker load` reports success even when the resulting tag set is incomplete.
Verify against the bundle's own lists:

```bash
./scripts/r770-malcolm-deploy.sh assert-tags /data/staging/bundle-YYYYMMDD
```

For the other two pairs, compare directly:

```bash
# docker image ls drops the default registry: docker.io/squidfunk/mkdocs-material:TAG is
# listed as squidfunk/mkdocs-material:TAG, docker.io/library/nginx:TAG as nginx:TAG.
# Normalise both sides, or every docker.io image looks missing.
norm() { sed -E 's#^docker\.io/library/##; s#^docker\.io/##'; }
docker image ls --format '{{.Repository}}:{{.Tag}}' | norm | sort > /tmp/loaded.txt
comm -23 <(grep -vE '^\s*(#|$)' docker/monitoring-image-list.txt | norm | sort) /tmp/loaded.txt   # expect empty
comm -23 <(grep -vE '^\s*(#|$)' gns3/docker-nodes/image-list.txt | norm | sort) /tmp/loaded.txt  # expect empty
```

Any line printed by `comm` is an image that did not load. Stop.

---

## Part 6 — VM base images  *(Phase 7)*

```bash
sudo mkdir -p /srv/vms/base
sudo cp -a /data/staging/bundle-YYYYMMDD/images/* /srv/vms/base/
qemu-img info /srv/vms/base/<image>          # confirm format and virtual size
```

Boot one throwaway guest — create → boot → network-test → destroy — before
trusting the pool.

---

## Part 7 — GNS3  *(Phase 8 — needs Phases 6 and 7)*

### 7.1 Server from the wheelhouse

No `pip install` from the internet. The wheelhouse is the index.

`python3 -m venv` needs `python3-venv` (+ `python3.12-venv`, `python3-pip-whl`) from the
curated set installed in Part 3 — without them the venv is created with no `pip` and the
next line fails with "No such file or directory" (seen on staging 2026-09-12). GNS3 3.x also
writes its controller database and JWT key **beside its config file**, so the directory
holding `gns3_server.conf` must be owned by the user the server runs as.

```bash
python3 -m venv /opt/gns3
/opt/gns3/bin/pip install --no-index \
    --find-links /data/staging/bundle-YYYYMMDD/gns3/wheelhouse gns3-server
/opt/gns3/bin/gns3server --version
```

`--no-index` is load-bearing: without it pip reaches for PyPI and hangs.

### 7.2 Appliance definitions and images

```bash
sudo mkdir -p /srv/gns3/{projects,images,appliances}
sudo cp -a /data/staging/bundle-YYYYMMDD/gns3/definitions/*.gns3a /srv/gns3/appliances/
sudo cp -a /data/staging/bundle-YYYYMMDD/gns3/appliances/*        /srv/gns3/images/
```

Definitions are free even where the images are licensed. A definition whose
image was never staged will appear in the GUI and fail at boot — inventory
them against what you actually hold.

---

## Part 8 — Malcolm  *(Phase 10 — needs Phases 3, 6, 9)*

### 8.1 Unpack and configure

```bash
cd /data/staging/bundle-YYYYMMDD
# install: unzips the bundle's malcolm-*-docker_install.zip into MALCOLM_ROOT
# (default /opt/malcolm). configure: Malcolm's own install.py --non-interactive
# --configure, importing the R770 config below -- not a script from this repo.
# Needs root, needs python3-ruamel.yaml + python3-dotenv (in apt/ since 2026-09-12).
sudo ./site/scripts/r770-malcolm-deploy.sh install /data/staging/bundle-YYYYMMDD
sudo ./site/scripts/r770-malcolm-deploy.sh configure \
    /data/staging/bundle-YYYYMMDD/site/config/malcolm/malcolm-config.json
```

The first `configure` runs the zip's top-level `/opt/malcolm/install.py` from
`/opt/malcolm`: it extracts Malcolm to `/opt/malcolm/malcolm`, then configures.
That installer can do this only **once** — with `malcolm/` present it aborts
(`/opt/malcolm/malcolm already exists, please specify a different installation
path`, seen on the 26.08 proof run). So once the tree exists, `configure` runs
the tree's own `malcolm/scripts/install.py` (`scripts/configure` is a symlink to
it) from `/opt/malcolm/malcolm` instead, with the same flags and still as root:
Malcolm's supported reconfigure path, no tarball step. The installer sizes the
JVM heaps to the host by itself; the imported config then sets them (see 8.3).

**Changing the config later** (edit `malcolm-config.json`; `configure` re-runs
only when its sha256 differs from the last successful run): every installer
run rewrites `malcolm/docker-compose.yml`, which puts nginx-proxy back on
`0.0.0.0:443` and drops the Arkime `config.orig.ini` mount — so it is always
`configure`, then `bind-loopback`, then `arkime-config`, then `start` (which
refuses until `bind-loopback` has run again). On a stack that is
already running, `start` only reports "already running" and does not apply the
new config: restart it with Malcolm's own `restart`, as the PUID user (8.1):
`cd /opt/malcolm/malcolm && sudo -u <puid-user> env HOME=/opt/malcolm/malcolm ./scripts/restart --quiet`,
then `health`.

**ESP tracking — after every `configure`.** Malcolm's Arkime makes no
session for ESP (IP protocol 50), and Zeek logs none, so IPsec payload traffic
is invisible in Malcolm unless Arkime's `trackESP` is on. Malcolm has no config
key for it, but Arkime 5 reads `ARKIME_<section>__<key>` from the environment,
and `malcolm/config/arkime.env` is loaded by both Arkime containers. Every
installer run rewrites the `config/*.env` files, so after each `configure`
make sure `malcolm/config/arkime.env` holds exactly one line
`ARKIME_default__trackESP=true` (append it, or replace another value; keep the
file's owner and mode), then restart so the containers are recreated. Measured
on staging VM 9770, 2026-09-26 (`state/inventory/staging-kit-rehearsal-2026-09-26.md`,
finding 15); the R770 kit's `r770-malcolm-deploy.sh configure` does this
itself. `site/scripts/r770-malcolm-deploy.sh` does not yet — a follow-up.

**Malcolm's own tools run as the PUID user, never as root.** `auth_setup`,
`start` and the rest of `malcolm/scripts/` are symlinks to `control.py`, which
refuses root — including a root *identity*: `getpass.getuser()` reads
`LOGNAME`/`USER`, which `sudo` sets to root (the 26.08 proof run failed with
`Exception: auth_setup should not be run as root`). `install.py` (configure)
is fine as root. You still run the script with `sudo`; for `auth` and `start`
it drops to that user itself (`runuser -u <user> -- env HOME=… USER=…
LOGNAME=…`, in `malcolm/`).

**Where PUID/PGID come from.** `processUserId`/`processGroupId` in
`config/malcolm/malcolm-config.json`; `configure` writes them into
`malcolm/config/process.env` (the file the containers use) on every run, so
change them in the JSON and re-run `configure` — never edit `process.env`,
which the next `configure` overwrites. The repo's JSON keeps the staging VM's
values (uid/gid of its `ubuntu` user). **On the R770 the Malcolm user is a
dedicated system user**, the planned `malcolm` account
(`docs/superpowers/specs/2026-09-14-account-provisioning-design.md`; the
rehearsal's uid must not be reused): create it and add it to `docker`, set
`processUserId`/`processGroupId` in the JSON to its uid and primary gid, then
`configure`. If its home is not its own to write (a system user's home such as
`/opt/malcolm` is root's), the script sets `HOME` to `/opt/malcolm/malcolm`,
which it has chowned to the user.

The script refuses, changing nothing, if `process.env` is missing, `PUID` or
`PGID` is missing or not a number, `PUID` is 0, the uid has no passwd entry,
`PGID` is not that user's primary gid (`runuser` takes the group from passwd,
so a mismatch gives files the wrong group), or the user is not in `docker`
(fix: `sudo usermod -aG docker <user>`).

**What it chowns.** Before `auth` and `start` it chowns `/opt/malcolm/malcolm`
to `PUID:PGID` (skipped when already owned — the installer chowns only
`config/`) and `chown -R`s the host data dirs the compose binds name — the
upload dir, `pcapDir` (pcap-monitor's `/pcap` source) and `indexDir`
(opensearch's data source) — when the dir or one of its direct children is not
yet `PUID:PGID`. A data dir on a filesystem that `/etc/fstab` names but that is
not mounted is refused first, changing nothing: the longest `findmnt --fstab`
target that is the dir or an ancestor of it must pass `mountpoint -q`, because
an unmounted LV mountpoint is an empty root-owned dir that would otherwise take
the mkdir and chown on the root filesystem (a dir with no fstab entry over it
but `/` — the staging VM — is not checked further). A missing data dir is then
created (left to docker it would be created root-owned); a missing *parent* is
refused. Each bind source must be canonical as written
(`realpath -m`, no `..`, `//` or trailing `/`), not a symlink, and either
strictly under `/opt/malcolm/malcolm` or exactly `pcapDir`, `pcapDir/upload` or
`indexDir` of the config `configure` last imported (it keeps a copy in
`/opt/malcolm/.r770-deploy/`; with no copy, anything strictly under `/data`
except `/data/pcap`). `/`, any top-level dir, `/data` and `/data/pcap` — the LV
root holding `cases/` and `archived/` — are never chowned. Anything else
refuses with nothing changed. Check before `auth`:

```bash
grep -E '^P[UG]ID=' /opt/malcolm/malcolm/config/process.env
id -nG "$(getent passwd "$(sed -n 's/^PUID=//p' /opt/malcolm/malcolm/config/process.env)" | cut -d: -f1)"   # must list docker
```

`install` on a box that already has Malcolm only ever confirms it: if the
bundled `malcolm-*-docker_install.zip` has the sha256 recorded at install time
(`/opt/malcolm/.r770-deploy/install.sha256`) it reports "already installed" and
exits 0; if the zip differs it refuses and names both hashes. If there is a
Malcolm tree but no stamp (an interrupted `install`, or one done before this
script), it refuses too: inspect the tree, move `/opt/malcolm` aside, re-run.
**An upgrade is a deliberate operator step**, not a side effect of re-running
`install` against a newer bundle: stop Malcolm, move `/opt/malcolm`
aside (keep it until the new stack verifies), then run `install`, `configure`,
`auth`, `bind-loopback`, `arkime-config`, `start`, `health` and `verify` again.

### 8.1a Generate the auth material — not optional

`--configure` writes the `.env` files and nothing else. `htpasswd`, the TLS
certs, the OpenSearch keystore and `arkime/etc/wise.ini` all come from
`auth_setup`, and compose refuses to start without them (bind sources missing).
Unattended form, hashes generated on the box:

```bash
# /root/analyst-pw: owned by root, mode 600 (or 400), not a symlink, one line,
# the analyst password and nothing else. Create it without the password ever
# touching shell history or argv (type the password at the prompt, then Enter).
# bash, not sh: Ubuntu's sh is dash, whose `read` has no -s (no-echo) flag.
sudo install -m600 -o root -g root /dev/null /root/analyst-pw && sudo bash -c 'umask 077; printf "analyst password: " >&2; read -rs p && echo >&2 && printf %s "$p" > /root/analyst-pw'
sudo stat -c '%U %a %F' /root/analyst-pw   # expect: root 600 regular file
# auth reads it once into a shell variable and only ever puts it on a pipe
# (openssl passwd -stdin, htpasswd-in-docker) -- never in argv, env, or a log.
sudo ./site/scripts/r770-malcolm-deploy.sh auth /data/staging/bundle-YYYYMMDD \
    --password-file /root/analyst-pw
```

The *password* is pipe-fed. Its *hashes* go to `auth_setup` in argv, because
flags are Malcolm's only unattended interface: while `auth_setup` runs, the
MD5-crypt hash (`--auth-admin-password-openssl`) is briefly visible to local
users in the process list. The htpasswd entry uses bcrypt. Run it on a box with
no other interactive users.

`auth_setup` runs as the PUID user (8.1), so the files it writes are that
user's. `auth` is a no-op once `nginx/htpasswd` exists. `--force` re-runs it with
**every** `--auth-generate-*` flag, so on an initialized stack it also
regenerates the internal postgres, netbox, valkey, opensearch and keycloak
credentials. It is not a password-change path; do not use it to rotate the
analyst password on a running stack.

Remove `/root/analyst-pw` once `verify` (8.4) has passed:
`sudo rm -f /root/analyst-pw`.

### 8.2 Pin the heavy data to the right volumes

Bind PCAP to `/data/pcap/raw` and OpenSearch to `/data/index`. Left at
defaults, both land on the Docker volume and fill `/var/lib/docker`.

`config/malcolm/malcolm-config.json` does this with `pcapDir` and `indexDir`,
which take effect **only with `useDefaultStorageLocations: false`** (true makes
the installer ignore them; `tests/malcolm-deploy.bats` pins all three). Any
storage dir left unset (`<MALCOLM_CONFIG_NONE>`) falls back to Malcolm's
in-tree default — checked in 26.08's `installer/actions/shared.py`
(`get_or_default`: the config value or `DEFAULT_*`) — so `zeekLogDir` stays
`malcolm/zeek-logs`, which `verify` reads.

### 8.3 Size OpenSearch to this host, not to the installer's default

The installer's default heap is sized for a much smaller box than the R770 and
a much larger one than a rehearsal VM. What `configure` imports today is the
rehearsed `osMemory: 4g` carried in `config/malcolm/malcolm-config.json`. To
change it, edit that file from the steady-state budget in the buildout plan §8,
re-run `configure`, then `bind-loopback`, `arkime-config` and a restart (8.1,
"Changing the config later"), and record the value you chose.

### 8.4 Bring it up

Take Malcolm off `0.0.0.0:443` first so the portal can own it (buildout §9;
re-apply after every installer run — the installer regenerates the file, and a
`docker-compose.override.yml` is ignored because `control.py` passes `-f`):

```bash
# Checked against the compose file of the bundled 26.08 installer (not yet on
# the R770): the published-port line is `    - 0.0.0.0:443:443`, with no
# `/tcp` suffix (both spellings are accepted; a bare sed for the `/tcp` form
# silently no-ops on this file).
sudo ./site/scripts/r770-malcolm-deploy.sh bind-loopback
# bind-loopback edits the compose file as root and gives it back its owner.
# arkime-config: Arkime drops every ESP packet as "unknown" unless its config.ini
# has trackESP=true, and no Malcolm env variable sets it (found on the staging
# IPsec rehearsal, 2026-10-09). The verb reads config.orig.ini out of the arkime
# image named in the compose file, adds trackESP=true, keeps it at
# malcolm/arkime/etc/config.orig.ini and bind-mounts it read-only over the
# image's copy in the arkime and arkime-live services -- the file the container's
# entrypoint renders config.ini from when the container is created. Re-run after
# every configure (the installer rewrites the compose file); on a running stack
# it needs a stop and start to take effect. health checks the running container.
sudo ./site/scripts/r770-malcolm-deploy.sh arkime-config
# start runs Malcolm's own ./scripts/start --quiet, not raw 'docker compose up':
# control.py creates the keystore and touches files compose needs first, and
# without --quiet it tails logs forever instead of returning. It runs as the
# PUID user from config/process.env (8.1), after the tree and data-dir chown.
sudo ./site/scripts/r770-malcolm-deploy.sh start
sudo ./site/scripts/r770-malcolm-deploy.sh health   # 27 services; arkime and logstash are last to go healthy
sudo ./site/scripts/r770-malcolm-deploy.sh verify --password-file /root/analyst-pw
sudo rm -f /root/analyst-pw   # after auth and verify have both passed
```

`verify` uploads its capture to the directory Malcolm actually mounts for the
`upload` service, read from `malcolm/docker-compose.yml` (with this config's
`pcapDir` that is under `/data/pcap/raw`, not `malcolm/pcap/upload`), and
refuses if the compose file names none. Its Arkime check only counts sessions
from a window that opens just before its own capture.

**Integration decided by measurement (2026-09-12, staging).** Malcolm sits
behind the portal: `config/nginx/malcolm.lab.conf` proxies `malcolm.lab` to
`127.0.0.1:8443`; every site answered identically to direct access, every
redirect stayed relative, and the stack came up healthy with all egress
dropped. Evidence: `state/inventory/malcolm-rehearsal-2026-09-12.md`.

### 8.5 Never commit what this step generates

Malcolm writes auth material during configure. Nothing under `config/*.env`
goes into git, ever.

---

## Part 9 — Enrichment data

```bash
sudo mkdir -p /opt/enrichment
sudo tar xzf /data/staging/bundle-YYYYMMDD/enrichment/emerging.rules.tar.gz \
    -C /opt/enrichment
```

Suricata is disabled initially, so these rules are staged, not active. GeoIP is
descoped — there is no geo enrichment in this build.

These feeds are only as fresh as the last bundle. That staleness is an accepted
risk of the air gap and belongs in the cycle log, not in a surprise.

---

## Part 10 — Portal  *(Phase 13)*

The MkDocs build image comes from the monitoring-images tarball loaded in Part 5.
Internal CA only — the `.lab`
certificate comes from it (`r770-lab-ca.sh apply`, which installs
`/etc/nginx/ssl/{lab.crt,lab.key,ca.crt}`); distribute the CA certificate to
analyst browsers. No ACME, no Let's Encrypt: both need the internet.

### 10.0 Internal CA

The one internal CA and its `.lab` server certificate, before anything that
serves TLS. `plan` (the default) is read-only; `apply` creates the CA only if
there is none — it never replaces an existing one — issues the certificate if
absent and installs `/etc/nginx/ssl/{lab.crt,lab.key,ca.crt}`; `verify` checks
chain, SANs, expiry and key mode.

```bash
sudo ./site/scripts/r770-lab-ca.sh plan && sudo ./site/scripts/r770-lab-ca.sh apply && sudo ./site/scripts/r770-lab-ca.sh verify
sudo ./site/scripts/r770-lab-ca.sh export-ca > lab-ca.crt
```

Hand `lab-ca.crt` to analysts to install as a trusted root in their browsers
(and to pass as `--cacert` to an off-box `r770-portal.sh verify`, 10.1).

### 10.1 Portal

Needs, in this order: `r770-lab-ca.sh apply` (10.0 — the three files above), the
monitoring-images tarball loaded (Part 5; it now carries only the mkdocs image — `apply` builds the docs with the
mkdocs-material image named in the bundle's `docker/monitoring-image-list.txt`,
whose tag the fetch script's pin block owns) and Malcolm's `auth` (8.1a — its
`nginx/htpasswd` becomes the portal's one analyst login). Until every one of
those is in place, and every source file under `site/` is present, `apply`
refuses before it writes anything — nothing under `/etc/nginx`, `/srv/www` or
`/var/backups` is touched. `plan` (the default verb) is read-only and shows
what `apply` would install.

```bash
sudo ./site/scripts/r770-portal.sh plan
sudo ./site/scripts/r770-portal.sh apply
```

`apply` works in two stages. **Outside nginx first:** it copies
`config/portal/index.html` to `/srv/www/portal` and builds `docs.lab` from
`site/config/docs/mkdocs.yml` and `site/docs/analyst-wiki/*.md` under
`docker run --pull never --network none`, into `/srv/www/docs.new`, then swaps
it into `/srv/www/docs`. The docs are rebuilt only when the source stamp
(`/srv/www/docs/.r770-source.sha256`: mkdocs.yml, the wiki pages and the image
ID) changes. A failed build stops here with nginx untouched and no backup.
**Then nginx:** it works out what would change and, only if something would,
backs up `/etc/nginx` to a `0600` tarball in the `0700` directory
`/var/backups/r770-portal/` (the tarball holds `ssl/lab.key`), then installs
`config/nginx/conf.d/*` (the one `$connection_upgrade` map),
`config/nginx/snippets/*` (TLS, auth, security headers), and only the
`00-default-reject.conf` catch-all plus the `portal.lab`, `malcolm.lab` and
`docs.lab` vhosts (enabled by symlink), and installs Malcolm's `nginx/htpasswd`
as `/etc/nginx/lab.htpasswd` in one step at `0640 root:www-data` so all three
names share one login. `gns3.lab` is not installed.
**Any** failure after the backup — an install step or `nginx -t` — restores the
backup, prints `FAIL` and the backup's path, and does not reload. It reloads
nginx only if its config changed, so re-running it is safe; if nothing changed
but nginx is not running, it says so and exits 1 (`sudo systemctl start nginx`).

The catch-all rejects the TLS handshake for any name that is not one of the
three (a bare IP, an unknown name, IPv6), so browse by `.lab` name, over
`https`. No `.lab` vhost listens on `:80` — the firewall (10.2) admits only 22
and 443, so a redirect there would be unreachable.

**The portal login is a snapshot** of Malcolm's `nginx/htpasswd` taken at
`apply` time. After any later Malcolm `auth` run, re-run
`sudo ./site/scripts/r770-portal.sh apply` so the portal, docs and Malcolm
names keep one login.

`verify` checks each name for 401 without credentials and, given
`--user` and `--password-file` (together or not at all), 200 with them, over
TLS checked against `--cacert` (default `/etc/nginx/ssl/ca.crt`). The password
goes to curl on stdin, never argv. Without credentials it WARNs and skips the
200 checks. `--host <ip>` points the checks at another address (default
`127.0.0.1`); without `--host` it also checks that only nginx listens on
`:443`, which is what `bind-loopback` (8.4) set up. The user is the one
Malcolm's `auth` created (`analyst` unless you overrode it).

8.4 removed `/root/analyst-pw`, so the on-box check recreates it first, the
same way 8.1a does, and removes it again afterwards:

```bash
sudo install -m600 -o root -g root /dev/null /root/analyst-pw && sudo bash -c 'umask 077; printf "analyst password: " >&2; read -rs p && echo >&2 && printf %s "$p" > /root/analyst-pw'
sudo ./site/scripts/r770-portal.sh verify --user analyst --password-file /root/analyst-pw
sudo rm -f /root/analyst-pw
```

Or skip the password file on the box and run `verify --host <R770 address>
--cacert <lab CA cert> --user analyst --password-file <file>` from an analyst
workstation that trusts the lab CA.

Publish a `.lab` name only where a route genuinely exists. Discovery found
iDRAC on a different subnet from management; a name that resolves to something
unreachable is worse than no name.

### 10.2 UFW  *(GATED)*

A firewall change on a remote box, so it is gated (CLAUDE.md rule 3): run
`plan`, show its output — current `ufw status verbose`, the discovered
management path and the proposed ruleset — and get the operator's explicit
confirmation before `apply`. The policy is deny incoming by default, allow SSH
and `443/tcp` only on the management interface and only from its subnet. Nothing
is guessed: the interface, subnet and SSH port come from the live SSH session
(`$SSH_CONNECTION`), so run it as root from an SSH session, never a console.
`plan` refuses if any of that is missing, or if the rules would not admit the
current session.

**Every step keeps `SSH_CONNECTION` through sudo.** sudo's `env_reset` strips
it, and without it every verb except `revert`-to-disabled refuses (the refusal
says so). Set `UFW_EXPECT_IFACE` to the inventory's management interface
(`state/BUILD-STATE.md`: `lacp-trunk.10` on the R770) so discovery landing on
any other interface is a refusal too:

```bash
sudo --preserve-env=SSH_CONNECTION UFW_EXPECT_IFACE=lacp-trunk.10 ./site/scripts/r770-ufw.sh plan
sudo --preserve-env=SSH_CONNECTION UFW_EXPECT_IFACE=lacp-trunk.10 ./site/scripts/r770-ufw.sh apply   # --minutes N (1-60, default 10)
```

`apply` backs up `/etc/ufw`, `/etc/default/ufw` (where `ufw default` writes the
policy) and `iptables-save` to `/var/backups/r770-ufw/` (mode 700), adds and
reads back the two allow rules, then arms a **dead-man switch** — a detached
`ufw --force disable` after N minutes — before it sets deny-by-default and
enables UFW. It refuses while an earlier switch is still pending: confirm or
revert that one first.

What the switch does and does not do:

- it runs **`ufw --force disable`**: it fails **open** (no host firewall at
  all), it does not restore the previous ruleset. Run `revert` afterwards to get
  the pre-apply state back;
- it is a process in your SSH session's scope, so `plan` and `apply` refuse if
  logind has `KillUserProcesses=yes` (the sleeper would die with the session).
  The live value is read with `busctl get-property org.freedesktop.login1
  /org/freedesktop/login1 org.freedesktop.login1.Manager KillUserProcesses`;
  only if busctl is missing or fails does the script parse `logind.conf` and
  the `logind.conf.d/*.conf` drop-ins under `/etc`, `/run`, `/usr/local/lib`
  and `/usr/lib` `systemd/` (same name: the earlier directory wins; then file-name
  order, last setting wins);
- a **reboot inside the window loses it** while UFW stays enabled
  (`ENABLED=yes`). Do not reboot until `confirm` has run.

**Leave the current session open, open a NEW ssh session** and, within the
window, run the commands below. Open it **without connection sharing** —
`ssh -o ControlMaster=no -o ControlPath=none <host>` — or a multiplexed ssh
(`ControlMaster`/`ControlPath` in `~/.ssh/config`) reuses the TCP connection
`apply` recorded, and `confirm` refuses it:

```bash
sudo --preserve-env=SSH_CONNECTION ./site/scripts/r770-ufw.sh confirm
sudo --preserve-env=SSH_CONNECTION UFW_EXPECT_IFACE=lacp-trunk.10 ./site/scripts/r770-ufw.sh verify
```

`confirm` proves a new connection: `apply` records the established sshd
connections (`ss`) at the moment UFW is enabled, and `confirm` refuses unless
its own client address and port were **not** among them and **are** established
now. A terminal that was already open before `apply` rides on conntrack and
proves nothing, so it is refused — "confirm from a session opened AFTER apply".
If the new session cannot connect, do nothing — when the window closes, UFW
turns itself off. If `confirm` reports that the switch already fired — or that
it fired *during* `confirm` ("UFW is being disabled") — UFW is (or is about to
be) disabled: re-run `apply`.

`verify` is read-only and its scope is **UFW state, listeners and Docker
publishing**: UFW active, default incoming deny, both allow rules and no
others, no pending auto-revert; no `docker-proxy` (or unidentified) listener
off loopback; and no DNAT rule in the nat `DOCKER` chain that is not pinned to
`-d 127.0.0.1/32` (that is how ports are published with `userland-proxy:false`,
where there is no listener to see). Both of those bypass UFW, so they FAIL.
The DNAT check is **IPv4 only**: ports Docker publishes through `ip6tables` are
not checked.
Other host listeners beyond SSH/443 are a **WARN**, not a FAIL: UFW's INPUT
chain filters them, so they are unreachable unless a rule admits them, but they
are worth knowing about. `verify` cannot see the box from outside its own
firewall: **reachability is checked from a second host** — the proof run does
`nc` from outside against the open and the closed ports.

**Rollback:**

```bash
sudo --preserve-env=SSH_CONNECTION ./site/scripts/r770-ufw.sh revert
```

`revert` restores `/etc/ufw` and `/etc/default/ufw` from the newest pre-apply
backup. If that backup had UFW disabled, UFW is left disabled and any pending
switch is cancelled. If it had UFW **enabled**, the re-enable is a firewall
change like `apply`: it arms the same 10-minute dead-man switch and needs
`confirm` from a NEW session, exactly as above. Its checks cover the *current*
session, not the restored rules: if the backup's rules do not admit SSH, the new
session cannot connect, `confirm` never runs, and recovery relies on the switch
firing — **fail-open**, UFW disabled. If the re-enable fails, `revert` can be
run again.

A backup taken before `/etc/default/ufw` was captured (the d9581cb version of
the script) has no `default-ufw`. `revert` to such a backup's **disabled** state
still works, with a WARN that `/etc/default/ufw` was not captured and is left as
is; `revert` to its **enabled** state is refused.

---

## Part 11 — Docs mirror  *(Phase 13)*

```bash
sudo mkdir -p /srv/docs
sudo tar xzf /data/staging/bundle-YYYYMMDD/docs/*.tar.gz -C /srv/docs
```

Docs mirrors are best-effort by design — a failed mirror warns, it never fails
a bundle. Expect gaps, and expect them to be reading material only.

---

## Part 12 — Dell firmware  *(reference only — not a bundle item since 2026-09-25)*

> Dell firmware is **not a bundle item** (operator, 2026-09-25): it is handled
> on the R770 directly, outside this runbook. No iDRAC or PERC work on the
> R770 (operator, 2026-09-24) — this runbook, and no script in this repo,
> applies firmware, queries, or otherwise touches iDRAC or the PERC. If the
> operator updates firmware themselves via iDRAC, the baselines below are
> for their reference only.

Installed baselines (Phase 1 evidence, for reference only): BIOS **1.7.5**
(2026-01-16) · iDRAC/LC **1.30.20.10** · PERC **8.14.0.0.28-40** · backplane
**1.92** · Broadcom NIC family **233.1.181.0** · PSU **1408** · CPLD
**109.125.104**. **IPMI-over-LAN is disabled on this chassis** (Serial-over-LAN
is enabled) — not that it matters here, since nothing in this repo automates
against iDRAC either way.

---

## Part 13 — Validate

```bash
apt install --dry-run <a package from the bundle>   # resolves from the local repo
docker image ls                                      # expected tags present
/opt/gns3/bin/gns3server --version                   # importable from the venv
./tests/run.sh                                       # the repo's own suite, green
```

Then the phase-level checks in buildout §13 for whatever was actually built.

**A phase does not advance on a red suite, and no phase is VERIFIED without
command output saved under `state/inventory/`.** An assertion is not evidence.

---

## Part 14 — Record the cycle

- [ ] Append the cycle row in `state/inventory/bundles.md` — date, versions,
      `verify` exit code, WARN dispositions, who carried the media, and
      whether it imported
- [ ] Update phase rows in `state/BUILD-STATE.md` with evidence paths
- [ ] Save command output under `state/inventory/`
- [ ] Keep the previous bundle until this one has validated end to end
- [ ] Commit

---

## If it goes wrong

| Symptom | First move |
|---|---|
| `verify` exits 1 | Do not import. Re-cut on staging; the media is suspect |
| `apt update` reaches upstream | A source survived Part 3.3. Restore 3.2, redo |
| `docker load` succeeds, tags missing | The tarball is incomplete. Re-cut; do not patch by hand |
| `pip` hangs | `--no-index` was omitted; it is reaching for PyPI |
| Root filesystem fills | A volume was not mounted before import. Stop, unwind, mount, redo |
| SSH lost during a network step | No out-of-band recovery path — the iDRAC gate was dropped 2026-09-24 (PRD.md §6); Phase 5 relies on `netplan try` and a saved rollback |

One change at a time: reproduce, observe, read logs, form one hypothesis, make
one controlled change, test, then keep or revert it.
