# Kria Updates

This repository is the intended public distribution point for verified
updates to Kria Remote Control and the Kria board application platform.

**Desktop preview:** [Kria Remote Control 1.0.2](https://github.com/ZQ200630/kria-updates/releases/tag/desktop-stable)
includes Linux, Windows, and macOS installers plus signed online and offline
updates from the 1.0.0 preview. The `desktop-stable` tag is the update address
embedded in 1.0.0; this release is still explicitly a preview. Linux 1.0.0
clients successfully installed 1.0.2 through both the online and local-file UI
on disposable AppImages. Native Windows and macOS operation and platform code
signing remain unverified.

**Linux compatibility:** the 1.0.0 and 1.0.1 Linux builds do not start on Ubuntu
22.04 because they were built against a newer glibc. The 1.0.2 CI AppImage was
successfully started on Ubuntu 22.04; use 1.0.2 on that system.

**Board updates:** [App Manager 1.0.1](https://github.com/ZQ200630/kria-updates/releases/tag/board-manager-v1.0.1)
and [FMC01-BASIC / FMC01-PAM 1.0.1](https://github.com/ZQ200630/kria-updates/releases/tag/board-apps-v1.0.1)
have been signed and installed on the test board. Consult each release for its
exact compatibility and validation limits.

Future releases can include platform-specific desktop updates and compatible
board App Manager or managed App packages. Each release must
state its version, supported target and compatibility. Consumers must verify
trusted release signatures and the artifact contents before installation.

This repository must never contain private signing keys, device credentials,
user databases or board-specific secrets. The software source repositories
remain separate from this release distribution repository.
