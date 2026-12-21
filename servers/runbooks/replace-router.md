# Runbook: replace the router

Use when the MikroTik is dead and you have new hardware (possibly a different model or vendor).

1. **Get online temporarily:** connect a laptop directly to the ISP modem if needed.
2. **Same model MikroTik?** Restore the binary `.backup` from backup storage. Done.
3. **Different MikroTik model:** open `network/mikrotik/export.rsc`, re-map interface names
   (`ether1` = WAN, `ether2` = trunk to switch, `wlan1`/`wlan2` WiFi), and paste section by section. Re-enter secrets
   (PPPoE, WiFi, WireGuard keys) from the password manager.
   **DHCP reservations:** the export masks MAC addresses (`XX:XX:...`), so take the real ones from
   the old router's leases if it still boots, else: Proxmox guests -> guest -> Network, UniFi devices
   -> controller device list, alarm -> its label. IPs: `reserved` rows in the inventory. Leave out
   `client-id=<masked>`: the lease then matches by MAC only.
4. **Other vendor:** rebuild from [Network overview](../../network/README.md) and
   [Inventory](../../network/inventory.md): VLANs, subnets, DHCP, DNS, firewall intent, NAT, and
   the DHCP reservations (`reserved` rows, MACs as in step 3).
5. **Verify:**
    - [ ] Clients on VLAN 1 get DHCP and internet
    - [ ] IoT devices on VLAN 20 reconnect, HA sees ESPHome devices
    - [ ] IoT -> default is blocked
    - [ ] UniFi devices are online in the controller
    - [ ] Infrastructure is on its reserved IP: `make mikrotik-status` (all `static`), UniFi .11, HA .12
6. Update `inventory.yaml` (model), run `make generate` and `make mikrotik-export`, commit.
