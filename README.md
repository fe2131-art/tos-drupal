# Drupal for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Drupal](https://www.drupal.org/) — a content
management system — for TerraMaster NAS devices
running TOS 7.0+.

Single container with no external database:
choose SQLite in the installer (the default
database file). Settings, uploads and the SQLite
database stay in the app data folder. SQLite
suits small sites; extra modules and themes
cannot be added. No fixed credential is
packaged: open it immediately after installing
and run the installer to create the
administrator, because the first visitor could
claim the setup. Packaged from the official
Docker Hub image, `drupal:11.4.0-apache`
(amd64 + arm64).

## License

Drupal is released under the
**GPL-2.0-or-later** license; see
`upstream-LICENSE.txt`.

## First run

WARNING: the web interface is plain HTTP, so use
it only on a trusted LAN and never expose it to
the internet. The first download is about 217 MB.

## Package contents

The submitted package
(`drupal-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `drupal-fe2131art.lang`
and `drupal-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
