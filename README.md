# RelayWave — Proxmox single-node test installer

One-file installer for the **LAN-only development/test stack**. Run it on a Proxmox VE host (intended for **PVE1**); it creates a dedicated Debian 13 virtual machine and installs Podman and the app stack **inside the VM**, not on the PVE host.

## Install on PVE1

Log in as `root` on PVE1, then run:

```bash
curl -fsSL https://raw.githubusercontent.com/Notafbihoneypot/RelayWave/main/install.sh -o /root/relaywave-install.sh && bash /root/relaywave-install.sh
```

**Do not use `curl ... | bash`**: the installer reads an embedded archive from its own `install.sh` file, so it needs to exist on disk.

For a safer inspected installation:

```bash
curl -fsSL https://raw.githubusercontent.com/Notafbihoneypot/RelayWave/main/install.sh -o /root/relaywave-install.sh
sha256sum /root/relaywave-install.sh
less /root/relaywave-install.sh
bash /root/relaywave-install.sh
```

Expected SHA-256 for this initial installer:

```
ccc23f0a70836e1bc941d1f8b3d3b4a8582ca1a546253952859b419cb5307131
```

## Defaults

| Setting | Default |
| --- | --- |
| Guest OS | Debian 13 cloud image |
| VM resources | 2 vCPU, 4 GiB RAM, 40 GiB disk |
| Network | `vmbr0`, DHCP |
| VM name | `podcast-test` |
| Disk storage | Detected Proxmox image storage |
| Container runtime | Podman installed in guest if needed |

Installer prompts allow changing these defaults. It creates the VM, embeds the app in Cloud-Init, starts the VM, waits for the guest agent/app, and prints the discovered LAN IP and the generated VM console password. SSH password login is disabled in the guest; use the Proxmox console, or add your own SSH key from there.

## Service endpoints

- Dashboard: `http://<VM-IP>:8080`
- Blossom/media edge: `http://<VM-IP>:8081`
- Nostr relay: `ws://<VM-IP>:7447`

## Safety and limitations

- **TEST MODE ONLY**: don't port-forward these ports or deploy on an Internet-accessible bridge without proper network isolation. The installer assumes the VM's bridge is trusted LAN; it does not itself enforce a Proxmox firewall rule.
- Don't use real secrets or depend on the test stack for production publishing.
- This installer has passed syntax checks but has **not** been tested against your actual PVE1 hardware/configuration.
- Podman runs inside a dedicated VM. The installer may update a Proxmox directory storage's allowed content types to enable Cloud-Init snippets.
- Protect the generated VM login password and the Cloud-Init snippet containing its password hash.

To troubleshoot after creation, open the VM console and run `sudo tail -f /var/log/opencast-bootstrap.log`. To remove it, use the VMID reported by the script and confirm the VM is the test VM before destroying it.

## If the installer appears to fail

**Do not rerun the installer immediately**: the script may already have created a VM. On PVE1, run the read-only diagnostic helper:

```bash
curl -fsSL https://raw.githubusercontent.com/Notafbihoneypot/RelayWave/main/diagnose.sh -o /root/relaywave-diagnose.sh && bash /root/relaywave-diagnose.sh
```

If you chose a custom VM name, pass its VMID: `bash /root/relaywave-diagnose.sh 123`.

The tool reports VM status, whether the guest agent responds, Cloud-Init progress, recent bootstrap logs, Podman status, and the app service/container state. It does not change or delete anything. **Review any network addresses or sensitive log lines before sharing output.** If no VM exists, send the error printed by the original installer. The installer currently cannot diagnose a failed stage without its terminal output or guest logs.

### Recover an existing VM after the nftables/Podman netavark failure

If VM `103` named `podcast-test` exists but the app cannot start, **do not rerun install.sh** (which would create another VM). Run on PVE1:

```bash
curl -fsSL https://raw.githubusercontent.com/Notafbihoneypot/RelayWave/main/repair-vm.sh -o /root/relaywave-repair.sh && bash /root/relaywave-repair.sh 103
```

This checks the VM name, requires the guest agent, installs `nftables` if missing, qualifies the upstream Deno/Node container images for Podman, restarts `opencast-test.service`, and reports actual service status. It never deletes or creates VMs. If the app still fails, share the printed error without private data.

## Verify an existing podcast without email

The single-node installer now includes a private RSS administrative-control challenge.
Open **Import podcast** in the dashboard, connect a Nostr signer (the disposable test signer works only on your trusted LAN), paste the current podcast RSS feed and generate a one-time code.

Add the code to the **original host** as a channel-level Podcasting 2.0 TXT field with `purpose="verify"`. Save the feed, return to RelayWave and choose **Verify ownership**. Claims are linked to the authenticated Nostr public key. Challenges last 30 minutes. The verifier fetches only public HTTPS feeds with pinned public DNS addresses, no redirects, strict size limits and no contact with private network addresses.

This build **only verifies administrative feed control**. It does not copy media, publish imported RSS, notify directories, or redirect listeners. Feed host must expose Podcast TXT editing. No email is collected.

### Upgrade an existing RelayWave test VM

**Do not rerun `install.sh` on PVE1.** That creates another VM. For the existing `podcast-test` VM 103, run as root on PVE1:

```bash
curl -fsSL https://raw.githubusercontent.com/Notafbihoneypot/RelayWave/main/update-vm.sh -o /root/relaywave-update.sh && bash /root/relaywave-update.sh 103
```

This uses Proxmox guest-agent execution to update only the application source inside VM 103, rebuild/restart the Podman stack and keep persistent volumes intact. The feature updater can also run again safely and does not change any other VM.

### Repair the Blossom short-name build error

On Debian 13 with Podman's default strict registry configuration, a vendored Blossom Dockerfile containing `FROM denoland/deno:debian` fails because it has no fully qualified registry. The in-place repair command above patches this to `docker.io/denoland/deno:debian` and makes the correction persist through service restarts. It also qualifies the app's Node base image and corrects health checks for LAN-only bindings. The fresh VM installer has the same correction before its first build. Avoid weakening Podman policy by adding an unqualified registry search path.

### Existing VM 103: tested relay startup repair v2

The original RelayWave test bundle references `ghcr.io/mattn/nostr-relay:latest` three times (image lookup, pull, launch). The earlier repair failed by expecting only one occurrence. The new helper changes only the actual `podman run` command, ensures stale test containers can be removed without deleting bind-mounted data, and keeps the change idempotent.

Download the versioned repair **on PVE1** (do not reuse any old local `repair-vm.sh` download):

```bash
curl -fsSL https://raw.githubusercontent.com/Notafbihoneypot/RelayWave/main/repair-vm-v2.sh -o /root/relaywave-repair-v2.sh && bash /root/relaywave-repair-v2.sh 103
```

The repair script verifies each helper it downloads against a SHA-256 digest written in the script, so an older or altered helper is refused. No VM recreation or data-directory deletion is performed.

## Retro-2000s visual preview

An optional, independent retro-themed RelayWave landing-page preview is now available in [themes/retro-2000](themes/retro-2000). It reproduces the selected blue/silver bevelled sidebar, yellow action buttons, pixel-art sunset and compact dashboard preview without changing the working app or its data.

From **PVE1**, run:

```bash
curl -fsSL https://raw.githubusercontent.com/Notafbihoneypot/RelayWave/main/themes/retro-2000/deploy-to-vm.sh -o /root/relaywave-retro-deploy.sh && bash /root/relaywave-retro-deploy.sh 103
```

Preview at **http://192.168.1.32:8080/retro.html**; original dashboard remains at **http://192.168.1.32:8080/**. This is a test preview, not yet a replacement theme for the real dashboard.

## How downloads are verified

Every script here that downloads another file from this repository checks it against a SHA-256 digest written in the calling script, and refuses to continue on a mismatch. The chain is: `update-vm.sh` and `install.sh` verify `features/install-feature.sh`, which verifies the app files and helper scripts it installs. Blossom is built from one pinned commit, and the Debian image is checked against Debian's published checksum list.

The one-line `curl` commands in this README still fetch the first script from `main` unverified. Read it before running it, or compare `install.sh` with `install.sh.sha256` from a copy of the repository you trust.

To test a branch or commit before it is merged, set `RELAYWAVE_REF`, for example `RELAYWAVE_REF=my-branch bash /root/relaywave-update.sh 103`. The digests must still match the files at that ref.

## Changing the app or the scripts

The app source lives in `bundle/` and is embedded into `install.sh`. After changing anything under `bundle/` or `features/`, or any script that downloads another, run:

    tools/build-installer.sh

It repacks the embedded bundle reproducibly, rewrites every digest, and updates `install.sh.sha256` and the digest quoted above. `tools/build-installer.sh --check` changes nothing and fails if those files are stale. Tests: `(cd bundle/app && npm test)` and `node --test features/feed-claims.test.mjs`.

## Updating a VM installed before the security fixes

Running the upgrade command above on VM 103 now also replaces `server.mjs`, `app.js` and `app.css` with the fixed versions (the previous copies are kept in `/opt/opencast-test/app/before-update/`), lowers the upload ceiling to 512 MB, and generates a new key for the test identity. The old test key was derivable from the source code. Content published under the old test identity stays in the database but is no longer reachable from the "Test identity" button.

## Who can upload media

The Blossom server is closed by default: nobody can upload until you allow their Nostr public key. Inside the VM:

    sudo /opt/opencast-test/scripts/uploaders.sh add npub1...     # or 64-character hex
    sudo /opt/opencast-test/scripts/uploaders.sh remove npub1...
    sudo /opt/opencast-test/scripts/uploaders.sh list
    sudo /opt/opencast-test/scripts/uploaders.sh add-test-identity

`add-test-identity` allows the dashboard's "Test identity". Anyone who can reach the dashboard can sign as that identity, so it reopens uploads to everyone on your LAN; use it for testing only.

Allowed identities can upload audio, images, WebVTT transcripts and JSON chapter files, up to 512 MB per file. Everything else is refused. Reading and downloading media is not restricted, and media uploaded before this change is kept. There is no per-identity storage quota yet; an allowed identity can still fill the disk.

## Claude Code skills

This repository includes project skills for Claude Code in `.claude/skills/`:

- `podcast-decentralised-nostr`: the platform engineer. Podcasting 2.0, Nostr, Blossom, replication and the self-run CDN, with the project's rules (no Cloudflare or Google, no personal data, keys stay with the user, Monero-paid infrastructure). Protocol notes are in its `reference.md`.
- `grill-me`: interviews you about a plan one question at a time until every decision is made.
- `customer-experience`: reviews flows and copy from the point of view of creators and listeners.

Claude Code picks them up automatically in this directory, or you can call one by name, for example `/grill-me`.
