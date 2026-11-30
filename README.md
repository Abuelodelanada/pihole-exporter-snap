# pihole-exporter snap

Unofficial [snap](https://snapcraft.io) packaging of
[eko/pihole-exporter](https://github.com/eko/pihole-exporter), a Go binary that
exposes the metrics of one or more [Pi-hole](https://pi-hole.net) v6 instances
in Prometheus format.

This repository contains only the packaging recipe:

```text
snap/
└── snapcraft.yaml
```

The exporter code lives upstream; this repo only defines how it is built and
packaged. For exporter issues, use the upstream issue tracker; for packaging
issues, use this repo's.

## What the snap provides

- The upstream `pihole-exporter` binary, unmodified and with no wrappers: CLI
  options and environment variables are passed straight to the binary, as
  documented in the [upstream README](https://github.com/eko/pihole-exporter/#available-cli-options).
- An optional systemd service (`pihole-exporter.daemon`) for always-on
  scraping, **disabled by default**: installing the snap starts nothing and
  does not take port 9617.
- Packages for **amd64**, **arm64**, **armhf**, **ppc64el**, **s390x** and
  **riscv64** — the same platforms as the Pi-hole snap — cross-compiled
  natively by Go (no emulation).

| Attribute     | Value                                              |
| ------------- | -------------------------------------------------- |
| Base          | `core24` (Ubuntu 24.04 LTS)                        |
| Confinement   | `strict`                                           |
| Interfaces    | `network`, `network-bind`                          |
| Version       | derived from the upstream tag (`source-tag`)       |
| Build         | `CGO_ENABLED=0`, `-trimpath`, `-ldflags="-s -w -X main.version=…"` |

## Building

Requirements: [snapcraft](https://snapcraft.io/docs/install-snapcraft) and
LXD (snapcraft builds inside a managed environment):

```bash
sudo snap install snapcraft --classic
sudo snap install lxd && sudo lxd init
```

From the root of this repo:

```bash
snapcraft pack --use-lxd
```

On an amd64 host this produces all six packages:

```text
pihole-exporter_1.4.0_amd64.snap
pihole-exporter_1.4.0_arm64.snap
pihole-exporter_1.4.0_armhf.snap
pihole-exporter_1.4.0_ppc64el.snap
pihole-exporter_1.4.0_s390x.snap
pihole-exporter_1.4.0_riscv64.snap
```

For a single architecture:

```bash
snapcraft pack --use-lxd --build-for arm64
```

Both the snap version and the version baked into the binary are derived
automatically from the upstream tag (`source-tag: v1.4.0` in
`snap/snapcraft.yaml`): to track a new release, just update that line. The
build toolchain is the official `go/1.27/stable` snap (upstream builds with
Go 1.27).

## Installing

```bash
sudo snap install --dangerous pihole-exporter_1.4.0_amd64.snap
```

Nothing runs on install: the binary becomes available like any other system
command.

```console
$ pihole-exporter -version
pihole-exporter 1.4.0
```

## CLI usage

The `pihole-exporter` command is the upstream binary, so the
[Available CLI options](https://github.com/eko/pihole-exporter/#available-cli-options)
documentation applies as-is:

```bash
pihole-exporter -pihole_hostname 192.168.1.10 -pihole_password azerty

# several Pi-hole instances from a single exporter
pihole-exporter -pihole_hostname 192.168.1.10,192.168.1.11 -pihole_port 8080,8081

# equivalent environment variables
PIHOLE_HOSTNAME=192.168.1.10 PIHOLE_PASSWORD=azerty pihole-exporter

pihole-exporter -healthcheck   # checks an exporter running on :9617
```

When run manually, the exporter serves metrics on
`http://localhost:9617/metrics` and exits on `Ctrl+C`, leaving nothing
running behind.

> **Strict confinement note:** the process can only read host paths under its
> own data directories (`/var/snap/pihole-exporter/...`). If you use
> `PIHOLE_PASSWORD_FILE`, point it there.

## Optional daemon service

For always-on scraping there is the `pihole-exporter.daemon` service,
disabled by default:

```bash
sudo snap start pihole-exporter.daemon     # enable and start
sudo snap stop  pihole-exporter.daemon     # stop and free port 9617
snap services pihole-exporter
```

It is configured with the same environment variables as the binary, via a
systemd drop-in (the file is read by systemd outside the sandbox, so it can
live anywhere on the host):

```bash
sudo systemctl edit snap.pihole-exporter.daemon
```

```ini
[Service]
Environment=PIHOLE_HOSTNAME=192.168.1.10
Environment=PIHOLE_PASSWORD=azerty
```

```bash
sudo systemctl restart snap.pihole-exporter.daemon
```

Stop the daemon (`snap stop`) before running another manual instance on the
same port.

## Prometheus scrape

```yaml
scrape_configs:
  - job_name: "pihole"
    static_configs:
      - targets: ["localhost:9617"]
```

Ready-made Grafana dashboards are listed in the
[upstream README](https://github.com/eko/pihole-exporter/).

## Publishing to the Snap Store (optional)

To publish to the [Snap Store](https://snapcraft.io/store) instead of
installing with `--dangerous`:

```bash
snapcraft login
snapcraft register pihole-exporter
snapcraft upload --release=stable pihole-exporter_1.4.0_amd64.snap
```

If the name `pihole-exporter` is already registered in the store, package
under a different name (`name:` in `snapcraft.yaml`).

## License

The exporter belongs to eko/pihole-exporter and is distributed under the MIT
license. This repository contains only the snap packaging recipe.
