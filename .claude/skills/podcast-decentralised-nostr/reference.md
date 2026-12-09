# Protocol reference

Checked against the sources below in December 2026. Specs change: re-check the source before depending on an exact value, and update this file when something has moved.

## Podcasting 2.0 namespace

Source: https://github.com/Podcastindex-org/podcast-namespace (README and `docs/tags/`).

- **Namespace URI:** `https://podcastindex.org/namespace/1.0`, prefix `podcast`.
- **Formalized tags by phase:**
  - Phase 1: `locked`, `transcript`, `funding`, `chapters`, `soundbite`
  - Phase 2: `person`, `location`, `season`, `episode`
  - Phase 3: `trailer`, `license`, `alternateEnclosure` (with `source` and `integrity`), `guid`
  - Phase 4: `medium`, `liveItem`; `images` is deprecated
  - Phase 5: `socialInteract`, `block`
  - Phase 6: `txt`, `remoteItem`, `podroll`, `updateFrequency`, `podping`, `valueTimeSplit`
  - Phase 7: `publisher`, `chat`
  - Phase 8 is open (`image`)
  - `value`, `valueRecipient` and `contentLink` are in the spec index without a phase.

Tags RelayWave relies on:

| Tag | What matters |
| --- | --- |
| `podcast:guid` | UUIDv5 of the feed URL with the scheme and trailing slashes removed, namespace UUID `ead4c236-bf58-58c6-a2c6-a6b28d128cb6`. Assigned once; it does not change when the feed URL changes. Key ownership claims on it. |
| `podcast:txt` | Free text modelled on DNS TXT. `purpose` up to 128 characters, value up to 4000. `purpose="verify"` carries an ownership code from a third-party platform. |
| `podcast:locked` | `yes` means other platforms must refuse to import the feed. Optional `owner` attribute is an email; RelayWave does not use it. |
| `podcast:alternateEnclosure` | Required `type`; one or more `podcast:source` children with a `uri`; optional single `podcast:integrity` with `type` of `sri` (preferred) or `pgp-signature` and a `value`. Use it to list Blossom mirrors. |
| `podcast:value` | Required `type` (for example `lightning`) and `method` (for example `keysend`). The page gives examples, not an enumerated list. |
| `podcast:socialInteract` | Required `protocol`. Allowed values are in the repo's `socialprotocols.txt`; check it before emitting `nostr`. |

Moving a feed between hosts: the old host answers with HTTP 301 to the new feed, and the new feed carries `itunes:new-feed-url` pointing at itself. Keep both for at least four weeks (Apple's guidance), longer when possible.

## Nostr

Source: https://github.com/nostr-protocol/nips (README).

| NIP | Title | Notes for RelayWave |
| --- | --- | --- |
| 01 | Basic protocol flow | Event id and signature rules |
| 05 | DNS-based identifiers | Optional human-readable names |
| 06 | Key derivation from mnemonic | **Marked unrecommended: "prefer a single nsec".** Don't build onboarding on seed phrases |
| 07 | `window.nostr` | Browser extension signer, supported today |
| 09 | Event deletion request | Deletes are requests; relays may ignore them |
| 11 | Relay information document | |
| 19 | bech32 entities | `npub`, `nsec`, `naddr`, `ncryptsec` encodings |
| 23 | Long-form content | Kind 30023, used for articles |
| 42 | Client authentication to relays | Needed to restrict who may write to our relay |
| 44 | Encrypted payloads (versioned) | |
| 46 | Nostr remote signing | Bunker signers; should be added |
| 49 | Private key encryption (`ncryptsec`) | The backup format to offer new users |
| 51 | Lists | Kind 10054 favourite podcasts, 10064 authored podcasts |
| 55 | Android signer application | Supported today |
| 57 | Lightning zaps | |
| 65 | Relay list metadata | Kind 10002 |
| 73 | External content IDs | Links Nostr posts to `podcast:guid` and episode GUIDs (Fountain uses this) |
| 89 | Recommended application handlers | |
| 94 | File metadata | Kind 1063 |
| 96 | HTTP file storage | **Marked unrecommended: replaced by Blossom** |
| 98 | HTTP auth | Kind 27235; every RelayWave API write |
| B7 | Blossom | |
| F4 | Podcasts | Kind 54 podcast episode, kind 10154 podcast metadata |

Event kinds in use or worth knowing: 54 podcast episode (NIP-F4), 10154 podcast metadata (NIP-F4), 10054 and 10064 podcast lists (NIP-51), 30023 long-form, 1063 file metadata, 10002 relay list, 10063 Blossom server list, 24242 Blossom authorization, 27235 HTTP auth.

The app's episode events already use kind 54. Read NIP-F4 itself before changing their tags, so they stay interoperable.

## Blossom

Source: https://github.com/hzrd149/blossom (README and `buds/`). The server RelayWave builds is https://github.com/hzrd149/blossom-server at the commit pinned in `bundle/install-in-vm.sh`.

| BUD | Title | Endpoint or kind |
| --- | --- | --- |
| 01 | Server requirements and blob retrieval | `GET` / `HEAD /<sha256>[.ext]` |
| 02 | Blob upload and management | `PUT /upload` |
| 03 | User server list | Kind 10063; first server is primary |
| 04 | Mirroring blobs | `PUT /mirror` |
| 05 | Media optimization | `HEAD` / `PUT /media` |
| 06 | Upload requirements | `HEAD /upload` |
| 07 | Payment required | |
| 08 | Nostr file metadata tags | |
| 09 | Blob report | `PUT /report` |
| 10 | Blossom URI schema | |
| 11 | Nostr authorization | Kind 24242 |
| 12 | Blob management endpoints | `GET /list/<pubkey>` (not recommended), `DELETE /<sha256>` |

Clients that can't fetch a blob from one server should look up the owner's kind 10063 list and try the same hash elsewhere, verifying the hash on download.

blossom-server specifics used in this repo: `storage.rules` doubles as the upload allowlist; with `upload.requirePubkeyInRule: true` only rules that list the uploader's pubkey can match; the prune job deletes blobs that go unaccessed for a rule's `expiration`, which is why RelayWave's rules use `100 years`.
