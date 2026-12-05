# JUJU Clean Master — downloads (beta)

Burned-in subtitle removal for finished commercials, on your Mac. Drop the subtitled master, choose the shots, press Go: JUJU Clean Master recovers every pixel it can from the picture itself, invents only what no frame ever showed, and hands back a clean ProRes master with a delivery report that says, shot by shot, how well it thinks it did.

**[Download the latest version](https://github.com/mikeparsonstv-rgb/JUJU-Clean-Master/releases/latest)**. Open the downloaded `.dmg`, then drag JUJU Clean Master to Applications.

## Requirements

- An Apple silicon Mac with macOS 26 or later.
- About 2 GB of free disk space for the on-device engine, and three times the master's size free beside it for each run.
- [Homebrew](https://brew.sh). The engine uses ffmpeg and Python, and the setup installs them through Homebrew if they aren't there yet.

## First launch: setting up the engine

JUJU Clean Master works entirely on your Mac. Open the right column and click **Install Engine**, then **Install STTN and ProPainter**. The engine is built from its original sources: a private Python with its packages, and Video Subtitle Remover (Apache-2.0) at a pinned commit with its fill networks. No weights are kept in this repository.

## Licences

The video model used on moving shots, ProPainter, is published under the S-Lab License 1.0 for non-commercial use. Check its terms before commercial use.

## Privacy

Nothing leaves your Mac. Masters, results and reports stay on this Mac, and the app collects no data. The app makes network requests in only two cases:

- **During engine setup**, to download the engine.
- **The daily update check** against `appcast.xml` in this repository.

© 2026 JUJU VFX. All rights reserved.
