# KeyboardPort

A One UI style keyboard for phones that are not made by Samsung, together with its two add-on apps, Keys Cafe and Theme Park. Built for Android 17.

**KeyboardPort is an unofficial port of Samsung's keyboard apps. Fixes and Android 17 build by Essam**, based on the original port by [Tsifrokayf](https://github.com/Tsifrokayf/samsung-keyboard-port). It is not made, endorsed or supported by Samsung. The apps keep their own names on the phone, so the keyboard shows up there as "Samsung Keyboard".

The clipboard, Keys Cafe and privacy problems of the original port are fixed. All three apps install and run on Android 17 (Honor Win2, MagicOS 11). No root needed.

> **What was tested where:** the port is in daily use on that phone. Two things in this release are new and were tested on an emulator with a work profile only: the larger clipboard and the work profile sync. They are **not yet confirmed on a phone**. If you try them, please open an issue and say how it went.

## Download

Get the APKs from the [latest release](../../releases/latest).

| App | File | Version | Changed since the last release (v2) |
|---|---|---|---|
| Samsung Keyboard | `KeyboardPort-5.9.40.48-v5.apk` | 5.9.40.48 | Yes |
| Keys Cafe | `KeysCafe-port-v2.apk` | 1.7.00.13 | No, same file |
| Theme Park | `ThemePark-port-v2.apk` | 1.1.02.2 | No, same file |

**Already on version 2?** Install only the keyboard file from this release over the old one. It is the same app with the same signing key, so your settings, learned words and clipboard stay. If the keyboard does not show up right after the update, switch to another keyboard and back once.

## Screenshots

| Keys Cafe theme on the keyboard | Images in the clipboard |
|---|---|
| ![Keyboard with a Keys Cafe colour theme](screenshots/keyboard-keys-cafe-theme.jpg) | ![Clipboard panel showing copied images as thumbnails](screenshots/clipboard-images.jpg) |

| Keys Cafe | Style your own keyboard | Make your own keyboard | Keyboard game |
|---|---|---|---|
| ![Keys Cafe home](screenshots/keys-cafe-home.jpg) | ![Colour themes](screenshots/keys-cafe-style.jpg) | ![Layout preview](screenshots/keys-cafe-layout.jpg) | ![Word Rain game](screenshots/keys-cafe-game.jpg) |

## New in v5

- **The clipboard keeps 500 items instead of 40.** The oldest item is dropped only after that. Pinned items are never dropped and count toward the 500; at most 20 can be pinned, as on a Samsung phone.
- **Delete once for both profiles.** If you use a work profile, a clip you delete in one profile can also disappear from the other one's list. Off until you switch it on, [see below](#work-profile-delete-a-clip-in-both-profiles).
- **Deleting clips no longer crashes the keyboard.** Its "Delete?" question used a kind of window only system apps may open.
- **SmartThings tag pages.** SmartThings crashed on its SmartTag pages while this keyboard was installed. It can now be given the permission it asks for, [see below](#smartthings).

## What else is fixed

- **Images in the clipboard.** A copied picture or screenshot now shows as a thumbnail in the keyboard's clipboard and is inserted when you tap it, in apps that accept images. The original port showed it as garbage text (`ExifMM*...`).
- **Keys Cafe no longer crashes.** Turning on "Make your own keyboard" or "Style your own keyboard" crashed the app on non-Samsung phones. Both switches now work, with no ADB command and no special permission.
- **Key presses are no longer written to the system log.** The original port had the keyboard's debug logging forced on, which logged every key you typed.
- **"Advanced keyboard setting" is in English again.**

Also working: custom layouts and the layout editor, colour themes, key effects, touch sounds, both typing games, and a separate key sound volume slider (Keyboard settings → Swipe, touch, and feedback → Touch feedback).

![Key sound volume slider](screenshots/key-sound-volume.jpg)

## Install

1. If the original port is installed, uninstall its Theme Park, Keys Cafe and Samsung Keyboard first. These builds use a different signing key and cannot update it in place.
2. Install Samsung Keyboard, then Keys Cafe, then Theme Park. All three are signed with the same key and need each other's signature, so install all three from this release.
3. Enable Samsung Keyboard in your phone's keyboard settings and select it.

Optional: to use "Save screenshots to clipboard", give Samsung Keyboard the Photos and videos permission in App info, then turn the switch on in the keyboard settings.

## Work profile: delete a clip in both profiles

Each profile runs its own copy of the keyboard with its own clipboard list. What you copy shows up in both, because Android passes it on, but a delete used to stay in the profile you made it in. This build can pass your deletes on.

![Deleting two clips in the personal profile removes them from the work profile's clipboard too](screenshots/work-profile-delete.jpg)

Android allows that only with a permission that has to be given once from a computer, for each profile (`pm list users` shows the number of your work profile, usually 10):

```
adb shell pm list users
adb shell pm grant --user 0 com.samsung.android.honeyboard android.permission.INTERACT_ACROSS_USERS
adb shell pm grant --user 10 com.samsung.android.honeyboard android.permission.INTERACT_ACROSS_USERS
```

Without a computer, an app that runs shell commands through [Shizuku](https://shizuku.rikka.app/) can do the same (leave out `adb shell`). If the last command is refused, the app that manages your work profile keeps the shell out of it. To switch the feature off again, use `pm revoke` in place of `pm grant`.

**Know what you are giving:** this is a strong permission. With it the keyboard can reach your other profile, and Keys Cafe and Theme Park get it too because they share the keyboard's identity. If you do not need the feature, leave it off: without the permission the keyboard sends nothing.

How it behaves:

- Only clips **you** delete are passed on. Clips dropped because the list is full are not.
- What goes to the other profile is a fingerprint (SHA-256) of the deleted clip and the time of the delete, never the clip itself. It stays on the phone.
- A clip that is pinned in the other profile stays there, unless you deleted it as a pinned clip.
- If the work profile is paused, or its keyboard is not running, the delete waits and is carried out when that keyboard starts.
- If you copy the same text again after deleting it, it stays in the profile you are using. The other profile's list can miss it if its keyboard was asleep at that moment.

If deletes do not arrive on a phone that limits background apps, let Samsung Keyboard start in the background (on Honor: search the settings for "App launch", then Samsung Keyboard → Manage manually, with all three switches on). What was sent and received is noted, as counts and times only, in `Android/data/com.samsung.android.honeyboard/files/hbclipsync.log`.

## SmartThings

SmartThings reads a setting from Samsung Keyboard and crashes on its SmartTag pages if it may not. If you use both, give it that permission once:

```
adb shell pm grant com.samsung.android.oneconnect com.samsung.android.honeyboard.permission.KEYBOARD_SETTING
```

## Known limitations

- Keys Cafe → My Sticker: you can create a sticker set, but installing it into the keyboard does not work. That step needs Samsung's Sticker Center app, which other phones do not have.
- Galaxy AI features and the voice input key are not available.
- The clipboard panel opens more slowly the more it holds, because the keyboard draws every item at once.
- Work profile sync: if the same picture was copied more than once, the two profiles can end up keeping a different copy of it.
- Tested on one phone only. Other phones and Android versions are untested.
- The "Check for updates" button inside the apps still points at the original port's repository.

## Privacy

Typing, the clipboard and Keys Cafe do not need network access, so you can block it for these apps if you want. These are Samsung's apps, so their own online features are still inside.

## Support my work

These builds are free. If they help you, you can support my work:

- [Buy me a coffee on Ko-fi](https://ko-fi.com/essam474)
- [Donate on Liberapay](https://liberapay.com/essam474)

Thank you!

## Disclaimer

Unofficial. These are modified builds of Samsung apps, signed with a private key, not Samsung's. "Samsung", "Galaxy" and "One UI" are trademarks of Samsung Electronics; they are used here only to say what this port is based on. Not affiliated with or endorsed by Samsung. Use at your own risk.
