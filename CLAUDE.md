# bap-releases: notes for Claude

The public download page for bap 2 (Brendan's Aion 2 companion). The app's code lives in the private repo
**grasscar/bap**; read its CLAUDE.md first.

- GitHub Pages serves this repo at https://grasscar.github.io/bap-releases/ (`index.html`, `README.md`, `bap.png`,
  the Archivo font, `.nojekyll`).
- The download button points at `releases/latest/download/bap-2.msi` (since 2026.12.19-271, the first release with an
  MSI): always the newest published release.
- Releases (by hand, or through the workflow below): tag = version (e.g. `2026.12.14-201`), title `bap 2 <version>`, assets
  `bap-2-Setup.exe` and `bap-2-Setup.exe.sig` (signed with his key on his PC). The app's updater reads
  `releases/latest` and verifies the signature.
- `.github/workflows/publish.yml` (Brendan said yes to it on 2026-12-14): pushing the signed pairs to the **incoming**
  branch (`bap-2.msi` + `.sig` and/or `bap-2-Setup.exe` + `.sig`, optional `notes.md`) publishes the release; every
  pair there must check out, all the same version.
- Since the MSI switch (antivirus: the NSIS setup scanned 10/69, the MSI 0): releases carry both, the MSI for new
  installs and updates, the setup for older versions' one-click updates. The download button should point at
  `releases/latest/download/bap-2.msi` once the first release with an MSI is out (not before: it would 404). It checks the
  signature against bap's public key (the updater's check), that the tag doesn't exist yet and that the version is
  newer than the latest release, then makes the release: tag = the version in the .sig, title `bap 2 <version>`, both
  files, marked latest. Signing is only ever Brendan's, on his PC. Don't add other workflows that build or publish
  releases unless he says yes to exactly that.
