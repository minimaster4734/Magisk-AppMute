# AppMute

A Magisk module that mutes **only the apps you choose**. System volume and every other app are left alone. Apps are added and removed with simple commands from Termux.

## How it works

AppMute sets Android's `PLAY_AUDIO` app-op to `ignore` for each app in your list, and Android silences that app's audio playback. No audio files, mixer configs or APKs are modified.

## Requirements

- Rooted Android device with Magisk 20.4 or newer
- Termux (or any terminal with root access)

## Installation

1. Download the latest `AppMute` zip from this repository's Releases page.
2. In Magisk, go to **Modules → Install from storage** and select the zip.
3. Reboot.

## Usage

Run the commands from Termux:

```sh
su -c "appmute find youtube"                       # search for a package name
su -c "appmute add com.google.android.youtube"     # mute an app
su -c "appmute remove com.google.android.youtube"  # unmute an app
su -c "appmute list"                               # show listed apps and their state
```

| Command | Description |
|---|---|
| `add <package>...` | Mute one or more apps and save them to the list |
| `remove <package>...` | Unmute apps and drop them from the list (alias: `rm`) |
| `list` | Show listed apps and whether each is muted (alias: `ls`) |
| `find <text>` | Search installed package names |
| `apply` | Re-apply the mute to all listed apps |
| `reset` | Unmute everything and clear the list |
| `help` | Show the help text |

Changes take effect without rebooting. If an app is still audible, force-close and reopen it.

## Behavior

- The list is stored in `/data/adb/appmute/list.txt` and survives reboots and module updates.
- The mute is re-checked about every 60 seconds, so a reinstalled app is muted again.
- **Disabling the module** unmutes the apps and keeps the list for later.
- **Removing the module** unmutes the apps and deletes the list.

Android saves app-op settings across reboots, so AppMute installs a small script at `/data/adb/service.d/appmute-cleanup.sh`. It runs at boot even when the module is disabled or gone, and restores audio in those cases. It deletes itself after the module is removed.

## Uninstalling

Remove the module in Magisk and reboot.

If you are uninstalling **Magisk itself**, run this first, because the cleanup script cannot run without Magisk:

```sh
su -c "appmute reset"
```

## Limitations

- Notification sounds may still play, since Android often plays them on the app's behalf. Disable them in the app's notification settings.
- Work profiles and cloned apps are not covered.
- `android` and `com.android.systemui` are blocked to avoid muting system sounds.
- Some ROMs may handle app-ops differently.

## Testing

- Tested and working on Android 15 and 17 AOSP custom ROMS.
