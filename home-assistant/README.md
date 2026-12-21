# Home Assistant

| | |
|---|---|
| Install | Home Assistant OS, VM 102 on Proxmox (2 vCPU, 4 GB RAM, 50 GB) |
| Status | **Running.** Next steps: [TODO](../TODO.md#home-assistant) |
| URL | http://192.168.88.12 (IP is a DHCP reservation on the router) |
| Port | 80, the default for new Home Assistant OS installs since 2026.8 (older installs keep 8123). Change in Settings -> System -> Network |
| Version | TODO |

## What is in git

[`config/`](config/) mirrors the YAML parts of HA's `/config`:

- `configuration.yaml`, `packages/` (one file per feature: automations, scripts, helpers together)
- YAML automations / scripts you care about versioning

**Not in git:** `.storage/` (UI-created config + tokens), databases, logs, `secrets.yaml`.
Anything created in the UI lives in `.storage/` and is covered only by HA backups. Write
it in YAML (a package) if you want it versioned here.

> [!WARNING]
> `zone.home` latitude/longitude reveals your address. Put it in `secrets.yaml`
> ([`config/secrets.example.yaml`](config/secrets.example.yaml) lists the keys).

## Syncing config with this repo

Options (pick one, TODO):

- **Studio Code Server add-on**: edit in HA, commit + push from its terminal.
- **Git pull add-on**: edit here, HA pulls from the repo.
- **Manual**: Samba/SSH add-on, copy files.

## Integrations

| Integration | Configured via | Notes |
|-------------|----------------|-------|
| ESPHome | UI | devices in VLAN 20, discovered via the router mDNS repeater, see [ESPHome](../esphome/README.md) |
| TODO | | |
