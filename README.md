# homelab

Documentation and configuration-as-code for my home network, servers and Home Assistant.
Everything is plain Markdown, read it right here on GitHub.

![Network diagram](network/diagrams/network.svg)

> [!IMPORTANT]
> This repo is public. It contains **no secrets**: passwords live in a password manager,
> device secrets in git-ignored `secrets.yaml` files and are referenced by name
> (`!secret wifi_password`). Binary backups (Proxmox, UniFi `.unf`,
> MikroTik `.backup`, HA backups) live on backup storage, never here.
> See [servers/backups.md](servers/backups.md).

## Where to look

| I want to... | Go to |
|---|---|
| See what still needs to be done | [TODO.md](TODO.md) |
| See IPs, VLANs, devices, switch ports, WiFi | [network/inventory.md](network/inventory.md) |
| Understand VLANs and firewall rules | [network/README.md](network/README.md) |
| Router, switch + APs | [MikroTik](network/mikrotik/README.md), [UniFi](network/unifi/README.md) |
| Proxmox host and its guests | [servers/proxmox/README.md](servers/proxmox/README.md) |
| Know what is backed up, where | [servers/backups.md](servers/backups.md) |
| Set up read-only access for scripts | [ACCESS.md](ACCESS.md) |
| Home Assistant | [home-assistant/README.md](home-assistant/README.md) |
| Find how an ESPHome device is wired | [esphome/README.md](esphome/README.md) |

## Disaster? Start here

- Router died -> [servers/runbooks/replace-router.md](servers/runbooks/replace-router.md)
- Proxmox host died -> [servers/runbooks/restore-proxmox.md](servers/runbooks/restore-proxmox.md)

## Keeping it up to date

| Something changed... | Do |
|---|---|
| Device, IP, VLAN, port, WiFi | edit `inventory.yaml`, `make generate` |
| Not sure what changed | `make status`, compare with [network/inventory.md](network/inventory.md) |
| Router config | `make mikrotik-export`, review `git diff` |
| How/why something is set up | edit the `README.md` in that folder |
| New ESPHome device | [esphome/README.md](esphome/README.md#new-device) |

Then commit. The pre-commit hook blocks secrets; CI checks that `inventory.md` matches `inventory.yaml`.

## Conventions

- **Facts live in one place.** [`inventory.yaml`](inventory.yaml) holds devices, IPs, VLANs,
  links and WiFi. Other pages explain *why* and *how* and link to
  [`network/inventory.md`](network/inventory.md) instead of repeating it.
- **Generated files are committed, never edited by hand.** Edit the source, regenerate, commit both:

  | Generated file | Source | Command |
  |---|---|---|
  | `network/inventory.md`, `network/diagrams/network.svg` | `inventory.yaml` | `make generate` |
  | `*.svg` next to a `*.d2` | the [D2](https://d2lang.com) file, see [assets/d2/README.md](assets/d2/README.md) | `make generate` |
  | `esphome/devices/*/schematic.svg` | `schematic.py` next to it | `make generate` |
  | `network/mikrotik/export.rsc` | the live router | `make mikrotik-export` |

- Each folder's `README.md` documents that part of the setup.

## Layout

```
inventory.yaml            devices, IPs, VLANs, links, WiFi -> inventory.md + diagram
TODO.md                   open tasks (done ones are deleted, git keeps history)
ACCESS.md                 read-only accounts + credentials.env.example
network/
  README.md               design, firewall intent
  inventory.md            generated from inventory.yaml
  diagrams/               network.svg (generated) + hand-written *.d2 -> *.svg
  mikrotik/               README + export.rsc (`make mikrotik-export`, secrets hidden)
  unifi/                  README (controller settings; no .unf!)
servers/
  proxmox/                README (host, storage, guests)
  backups.md              what is backed up, where
  runbooks/               disaster recovery
home-assistant/           README + config/ (HA YAML: packages, automations, ...)
esphome/
  common/                 shared YAML (wifi, api, ota, ...)
  devices/<name>/         <name>.yaml + README.md (+ schematic.py, photos/)
scripts/                  generators + read-only status script used by the Makefile
assets/d2/                shared diagram style + icons (see its README)
```

## Quick start

```bash
make setup                  # Python venv: pyyaml, pre-commit
make hooks                  # pre-commit hooks incl. gitleaks secret scanning
make generate               # regenerate inventory.md + diagrams (D2 runs in Docker)
make check-access           # test read-only access (needs credentials, see ACCESS.md)
make status                 # live router/UniFi/Proxmox state, compare with inventory.yaml
make                        # list all targets
```
