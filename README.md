# MISAKURA SOFTWARE - Auto-Update Channel

Same mechanism as `trinity-updates`, but dedicated to the MISAKURA loader.

- `version.txt` on `main` contains the latest available version string.
- A release tagged `vX.Y.Z` contains the `Misakura-Loader.exe` binary the loader downloads.

## Discord bot publish flow

To publish a new version the bot must, in order:

1. Upload the new `Misakura-Loader.exe` as an asset of a release tagged `vX.Y.Z`.
2. Write that same `X.Y.Z` string (with a trailing newline) into `version.txt` on `main`.
3. Announce the version in the Discord channel.

GitHub exposes a `sha256:<hex>` digest for each release asset; the loader verifies it when present.

The loader never contains a Discord token. It only reads `version.txt` and the release asset over HTTPS.
