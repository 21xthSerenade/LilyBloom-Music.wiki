# Troubleshooting

Most problems have a simple fix. Work through the section that matches what you see, and update to the latest release first — the built-in updater makes this easy.

## The APK will not install

- Make sure you downloaded the right variant for your device (arm64-v8a for most phones, or universal if unsure). See [[Install]].
- Allow your browser or file manager to install unknown apps when Android asks.
- If you still have an earlier beta installed under the old package name, uninstall it first, then install fresh.
- Check that your device runs Android 8.0 or above and has enough free storage.

## I have two LilyBloom apps

That is the old beta and the new package living side by side. Uninstall the old beta; keep the current release. Local downloads and settings from the old package may not carry over.

## Playback stops or buffers

- Check your connection and try another network if possible.
- Download the song and play it offline to rule out streaming issues.
- Turn off battery optimization for LilyBloom Music if playback stops when the screen is off — some manufacturers kill background apps aggressively.

## Video does not play

- Switch to audio-only and back to video to reload the stream.
- Check your connection; video needs more bandwidth than audio.
- Update to the latest release, then try again.

## Lyrics are missing or not in karaoke mode

Lyrics availability and karaoke timing depend on the track. If karaoke timing is unavailable, lyrics open in the popup fallback instead. Some tracks have no lyrics at all. See [[Karaoke]].

## The icon did not change

Some launchers cache icons or apply an icon pack on top. Remove the home-screen shortcut and add the app again, and check your launcher's icon pack settings. See [[Icons]].

## Recommendations or language look wrong

Confirm you are signed in to the right account, then check the language, content language, and region settings. See [[Languages]].

## Sign-in problems

- Make sure the device date and time are set automatically.
- Try signing in again on a stable connection.
- If the problem persists, note the exact error message for your report.

## Still stuck?

[Open an issue](https://github.com/21xthSerenade/LilyBloom-Music/issues) and include:

- Your device model and Android version.
- The LilyBloom Music version you installed.
- What you expected, what happened, and the steps to reproduce it.

## Dynamic Island capsule cannot be tapped

Park the capsule slightly below the status bar and camera, not flush with the very top. Android reserves the top strip for the system, so a capsule pushed all the way up cannot receive your tap and the expanded card will never open. Recalibrate its position with a small gap below the camera. System notification icons can still draw above the mini capsule, that status bar layer belongs to Android.

## Permission greyed out

See restricted settings in [[Install]]: Settings, Apps, LilyBloom Music, three-dot menu, Allow restricted settings, confirm, then enable the permission.
