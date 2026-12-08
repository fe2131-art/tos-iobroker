# ioBroker for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[ioBroker](https://www.iobroker.net/) — an open-source smart home
and IoT automation platform: connect devices and services from
different manufacturers through adapters and build automations in
the admin web UI — for TerraMaster NAS devices running TOS 7.0+.

Single container. Packaged from the official ioBroker Docker image
on Docker Hub, `buanet/iobroker:v12.0.0-build.20261201.120701`
(the v12.0.0 release line is rebuilt under the same version, so the
exact build tag is pinned; package version is 12.0.0).

## License

ioBroker is **MIT licensed** (see `upstream-LICENSE.txt`, the
`LICENSE.md` of the official Docker image repository at the
v12.0.0 tag). The ioBroker core is also MIT. No enterprise/premium
carve-out.

## First run

ioBroker has **no default password and no pre-created account, and
the admin interface has no login enabled by default** (upstream
default). Anyone who can reach the port can administer ioBroker
until you enable authentication in the admin settings, so keep the
app on your local network and enable authentication. All data (the
whole installation including adapters and databases) is stored in
the TOS data folder — back it up with the rest of the NAS data.

Only the admin UI port is published. Adapters that need their own
ports, multicast/broadcast discovery or host networking are not
pre-wired. First start restores the bundled initial installation
into the empty data folder and initializes it, so allow a few
minutes before the admin UI answers.

## Package contents

The submitted package (`iobroker-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `iobroker-fe2131art.lang` | Multilingual listing text (26 languages) |
| `iobroker-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`buanet/iobroker:v12.0.0-build.20261201.120701`
(multi-architecture: `linux/amd64` + `linux/arm64`), pinned to a
fixed build tag. Only the admin UI port is published
(18121 → 8081). The compose repeats the image's own healthcheck
probe (`/opt/scripts/healthcheck.sh`).

## Rebuilding

`build_packages.py` rebuilds the submitted package deterministically
from `src/iobroker/` — rebuilding the same sources reproduces the
same sha256 for both archives:

```sh
python3 build_packages.py
```

Submitted digests:

- x86_64: `4ec2b120f6a8d793bde59d5cdc7fdf1e3dd1fb7149a29437fb41cf47b7d8f386`
- aarch64: `c14d9ba365a6c14e73a553afc95a5396600cd482cb1251de23929ace56bd8336`
