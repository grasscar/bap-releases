# bap-releases: notes for Claude

The public download page for bap 2 (Brendan's Aion 2 companion). The app's code lives in the private repo
**grasscar/bap**; read its CLAUDE.md first.

- GitHub Pages serves this repo at https://grasscar.github.io/bap-releases/ (`index.html`, `README.md`, `bap.png`,
  the Archivo font, `.nojekyll`).
- The download button points at `releases/latest/download/bap-2-Setup.exe`: always the newest published release.
- Releases are published by Brendan by hand: tag = version (e.g. `2026.12.14-201`), title `bap 2 <version>`, assets
  `bap-2-Setup.exe` and `bap-2-Setup.exe.sig` (signed with his key on his PC). The app's updater reads
  `releases/latest` and verifies the signature.
- Don't add workflows that build or publish releases unless he says yes to exactly that.
