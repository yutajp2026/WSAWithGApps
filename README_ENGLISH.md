# Windows Subsystem for Android with GApps

[Japanese Version](/README.md)

> [!WARNING]
> [WSA](https://learn.microsoft.com/en-us/previous-versions/windows/android/wsa/) itself was discontinued on March 5, 2025.

A version of WSA with Google Apps, built using [MagiskOnWSALocal](https://github.com/LSPosed/MagiskOnWSALocal).  
Also supports English.

# How to install Android apps
## Install from Google Play
Most apps can be installed this way.

## Install an APK file
We found a method that lets you install APK files without using ADB, so here is how to use it.

1. Turn on `Advanced settings / Experimental features / Share user folder`.
2. Stop WSA from `System`
3. Place the APK file in your user folder.
4. Open `System / Files` and open the `Windows` folder to find the familiar file groups.
5. Click the APK file.
6. Set to always open with the package installer.

For the second and subsequent attempts, start again from step 3 to 5.

This method allows you to open APK files without using ADB.
