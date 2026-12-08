# Audiobookshelf for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Audiobookshelf](https://www.audiobookshelf.org/) — an
open-source audiobook and podcast server: browse, listen and sync
progress in the web interface — for TerraMaster NAS devices
running TOS 7.0+.

Single container with embedded SQLite. Packaged from the official
Audiobookshelf Docker image on GHCR,
`ghcr.io/advplyr/audiobookshelf:2.38.0` (package version is
2.38.0).

## License

Audiobookshelf is licensed under the **GNU General Public License
v3.0** (see `upstream-LICENSE.txt`). There is no commercial
carve-out in the shipped image.

## First run

Audiobookshelf has **no default password and no pre-created
account**. On first start, open the web interface, initialize the
server and create your root (administrator) account there. Until
the server is initialized, anyone who can reach the port could
initialize it first, so initialize it promptly and keep it on a
trusted LAN. After initialization, additional accounts are
created by the root user only.

Put your audiobooks in the `audiobooks/` subfolder and your
podcasts in the `podcasts/` subfolder of the TOS data folder, then
add libraries pointing at `/audiobooks` and `/podcasts` in the
web interface and scan them. The `config/` subfolder holds the
embedded SQLite database and migrations; `metadata/` holds
covers, logs and backups. Back the whole TOS data folder up with
the rest of the NAS data.

Only the web interface port is published (18127 → 80). Podcast
feeds and mobile-app sync are upstream features of the same port.

## Package contents

The submitted package (`audiobookshelf-fe2131art.tar.gz`,
attached to this repository's Releases) follows the TOS 7
Application Development Guide: `config.ini`,
`audiobookshelf-fe2131art.lang`, `audiobookshelf-fe2131art.svg`
and `docker-compose.yml` at the archive root. Rebuild it
deterministically with:

```bash
python3 build_packages.py
```

## Support

- Audiobookshelf installation documentation:
  https://audiobookshelf.org/docs/documentation/install/docker/
- Audiobookshelf website: https://www.audiobookshelf.org/
