# wyoming-piper for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for wyoming-piper 2.5.5,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/rhasspy/wyoming-piper
Help / documentation: https://github.com/rhasspy/wyoming-piper
Source repository: https://github.com/fe2131-art/tos-wyoming-piper
Publisher: fe2131-art

## Package contents

The submitted package (`wyoming-piper-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `wyoming-piper-fe2131art.lang`, `wyoming-piper-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-wyoming-piper#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-wyoming-piper (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: on first start the default voice en_US-ljspeech-medium (LJ Speech dataset, public domain per its model card, about 63 MB) is downloaded from huggingface.co/rhasspy/piper-voices, and any other catalog voice a client requests is downloaded from the same place on first use; each voice model has its own dataset licence (see its MODEL_CARD there, some voices are research-only), so check it before use. Only the voice name and NAS source IP are sent; synthesized text stays on the NAS. No analytics or telemetry. No fixed default credentials and no authentication: the Wyoming protocol has none, so anyone who can reach the port can request synthesis and trigger voice downloads. Unencrypted protocol, trusted LAN only, never expose it to the internet; the optional web UI is not enabled. Root-start exemption: the wrapper must start as root to chown the data folder, then drops to nobody 65534:65534 via setpriv (root fallback only if the drop is impossible); the official image has no unprivileged user

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: on first start the default voice en_US-ljspeech-medium (LJ Speech dataset, public domain per its model card, about 63 MB) is downloaded from huggingface.co/rhasspy/piper-voices, and any other catalog voice a client requests is downloaded from the same place on first use; each voice model has its own dataset licence (see its MODEL_CARD there, some voices are research-only), so check it before use. Only the voice name and NAS source IP are sent; synthesized text stays on the NAS. No analytics or telemetry. No fixed default credentials and no authentication: the Wyoming protocol has none, so anyone who can reach the port can request synthesis and trigger voice downloads. Unencrypted protocol, trusted LAN only, never expose it to the internet; the optional web UI is not enabled.
