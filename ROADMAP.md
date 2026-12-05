# KACE Studio — Roadmap

🌐 [English](ROADMAP.md) · [Español](docs/es/ROADMAP.md) · [Português](docs/pt/ROADMAP.md)

Priorities for this source tree, not release dates or a claim of completed qualification. Release documents remain authoritative for gates; this roadmap does not change versions, hashes, firmware targets or pins.

## 📍 Available in source

Guided imaging, first-boot provisioning, discovery, SSH/SFTP, bootstrap progress and KACE checkpoint recovery exist. Python remains authoritative; the frontend must preserve validation, operation identities and terminal outcomes.

Source remediation now adds explicit remote discovery of configuration operations after reopening, identity-bound SFTP publication, bounded Moonraker requests and reviewed normal power-off with a separate Klipper emergency-stop action. Reconnection never resumes automatically; emergency stop is not electrical isolation. EN/ES/PT persistent-IP authorization is aligned.

The bench package at `05c2118` passed source tests, packaged WebView2 startup and independent Windows reproduction. Test first boot and physical power behavior on the bench. [Bench artifact and checksum](README.md) · [CI results](https://github.com/3D-uy/KACE-studio/actions/runs/45675094914)

## 🧭 Priorities

Crowsnest help now states that an unchecked option preserves an existing installation. Verify that explanation in EN/ES/PT and native WebView2, and exercise both a clean image and one with Crowsnest already present during controlled first-boot qualification; this source change does not qualify a package.

| Priority | Required result | Reference |
| --- | --- | --- |
| 1 · Interface validation | Verify Imager selectors/icons, keyboard and focus, credentials, persistent SFTP and recovery states in source and native WebView2. | [Development](docs/DEVELOPMENT.md) |
| 2 · Source and package evidence | Repeat the OS/Python matrix, bootstrap, packaged resources and WebView2 checks on the integration commit. | [Release checklist](RELEASE_CHECKLIST.md) |
| 3 · Controlled qualification | Exercise real target identity, elevation, readback, eject, first boot, SSH/SFTP and KACE completion under operator control. | [Provisioning](docs/IMAGE_PROVISIONING.md) |
| 4 · Distribution and maintenance | For a public release, obtain distribution approval and retain the exact-main executable, SHA-256, release manifest and independent Windows rebuild attestation. Follow the signing policy for that release. | [Release checklist](RELEASE_CHECKLIST.md) |

## Scope boundaries

Linux test coverage is not Linux desktop/writer support. New firmware targets and printer safety decisions belong to KACE. Additional platforms or workflows require separate scope and validation.

[Back to README](README.md)

Official resume and configuration launch actions now refuse to import or run KACE during a runtime update or while its transaction journal remains unresolved. After an interrupted update, complete recovery with the verified installer before resuming. This source guard does not qualify the historical executable.
