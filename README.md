# Kria Updates

This repository is the intended public distribution point for verified
updates to Kria Remote Control and the Kria board application platform.

**Status: desktop preview installers are available.** Download
[Kria Remote Control 1.0.0 Preview 1](https://github.com/ZQ200630/kria-updates/releases/tag/desktop-v1.0.0-preview.1).
The preview includes Linux, Windows, and macOS installers, but native Windows
and macOS operation and platform code signing remain unverified. Online and
offline update distribution is still being validated; the preview does not
yet have a production update feed.

Future releases can include platform-specific desktop updates and compatible
board App Manager or managed App packages. Each release must
state its version, supported target and compatibility. Consumers must verify
trusted release signatures and the artifact contents before installation.

This repository must never contain private signing keys, device credentials,
user databases or board-specific secrets. The software source repositories
remain separate from this release distribution repository.
