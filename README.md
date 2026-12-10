# Firefight · releases

Signed installers for **Firefight**, LGH Studios' rough-cut editor for long FPS sessions. The app's code is private;
this repo only holds finished builds.

## Get Firefight

Open **[the latest release](https://github.com/leadergamerhh-ctrl/lgh-firefight-releases/releases/latest)** and
download:

- `Firefight_<version>_x64-setup.exe`: the installer (Windows 10/11, installs for your user, no admin needed). Once
  installed, Firefight updates itself: when a new version is out it shows what's new and installs it with one click.
- `Firefight-<version>-portable-x64.zip`: the portable copy. Unzip it anywhere. It tells you when there's a new
  version, but you download the new zip yourself.

## What's in each release

| File | What it is |
| --- | --- |
| `Firefight_<version>_x64-setup.exe` | The installer |
| `…setup.exe.sig` | Its signature. Firefight only installs an update whose signature matches the key built into the app, for the version it claims. |
| `Firefight-<version>-portable-x64.zip` | The portable copy |
| `latest.json` | What the installed app reads to find the newest version |

Every release is published automatically, only after the full test suite passed on Windows and Linux.

## Privacy

Firefight's update check is a plain request for `latest.json` from this page. It sends nothing of yours: no
projects, recordings, file names or words. You can turn it off in Settings → Updates.
