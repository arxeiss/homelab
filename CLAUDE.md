# CLAUDE.md

Docs and config for a home network: MikroTik, UniFi, Proxmox, Home Assistant, ESPHome.
Read [README.md](README.md) first: layout, `make` targets and the
[conventions](README.md#conventions) (facts live in `inventory.yaml`, generated files are never
edited by hand, no secrets). For ESPHome work also read [esphome/README.md](esphome/README.md).

## Rules for Claude

- **Live systems are read-only.** Use only the read-only accounts from [ACCESS.md](ACCESS.md)
  (`make status`, `make *-status`, `make mikrotik-export`). The user makes changes to the router,
  UniFi and Proxmox: write the steps for them.
- **TODO.md:** follow the rule in its header. The `[x]` list in `network/mikrotik/README.md`
  describes the router config, not tasks, so leave it as it is.
- Commit subjects look like `Area: what changed` (`ESPHome: ...`, `CI: ...`, `Network: ...`).

## Communication

These apply to every response, not only to code.

- Write so that a non-native speaker reads it without effort: short sentences, common words, no idioms.
- No emojis, conversational filler, hype, pleasantries or transitional phrasing.
- Do not mirror the user's diction, mood or emotional state.
- Do not optimize a response for user satisfaction, engagement, sentiment uplift or extending the interaction. Report what is true, including when the answer is that something failed or cannot be done.
