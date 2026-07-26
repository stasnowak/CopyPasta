# Research: Copying and Syncing Folders over WiFi

This document surveys the landscape of copying and synchronizing folders between
devices over a local WiFi network. It covers (1) existing tools we can learn from
or recommend, (2) the underlying protocols and techniques, and (3) libraries and
building blocks CopyPasta could use if we build folder transfer/sync ourselves.

---

## 1. Existing tools (prior art)

### Continuous two-way sync

| Tool | Model | Platforms | Notes |
|---|---|---|---|
| **Syncthing** | P2P, continuous, bidirectional | Win/mac/Linux/Android | Open source (MPL). Devices on the same WiFi sync directly; data never leaves the LAN. Uses its own Block Exchange Protocol over TLS, local discovery via UDP broadcast + global relays as fallback. The gold standard for LAN folder sync. |
| **Resilio Sync** | P2P (BitTorrent-based) | All major | Proprietary. Parallelizes chunk transfers aggressively, so it can outperform Syncthing on large data sets. |
| **Nextcloud** | Hub-and-spoke (self-hosted server) | All major | Folder sync via a central server you run yourself. Heavier, but adds sharing, versioning, and web access. |

### One-shot copy / mirror

| Tool | Model | Notes |
|---|---|---|
| **rsync** | CLI, one-way delta copy over SSH | The classic. Its delta algorithm (rolling checksum + strong hash) only transfers changed blocks. `rsync -avz user@host:src/ dst/` over WiFi just works. No discovery, no GUI. |
| **rclone** | CLI, sync engine | Supports 40+ backends including SFTP, SMB, WebDAV, and plain local-over-network. `rclone sync` / `bisync` for one-way or two-way. |
| **FreeFileSync** | GUI, compare-then-sync | Open source, popular for scheduled mirror jobs against network shares. |

### Ad-hoc "AirDrop-style" LAN transfer

| Tool | Discovery | Transport | Notes |
|---|---|---|---|
| **LocalSend** | Multicast/UDP announce | HTTPS with self-signed certs on the LAN | Open source AirDrop alternative; best-in-class cross-platform (incl. iOS/Android). Sends files and folders, no internet or server needed. |
| **Warpinator** | mDNS | gRPC over LAN | Linux Mint's tool; great on Linux, weaker elsewhere. Auto-accept and drag-and-drop folder sharing. |
| **croc** | Relay rendezvous (works on LAN too) | Encrypted P2P, PAKE-secured | CLI. Code-phrase pairing (SPAKE2), end-to-end encryption, resumable transfers, folder support. |
| **KDE Connect / GSConnect** | mDNS | TLS over LAN | Device pairing + file/clipboard sharing between desktop and phone — closest in spirit to CopyPasta's clipboard angle. |

### Plain network filesystems

Mounting a share and copying with the OS file manager is still the zero-install
baseline: **SMB** (native on Windows/macOS, Samba on Linux), **NFS** (Unix),
**WebDAV** (HTTP-based, easy to embed a server for), **SFTP** (anything with SSH).
Good for manual copies; poor for continuous sync (no change notification,
fragile over flaky WiFi).

---

## 2. Protocols and techniques

Building folder copy/sync over WiFi decomposes into five problems:

### 2.1 Peer discovery
- **mDNS / DNS-SD (Bonjour/Avahi)** — the standard for LAN service discovery;
  what Warpinator, KDE Connect, and AirDrop-alikes use. Well-supported libraries
  everywhere. Caveat: some routers/APs block multicast (AP/client isolation).
- **UDP broadcast/multicast announce** — Syncthing and LocalSend roll their own
  periodic announcement packets; simpler than full mDNS and easier to debug.
- **Manual fallback** — enter IP:port or scan a QR code. Always needed because
  guest/corporate WiFi frequently filters multicast.

### 2.2 Pairing and security
Even "LAN-only" traffic should be encrypted — WiFi is a shared medium.
- **TLS with per-device self-signed certificates**, trust-on-first-use with
  fingerprint/PIN confirmation (Syncthing's device IDs, KDE Connect pairing).
- **PAKE (e.g., SPAKE2)** — a short human-readable code phrase bootstraps a
  strong shared key (croc, magic-wormhole). Great UX for one-shot transfers.
- **QR-code pairing** — encode endpoint + key in a QR code (LocalSend, many
  phone apps).

### 2.3 Transport
- **HTTP(S)** — simplest to implement and debug; LocalSend proves it's enough.
  Folder = walk the tree, stream files with ranged requests for resume.
- **QUIC** — better than TCP on lossy WiFi (no head-of-line blocking, fast
  reconnect on IP change). Rust's `iroh` and `quinn` make this accessible.
- **WebRTC data channels** — if a browser peer must participate.
- **SSH/SFTP** — free auth + encryption if peers already run sshd; rsync rides it.
- **Parallel chunking (BitTorrent-style)** — split files into blocks and fetch
  concurrently, possibly from multiple peers (Resilio, Syncthing's block model).

### 2.4 Efficient sync (don't recopy everything)
- **rsync delta algorithm** — rolling weak checksum + strong hash per block;
  only changed blocks cross the network. Library implementations: `librsync`,
  Rust `fast_rsync`.
- **Content-defined chunking (FastCDC)** — chunk boundaries derived from
  content, so insertions don't shift every subsequent block. Used by modern
  backup tools (restic, borg).
- **File watching for continuous sync** — inotify (Linux), FSEvents (macOS),
  ReadDirectoryChangesW (Windows); cross-platform wrappers exist (`notify` in
  Rust, `watchdog` in Python, `fsnotify` in Go). Debounce events; fall back to
  periodic rescans.
- **Fast hashing** — BLAKE3 or xxHash for change detection and integrity.
- **Conflict resolution** (bidirectional sync only) — version vectors per file
  (Syncthing's approach); on concurrent edits keep both copies with a suffix
  rather than silently losing data.

### 2.5 Platform-native radios (beyond infrastructure WiFi)
- **Wi-Fi Direct / Wi-Fi Aware** (Android, Windows) — device-to-device without a
  router.
- **Apple Multipeer Connectivity** — peer WiFi/Bluetooth mesh on iOS/macOS.
- **Google Nearby Share / Quick Share, Windows Nearby Sharing** — OS-level, not
  embeddable cross-platform.
These give router-less transfer but lock you into per-platform APIs; most
cross-platform tools (LocalSend, Syncthing) skip them and require a shared LAN.

---

## 3. Libraries / building blocks

| Need | Options |
|---|---|
| mDNS/DNS-SD | `mdns-sd` / `libmdns` (Rust), `python-zeroconf`, `hashicorp/mdns` (Go), `multicast_dns` (Dart/Flutter), Avahi/Bonjour bindings |
| Encrypted P2P transport | `iroh` (Rust, QUIC + hole punching, LAN-first), `libp2p` (Go/Rust/JS), croc's `github.com/schollz/croc` internals, `magic-wormhole` (Python) |
| Delta transfer | `librsync` (C, bindings everywhere), `fast_rsync` (Rust), `rclone` as a Go library |
| File watching | `notify` (Rust), `fsnotify` (Go), `watchdog` (Python), `chokidar` (Node) |
| Hashing/chunking | `blake3`, `xxhash`, `fastcdc` implementations in Rust/Go/Python |
| Embeddable full sync engine | Syncthing itself is Go and can be embedded or driven via its REST API |

---

## 4. Recommendations for CopyPasta

Depending on which direction the project takes:

1. **Ad-hoc folder *copy* between two devices (AirDrop-style)** — follow
   LocalSend's architecture: UDP multicast announce + HTTPS server on each
   peer with self-signed certs and PIN/QR trust. Simple, debuggable, proven
   cross-platform. This is the lowest-effort path to something useful.

2. **Continuous folder *sync*** — don't reinvent Syncthing. Either integrate
   with it (drive the Syncthing REST API / embed the Go engine) or, if building
   natively, adopt its shape: block-based index exchange, version vectors, TLS
   with device IDs, local UDP discovery.

3. **One-shot CLI-style transfers** — a croc/wormhole-style PAKE code phrase is
   the best pairing UX ever shipped for this; `iroh` or libp2p gives the
   transport for free.

4. **Whatever the path**: always provide a manual IP:port fallback (multicast is
   blocked on lots of WiFi), encrypt on the LAN, support resume (ranged
   requests or chunk bitmap), and use delta transfer only when files are large
   and mutated in place — for typical photo/document folders, whole-file copy
   with a hash check is simpler and nearly as fast.

---

## Sources

- [Fastio — Best Syncthing Alternatives (2026)](https://fast.io/resources/syncthing-alternative/)
- [Slashdot — Top Syncthing Alternatives in 2026](https://slashdot.org/software/p/Syncthing/alternatives)
- [Slashdot — Top rsync Alternatives in 2026](https://slashdot.org/software/p/rsync/alternatives)
- [LinuxAdictos — LocalSend vs Warpinator: a real-world LAN comparison](https://en.linuxadictos.com/LocalSend-vs-Warpinator:-A-Real-World-Local-Area-Network-Comparison.html)
- [SourceTrail — LocalSend vs Warpinator guide](https://www.sourcetrail.com/software/localsend-vs-warpinator-choosing-the-best-tool-for-local-network-file-transfers/)
- [DEV — LocalSend: The Best Open-Source AirDrop Alternative](https://dev.to/onsen/localsend-the-best-open-source-airdrop-alternative-1b99)
- [AlternativeTo — Open Source LocalSend Alternatives](https://alternativeto.net/software/localsend/?license=opensource)
