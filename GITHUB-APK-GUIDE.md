# IPL Auction — GitHub APK Build

This project includes a GitHub Actions workflow that builds a debug APK automatically.

## Android/mobile steps

1. Create a GitHub account and a new **Public** repository, for example `ipl-auction`.
2. Upload the contents of this project ZIP to the repository. Make sure `.github/workflows/android-apk.yml` is included.
3. Open **Actions** in the repository.
4. Select **Build IPL Auction APK**.
5. If the workflow does not start automatically, use **Run workflow**.
6. Wait until the run shows a green check.
7. Open that run and scroll to **Artifacts**.
8. Download **IPL-Auction-debug-apk**.
9. Extract the downloaded ZIP and install the `.apk` on your Android phone.

## Important

- This workflow creates a **debug APK**. It is suitable for testing and sharing, but it is not a Play Store release build.
- Do not upload passwords, API keys, keystores, or `.env` secrets to a public repository.
- The project already contains a Gradle wrapper, so GitHub Actions can use `./gradlew`.
