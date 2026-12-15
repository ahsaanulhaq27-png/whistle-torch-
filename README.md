# Whistle Torch — Android 15 / HyperOS 2 cloud-build project

## Intended behavior
- One whistle burst: turns the torch ON after a short confirmation window.
- Two quick whistle bursts (within about 0.9 seconds): turns the torch OFF.
- Listening runs in a microphone foreground service with an ongoing notification.
- Start listening while the app is visible; then the screen may be locked while the service remains active.

## Build without Android Studio (GitHub Actions)
1. On your phone, open https://github.com and sign in or create a free account.
2. Create a new **public** repository named `whistle-torch` (public makes the workflow setup simpler; do not upload personal data).
3. Upload the contents of this ZIP to the repository root, preserving folders including `.github`.
4. Open the repository's **Actions** tab and enable workflows if GitHub asks.
5. Choose **Build Whistle Torch APK** and tap **Run workflow** (or wait for the first push build).
6. When the run finishes successfully, open it and download the `Whistle-Torch-debug-apk` artifact.
7. Extract the downloaded artifact ZIP; install `app-debug.apk` on the Redmi Note 13 and allow requested permissions.

## First use on Redmi Note 13 / HyperOS
- Open Whistle Torch and allow microphone, camera, and notifications.
- Tap START LISTENING while the app is visible.
- Keep the ongoing notification present before locking the screen.
- If HyperOS stops it, set the app battery saver to No restrictions and enable background autostart if that setting is available.

## Important limitations
- This is a debug APK workflow, not a Play Store release or a signed production build.
- Android 15 restricts starting microphone foreground services from the background. Start listening while the app is open.
- HyperOS may still stop background activity; this must be tested on the actual device.
- Whistle detection uses a simple audio-tone heuristic. It may react to similar high-pitched sounds or miss some whistles; sensitivity needs real-device tuning.
- The service stops if the user force-stops the app, revokes permissions, or the OS terminates it.
- This project has not yet been compiled or device-tested in this chat.
