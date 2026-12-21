# Read-only access

Scripted (and AI-assisted) documentation work uses dedicated **read-only** accounts, never your
admin logins. Their credentials live in `~/.config/homelab/credentials.env` (outside the repo,
`chmod 600`); the template is [`credentials.env.example`](credentials.env.example).

| System | Account | Rights | Used by |
|---|---|---|---|
| MikroTik | user `claude-ro`, SSH key | group `readonly`: no write, reboot, policy or **sensitive** | `make mikrotik-export`, `make mikrotik-status` |
| UniFi OS Server | local admin `claude-ro`, password | **View Only** role in Network | `make unifi-status` |
| Proxmox VE | token `claude@pve!docs` | role `PVEAuditor` (only `*.Audit`) | `make pve-status` |

```bash
make check-access   # test all three
make status         # print live state, compare with inventory.yaml
```

`make status` prints to the terminal only. The raw output contains client hostnames and DHCP
details, so copy what you need into `inventory.yaml` by hand. All scripts only send GET requests
or read-only commands (plus the UniFi login, a POST).

## MikroTik

A group without `sensitive` means `/export` can't reveal secrets, even by mistake.

```
/user group add name=readonly policy=ssh,read,test,!local,!telnet,!ftp,!reboot,!write,!policy,!password,!web,!sniff,!sensitive,!api,!romon,!winbox,!rest-api
/user add name=claude-ro group=readonly address=192.168.88.0/24 password=<long random, never used>
```

Create a dedicated key on your PC, upload the `.pub` file to the router (Winbox/WebFig -> Files),
then import it:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/homelab-ro -C homelab-ro
```
```
/user ssh-keys import public-key-file=homelab-ro.pub user=claude-ro
```

Tighter: `address=<your-PC-IP>/32` instead of the whole subnet (today the whole VLAN 1 is allowed).

**Revoke:** `/user remove [find name=claude-ro]` (and `/user group remove [find name=readonly]`).

## UniFi

The script logs in as a local **View Only** admin (`POST /api/auth/login`) and then only sends
GET requests with that session. The role is enforced by UniFi, so the session can't change
anything, whatever the script sends.

Why not an API key: a key gets the permissions of the admin who created it, there is no read-only
flag on the key, and a View Only admin isn't allowed to create one. A key made by your own admin
account would be a full admin key, so don't use one here.

1. UniFi OS Server -> Admins & Users -> create a new admin, tick **Restrict to local access only**
   (local login, no UI account and no MFA, so the script can log in), username `claude-ro`, long
   random password (password manager), **View Only** for Network, no access to other apps.
2. Put `UNIFI_USERNAME` / `UNIFI_PASSWORD` in `credentials.env`.

The password sits in plain text in `credentials.env` (`chmod 600`). It only gives View Only access.
Too many failed logins in a row get rate-limited by UniFi (HTTP 429): wait a few minutes.

API used: the classic API (`/proxy/network/api/s/<site>/...`: devices, uplinks, port profiles). The
Integration API (`/proxy/network/integration/v1/...`) accepts only API keys, so it isn't used. It
would give friendly model names; the script maps the model codes itself (`UNIFI_MODELS`).

**Revoke:** delete the `claude-ro` admin in Admins & Users.

## Proxmox

On the Proxmox host shell:

```bash
pveum user add claude@pve --comment "read-only docs access"
pveum acl modify / --users claude@pve --roles PVEAuditor
pveum user token add claude@pve docs --privsep 0   # prints the secret once -> PVE_TOKEN_SECRET
```

`PVEAuditor` can read guest configs, storage, disks and backup jobs. It can't list backup files
inside storage, and can't start, stop or change anything.

**Revoke:** `pveum user token remove claude@pve docs` and `pveum user delete claude@pve`.

## Not given

- **Home Assistant:** HA has no read-only tokens, any token can control devices. Share config
  files (Samba/SSH add-on) instead.
- Password manager, ISP modem, GitLab runner, any admin account.
