# Wazuh single-node stack

The compose file is **not vendored into this repository**. It is pulled from the upstream
`wazuh/wazuh-docker` repository at a pinned tag, so the stack matches a known-good official
release rather than a hand-edited copy.

## Prerequisites

- Docker Desktop with the WSL2 backend enabled
- At least 6 GB of RAM available to WSL2
- `vm.max_map_count >= 262144` inside WSL2

### Raising vm.max_map_count

The Wazuh Indexer will fail to start without this. On Windows the value is set inside the
WSL2 VM, not on the host.

```bash
# inside WSL2
sudo sysctl -w vm.max_map_count=262144
```

To persist it across reboots, add the following to `%UserProfile%\.wslconfig` on the Windows
host and restart WSL (`wsl --shutdown`):

```ini
[wsl2]
kernelCommandLine = sysctl.vm.max_map_count=262144
```

Verify after restart:

```bash
sysctl vm.max_map_count
```

## Deploy

```bash
git clone https://github.com/wazuh/wazuh-docker.git -b <PINNED_TAG>
cd wazuh-docker/single-node
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```

Replace `<PINNED_TAG>` with the release tag actually used and record it in
`architecture/architecture.md`. Check the upstream repository for the current stable tag; do
not assume a tag from documentation that may be out of date.

Dashboard: `https://localhost:443`

## Post-deploy checklist

- [ ] All containers report healthy (`docker compose ps`)
- [ ] Dashboard reachable and login works
- [ ] Default credentials changed
- [ ] Indexer disk usage monitored (it grows quickly)
- [ ] Wazuh version recorded in `architecture/architecture.md`

## Security notes

Default credentials ship with the upstream compose file and must be changed before the stack
is used. Credentials and generated certificates are excluded by `.gitignore` and are never
committed.
