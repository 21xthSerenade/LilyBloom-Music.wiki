# Install

LilyBloom Music is distributed as an APK through GitHub Releases. It is made for Android phones and tablets running Android 8.0 (API 26) or above.

## Before you start: beta reinstall notice

LilyBloom Music now uses a **new package name**. If you installed an earlier beta under the old package:

1. Uninstall the old beta app first.
2. Install the current release fresh.
3. Sign in again and re-download anything you want offline.

Local downloads and in-app settings from the old package may not carry over. Installing the new release without removing the old beta leaves two separate apps on your device.

## Install steps

1. Open the [Releases page](https://github.com/21xthSerenade/LilyBloom-Music/releases/latest) and download the APK that matches your device:
   - **arm64-v8a** — recommended for most modern phones.
   - **universal** — works on any device, with a larger file size.
   - **x86_64** — for emulators and x86_64 devices.
2. If Android asks, allow your browser or file manager to install unknown apps.
3. Open the downloaded APK and confirm the installation.
4. Launch LilyBloom Music. Sign in with your Google account to sync your library, playlists, likes, and recommendations — or continue as a guest.

## Updating

- Use the **built-in updater** in the app: it checks for new releases and helps you install them.
- Or download a newer APK from Releases and install it over your current version. As long as the package name is the same, your data stays in place.

## Requirements

- Android 8.0 (API 26) or above.
- An internet connection for streaming. Downloaded music can be played offline.

## Android TV and Wear OS

Support for Android TV and Wear OS exists in the codebase, but it is **untested** at this time. Treat those form factors as experimental, and please report what you find on real devices.

## Building from source

You will need JDK 17 and the Android SDK (API 36).

```bash
git clone https://github.com/21xthSerenade/LilyBloom-Music.git
cd LilyBloom-Music
./gradlew assembleGithubUniversalDebug
```

The APK will be generated in `app/build/outputs/apk/githubUniversal/debug/`.

See also: [[FAQ]] · [[Troubleshooting]]

## Permission greyed out, restricted settings

Some permissions, such as display over other apps for Floating Lyrics and Dynamic Island, may be greyed out. That is Android blocking restricted settings because LilyBloom was installed from an APK outside the Play Store, a normal Android protection, not a LilyBloom bug. Unlock it once per install: Settings, Apps, LilyBloom Music, three-dot menu top right, Allow restricted settings, confirm with PIN, fingerprint, or password, then go back and enable the permission.
