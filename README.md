# FrameJob

Turn plain screenshots into marketing graphics: device and browser frames, backgrounds, headlines, templates
sized for each destination, and export to PNG, JPG or WebP. Everything runs on your computer; nothing is
uploaded and no account is needed.

This repository holds the downloads and the update list. The code is kept elsewhere.

## Download

Get the latest version from [Releases](https://github.com/JonathanShay/FrameJob-releases/releases/latest):

- **Mac:** `FrameJob-<version>.dmg`. macOS 12 or later, Apple silicon (M1 or newer).
- **Windows:** `FrameJob-<version>-x64-setup.exe`. Windows 10 or 11, 64-bit.
  Already have the .NET Desktop Runtime 8 or later? `FrameJob-<version>-x64-lite.exe` is the same app at 13 MB.

Or use it in your browser at [framejob.app](https://framejob.app), with nothing to install.

## Install on a Mac

FrameJob is signed with its own certificate but not yet notarised by Apple, so macOS asks you to confirm it once:

1. Open `FrameJob-<version>.dmg` and drag **FrameJob** onto **Applications**.
2. Open FrameJob from Applications. macOS says **“FrameJob” Not Opened. Apple could not verify “FrameJob” is free of malware…**
   Nothing is wrong with the download. Click **Done**, not Move to Trash.
3. Open **System Settings → Privacy & Security**, scroll down to the line about FrameJob, click **Open Anyway**,
   enter your password, and click **Open**.

After that it opens normally, and it updates itself: when a new version is out, an update button appears in its
top bar.

## Install on Windows

FrameJob isn't signed by Microsoft yet, so Windows asks you to confirm it once:

1. Run `FrameJob-<version>-x64-setup.exe`. It installs for you alone, so no administrator password is needed.
2. Windows says **"Windows protected your PC"**. Click **More info**, then **Run anyway**.

After that it opens normally from the Start menu, and it updates itself the same way.

## Check a download

Compare its SHA-256 with the one in the release notes: `shasum -a 256 FrameJob-<version>.dmg` in Terminal on a
Mac, or `Get-FileHash FrameJob-<version>-x64-setup.exe` in PowerShell on Windows.

## Free and Pro

FrameJob is free to use with the basic frames and PNG export. Pro adds every frame, 3D tilt, transparent
backgrounds, JPG and WebP export up to 4×, saved presets, rearranging screenshots and web page capture, for a one-time price.
