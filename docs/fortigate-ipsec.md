# FortiGate IPsec (IKEv2) with SAML

How the `fortiipsec` profile type works, how to set it up, why it's built this way, and what to do when it doesn't connect.

It's meant for FortiGate dial-up IPsec VPNs that FortiClient connects to with **IKEv2** and **Enable Single Sign On (SSO) for VPN Tunnel**, i.e. the FortiGate has `set ike-saml-server` on the interface and signs users in through a SAML identity provider such as Microsoft Entra ID, often with Duo or another second factor behind it.

## What happens when you click Connect

1. `forti-ipsec login` asks the FortiGate for a SAML login over HTTPS on its `auth-ike-saml-port` (1001 by default), the way FortiClient does: `POST /saml_login` with a device UID and the local redirect port 8020.
2. The browser opens. You sign in with your identity provider and approve the second factor.
3. The FortiGate sends the browser back to `http://127.0.0.1:8020/?tokenid=…&username=…`. `forti-ipsec` is listening there, on localhost only, and takes the **one-time token**.
4. The root helper stores the token as the EAP password of the macOS VPN profile, in the System keychain.
5. The Shortcut `vpn <id> on` starts the VPN. The macOS IKEv2 client authenticates with the pre-shared key and Local ID, then with EAP-MSCHAPv2: the device UID as the username, the token as the password. That's how the FortiGate ties the tunnel to your SAML login.
6. macOS brings up `ipsec0` and sets the routes and DNS servers the FortiGate pushes. The menu shows the tunnel as connected once `ipsec0` is the primary interface.

Disconnect and Cancel run the Shortcut `vpn <id> off`.

## Why it's built this way

**The macOS IKEv2 client instead of a third-party one.** The tunnel, routes and DNS are handled by macOS itself, so there's no VPN daemon running as root and no third-party IKE code. The alternatives were openfortivpn-rs (young, would run as root, sets DNS through `/etc/resolv.conf`, which macOS ignores) and strongSwan plus a separate SAML step (more moving parts as root). Testing showed that the FortiGate accepts the macOS client: it doesn't require FortiClient's vendor IDs, only the UID as the EAP identity.

**A configuration profile.** A VPN that uses a pre-shared key *and* EAP can't be created in System Settings, only by a profile. A VPN profile must be a device profile (`PayloadScope = System`); a user profile installs without creating a VPN.

**Installed once, new token each time.** The token works exactly once. Reconnecting with the old one fails with `EAP-MSCHAPv2 E=691`, without any prompt. Installing a new profile per connect would need your approval each time. Instead, the profile stays and only its EAP password is replaced. macOS keeps that password in the System keychain as `<configuration UUID>.XAUTH`, with the device UID as the account.

**A stable device UID.** FortiClient sends a per-device UID. `forti-ipsec` derives one from the Mac's hardware UUID and the profile ID (SHA-256, 32 hex characters), so the UID in the profile and the one sent at login always match. The UID isn't secret; the token is.

**Shortcuts to start and stop.** `scutil --nc` doesn't list VPNs installed by a profile, so it can't start them. The Shortcuts action **Set VPN** can, and `shortcuts run` works from SwiftBar. Starting the VPN from your own app through `NEVPNManager` would need a paid Apple Developer account for the Personal VPN entitlement.

**Root only for the keychain write.** Writing to the System keychain needs root. The helper's `ipsec-token` command does only that: it reads the UID and token from stdin, checks them (UID: 32 uppercase hex characters, token: 8–512 URL-safe characters), finds the existing `IPSec XAuth Password` item for that UID and replaces its password. It can't create items or touch anything else. The worst a local process running as you can do with it is break your own next IPsec login.

## Requirements

- A FortiGate dial-up IPsec VPN with IKEv2, pre-shared key, EAP and SAML (`ike-saml-server`), NAT traversal on.
- The gateway proposals must include **AES-256 / SHA-256 / DH group 14** for phase 1 and phase 2, with PFS. Other values need a change in `bin/forti-ipsec` (`sa = …`).
- `/usr/bin/python3` (Command Line Tools: `xcode-select --install`).
- An admin account on the Mac, to install the device profile and the root helper.

### FortiClient settings and where they go

| FortiClient | Here |
| --- | --- |
| Remote Gateway | `host` column |
| IKE Version 2 | always |
| Authentication Method: Pre-shared key | Keychain, account = Local ID, service = host |
| Local ID | `user` column |
| Remote identifier: empty | the profile uses the gateway address |
| Enable SSO, port 1001 | `host` column, `:port` only when it isn't 1001 |
| EAP-Auth | always on |
| Phase 1 / 2: AES256, SHA256, DH group 14, PFS | fixed in the profile |
| Full tunnel | always (the profile sets `OverridePrimary`) |

## Setup

The example uses the profile ID `work-ipsec`, gateway `fw.example.com` and Local ID `ADMIN`.

### 1. Store the pre-shared key in Keychain

```bash
security add-generic-password -U -a ADMIN -s fw.example.com -w
```

Paste the key at the prompt. It's read only once, when the profile is created in step 5.

### 2. Pin the certificate on the SAML port

Most FortiGates serve their factory certificate on port 1001, which no public CA vouches for. Take its SHA-256 fingerprint:

```bash
echo | openssl s_client -connect fw.example.com:1001 2>/dev/null \
  | openssl x509 -noout -fingerprint -sha256 | tr -d : | cut -d= -f2 | tr A-F a-f
```

Compare it with the certificate in the FortiGate GUI or ask the firewall admin before you trust it: this is what protects the SAML login from a man in the middle. If the port has a publicly trusted certificate, use `-` instead.

### 3. Add the profile to `vpn.conf`

```text
# id        type         label  host            group  user   2fa  cert
work-ipsec  fortiipsec   Work   fw.example.com  -      ADMIN  duo  <sha256 from step 2>
```

`2fa` only changes the icon and the timeout message, the second factor itself happens in the browser.

### 4. Install the root helper

```bash
sudo ~/swiftbar-vpn/helper/install-helper.sh
```

This adds the sudoers rule for `helper ipsec-token`. It's the only time you type your password; SwiftBar never asks for it.

### 5. Create and install the VPN profile

```bash
vpn-connect profile work-ipsec
```

The profile opens in System Settings. Install it under **General → Device Management** with your admin password, then press Enter in the terminal. The profile file contains the pre-shared key; it's written with mode `0600` in a private temp directory and deleted at that point. The installed copy keeps the key in the System keychain.

The VPN appears in **System Settings → VPN** as "Work IPsec (work-ipsec)". Don't use its switch: the password stored in the profile is a placeholder or an already used token.

### 6. Create two Shortcuts

In the Shortcuts app, create:

| Name | Action |
| --- | --- |
| `vpn work-ipsec on` | **Set VPN** → Connect → "Work IPsec (work-ipsec)" |
| `vpn work-ipsec off` | **Set VPN** → Disconnect → "Work IPsec (work-ipsec)" |

The names must match exactly, `vpn-connect` calls them by name. Test them once in a terminal: `shortcuts run "vpn work-ipsec off"`.

### 7. Connect

Click **FortiGate IPsec → Work** in the menu. The menu shows "Sign in in the browser and approve Duo", then "Connecting to Work…", then the tunnel with its address. From a terminal: `vpn-connect work-ipsec` and `vpn-connect off`.

## Security

- The token never appears in a process list: it goes from `forti-ipsec` to the helper over stdin, and the helper passes it to `security -i` over stdin.
- The pre-shared key is read from your login keychain only when the profile is created, and the profile file is deleted right after it's installed.
- The SAML redirect listener binds to `127.0.0.1`, not to the network.
- A self-signed gateway certificate is pinned by SHA-256. A mismatch stops the login before the browser opens.
- Only the last token stays in the keychain, and it's already used.
- Root runs only the helper, which is root-owned and allowed by an exact sudoers rule.

## Troubleshooting

| Notification | Meaning |
| --- | --- |
| Shortcut "vpn … on" is missing | Step 6, check the exact name. |
| VPN profile not installed | No `IPSec XAuth Password` item for this Mac's UID: run step 5. Also after renaming the profile ID, since the UID depends on it. |
| Timed out - Duo not approved? | No browser sign-in within 5 minutes. |
| IPsec tunnel did not come up | The token was stored, but `ipsec0` didn't become the primary interface within 30 seconds. See the log below. |
| Connection failed - see Show last log | Usually a certificate mismatch or port 8020 in use. |

The IKE log of the macOS client:

```bash
log show --last 5m --info --predicate 'process == "NEIKEv2Provider"' \
  | grep -i -E 'eap|auth|proposal|notify|fail|error' | tail -40
```

- `EAP-MSCHAPv2 … E=691` means the FortiGate rejected the token: an old token, or the SAML user isn't in the group of the phase 1 or the firewall policy.
- `NO_PROPOSAL_CHOSEN` means the gateway proposals don't match AES-256 / SHA-256 / DH 14.
- `AUTHENTICATION_FAILED` before any EAP means a wrong pre-shared key or Local ID. Fix the Keychain entry and repeat step 5.

After sleep or a network change, macOS may need to re-authenticate the tunnel. The used token won't work then, so the menu shows the connection as lost: use Reconnect.

## Removing

```bash
sudo profiles remove -identifier local.swiftbar-vpn.work-ipsec
security delete-generic-password -a ADMIN -s fw.example.com
```

Then delete the two Shortcuts and the line in `vpn.conf`, and run `sudo helper/install-helper.sh` again to drop the sudoers rule.

## Limitations

- Full tunnel only, IPv4 only.
- Phase 1 / 2 proposals are fixed in `bin/forti-ipsec`.
- Each connect needs a browser sign-in, as with FortiClient.
- Tested with FortiOS SAML via Microsoft Entra ID and Duo, macOS 27.
