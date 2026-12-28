# Tether Relay

Public Linux downloads for hosting your own Tether Internet Access relay. Download a release for **x86_64** or **ARM64 (aarch64)** from [Releases](https://github.com/witts-and-stratts/tether-relay/releases).

The relay helps your Mac and phone find each other and forwards their encrypted connection when a direct connection is unavailable. Screen, input, audio, clipboard and file contents remain encrypted between your devices. This repository distributes relay binaries and installation tools; the Tether apps are distributed separately.

## Requirements

- Linux with systemd and glibc 2.36 or newer, such as Debian 12 or Ubuntu 24.04.
- A domain pointing to your server and a publicly trusted TLS certificate for it.
- Inbound TCP and UDP access on your chosen port (443 by default).
- Root access for installation. No Apple developer membership is needed for the relay.

## Install

Download the matching `.tar.gz` archive and `.sha256` file from the release. On your server, verify and extract them:

```sh
sha256sum -c tether-relay-linux-x86_64.tar.gz.sha256
tar -xzf tether-relay-linux-x86_64.tar.gz
cd tether-relay-linux-x86_64
sudo ./install.sh /path/to/fullchain.pem /path/to/privkey.pem 443
```

For ARM64, substitute `aarch64` for `x86_64` in all filenames and directory names.

The installer creates the service account, installs the relay and systemd unit, copies your TLS certificate and key, generates an enrollment key, and starts `tether-relay.service`. Existing enrollment settings and the port are preserved on upgrades. Check the service with:

```sh
sudo systemctl status tether-relay.service
sudo journalctl -u tether-relay.service -n 50 --no-pager
```

On the Mac, open Tether Companion → Internet Access → **Use your own server**. Enter your domain, port, and the `TETHER_RELAY_ACCESS_KEY` value from `/etc/tether-relay/environment`, which is readable only by root. Keep this key private. Enable Internet Access and Sharing, then connect your phone locally once or scan a new pairing code so it learns the relay settings.

## Certificate renewal and upgrades

Arrange certificate renewal with your certificate provider. After renewal, update `/etc/tether-relay/tls/fullchain.pem` and `/etc/tether-relay/tls/privkey.pem`, preserving root ownership, group `tether-relay`, and mode `0640`, then restart `tether-relay.service`. The included renewal hook is an optional helper; review it before configuring it for your certificate manager.

To upgrade, download and verify a new matching release, extract it, and rerun its installer with your current TLS files. The existing enrollment key and environment configuration remain intact. Firewall and DNS configuration are managed separately.

## Privacy and capacity

The relay can observe client IP addresses, connection timing, routing identifiers and traffic volume. It cannot decrypt the remote desktop session. TLS protects enrollment and directory credentials. The service is intended for small deployments, with bounded connections, sessions and bandwidth; server bandwidth costs belong to the operator.
