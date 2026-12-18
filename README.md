# FrameJob

Turn plain screenshots into marketing graphics: device and browser frames, backgrounds, headlines, templates
sized for each destination, and export to PNG, JPG or WebP. Everything runs on your computer; nothing is
uploaded and no account is needed.

This repository holds the downloads and the update list. The code is kept elsewhere.

## Download

Get the latest `.dmg` from [Releases](https://github.com/JonathanShay/FrameJob-releases/releases/latest).
macOS 12 or later, Apple silicon (M1 or newer). A Windows version is on the way.

## Install

FrameJob is signed with its own certificate, not yet by Apple, so macOS asks you to confirm it once:

1. Open `FrameJob-<version>.dmg` and drag **FrameJob** onto **Applications**.
2. Open FrameJob from Applications. macOS says it can't check it: click **Done**.
3. Open **System Settings → Privacy & Security**, scroll to the message about FrameJob, click **Open Anyway**
   and confirm.

After that it opens normally, and it updates itself: when a new version is out, an update button appears in its
top bar.

To check a download, compare its SHA-256 (`shasum -a 256 FrameJob-<version>.dmg` in Terminal) with the one in
the release notes.

## Free and Pro

FrameJob is free to use with the basic frames and PNG export. Pro adds every frame, 3D tilt, transparent
backgrounds, JPG and WebP export up to 4×, saved presets and web page capture, for a one-time price.
