# RSS-Bridge for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[RSS-Bridge](https://github.com/RSS-Bridge/rss-bridge)
— generates RSS and Atom feeds for websites that do
not offer one — for TerraMaster NAS devices running
TOS 7.0+.

Single container, no external database: your
`config.ini.php`, whitelist and custom bridges stay
in the app data folder. Packaged from the official
RSS-Bridge container image,
`rssbridge/rss-bridge:2026-09-30` (amd64 + arm64).

## License

RSS-Bridge is released under the **Unlicense**
(public domain); see `upstream-LICENSE.txt`.

## First run

There is no login by default: anyone who can reach
the port can use every bridge. RSS-Bridge fetches
target sites over the internet, and bridges can
break when sites change. The connection is plain
HTTP: use it only on a trusted LAN and never expose
it to the internet. The first download is about
97 MB.

## Package contents

The submitted package
(`rss-bridge-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `rss-bridge-fe2131art.lang`
and `rss-bridge-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
release assets.
