# Huygens' Refractory: 3D Optical Bench

A true 3D optical bench for Windows 11 and Windows 10: place optical parts in
3D space, turn the view as in a CAD program, and trace rays through them,
including astigmatism, skew rays, compound tilts and folds, and stray light
through real housings.

**Status: early development (Stage 0).** The current release is an empty
window that proves installing, updating and uninstalling work. Nothing
optical yet.

This repository holds only the installers and release notes. Source code is
kept elsewhere.

## Download and install

1. Open [Releases](https://github.com/huygens-debug/huygens-refractory-releases/releases/latest).
2. Under **Assets**, download `HuygensRefractory-win-Setup.exe`.
3. Run it. It installs in a few seconds and opens the app. A shortcut is
   added to the Start menu and the desktop.

It installs for your user only. It needs no administrator rights, adds
nothing to system folders, and works offline once installed.

## The warnings you will see (the app is not code-signed)

Huygens' Refractory is free software from an independent developer and is not
code-signed (signing costs money every year). Windows will warn you because it
doesn't recognise the publisher. That's expected for unsigned free software.

- Your browser may say the file "isn't commonly downloaded". Choose **⋯ → Keep** (Edge) or **Keep** (Chrome).
- Windows SmartScreen may show "Windows protected your PC". Click **More info**, then **Run anyway**.
- To check the file is genuine, compare its SHA-256 checksum with the one on
  the release page. In PowerShell, in your Downloads folder:
  `Get-FileHash .\HuygensRefractory-win-Setup.exe`

Some company PCs block unsigned apps. If yours does, ask your IT department.

## Updates

Before version 1.0, open the app and click **Check for updates**. From 1.0 on,
the app offers updates itself. Updates never touch your work.

## Uninstall

Settings → Apps → Installed apps → Huygens' Refractory → Uninstall.
Your work in `Documents\Huygens' Refractory\` and your settings are kept.

## Reporting a problem

Open an issue on this repository's **Issues** tab. Please include the app
version (shown in the app) and, if possible, the log file from
`%LocalAppData%\HuygensRefractory-cache\logs\app.log`.
