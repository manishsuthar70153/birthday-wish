# Indian Music Player — Cloud Build

This project is prepared for a cloud Android build, so Android Studio is not required on your PC.

## Free build option: Codemagic

Codemagic's personal free plan currently includes 500 build minutes per month.

1. Create a free Codemagic account.
2. Put this project in a GitHub repository (the repository can be private).
3. In Codemagic choose **Add application** and connect the GitHub repository.
4. Select **Android / Native Android**.
5. Codemagic will detect `codemagic.yaml`.
6. Start the `android-debug` workflow.
7. When the build finishes, download the `app-debug.apk` artifact.
8. Send the APK to your Android phone and install it.

No Android Studio is needed.

The app's background playback architecture uses Android Media3/MediaSessionService. The current project is an initial build target; the music-library/cloud-storage layer still needs to be connected before it can be used as the finished cloud music service.
