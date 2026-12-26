# Cutroom — repository & reorganisation log

Last updated: 2026-12-27

## Layout
- `D:\CUTROOM FULL\` — the full Cutroom app (private repo: cutroom-full)
- `D:\CUTROOM SHAREABLE\` — the limited demo (private repo: cutroom-shareable); the installer to share lives in `dist\`
- `D:\Cutroom - private (never share)\` — client footage, Videos, library backup. NOT in git, never pushed.

## Reorganisation (2026-12-27)
Moved out of the old "Convert Ian's Moodboard to Windows" folder:
- app source `moodboard-win` -> `D:\CUTROOM FULL`
- demo `cutroom-demo` -> `D:\CUTROOM SHAREABLE`
- client footage, Videos (Chris Mirable SF, Fareed Abedini ADS), library data backup -> private folder
- brand/design assets + misc notes -> `CUTROOM FULL\brand` and `CUTROOM FULL\misc`

Deleted permanently to free space:
- 30 old version-backup folders (moodboard-win-backup-1.5.5 ... 3.5.0)
- Moodboard-1.3.0-mac.dmg
- 9.3 GB of old installers (moodboard-win\dist, builds 3.2.0-3.5.5)
Rebuild any installer anytime with:  npm install  then  npm run dist

## What GitHub gets / does NOT get
Pushed: source code, README, brand/misc, this log.
Never pushed (.gitignore): node_modules/, dist/ (installers), OWNERSHIP-PROOF.txt, verify-ownership.mjs.

## Ownership mark
Each app carries a hidden, encrypted ownership mark (your name + a private serial) in package.json "buildId"
and the tails of icons/icon-256.png and icon-512.png. The secret serial + proof live ONLY in OWNERSHIP-PROOF.txt
(local, gitignored). To prove a build is yours:  node verify-ownership.mjs "<buildId token>" "<your serial>"
