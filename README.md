# Songbook Flutter (minimal)

This is a minimal Flutter app that reads text files from a GitHub Gist and displays them grouped by artist.

How it works:
* Enter your **Gist ID** (the long hex id in the gist URL) in the app's input field and press *Fetch*.
* The app loads all `.txt` files from the gist, groups by the part before ` - ` in the filename (artist), and shows song titles.
* Tap a song to view its text and enable auto-scroll for hands-free playing.

Building an APK:
* Push this repository to GitHub.
* The included GitHub Actions workflow will run `flutter create .` then `flutter build apk` and store the artifact.
* Or build locally with Flutter installed:
  ```bash
  flutter pub get
  flutter build apk --release
  ```

Notes:
* If you want me to build the APK for you automatically, push the repo to GitHub and I can help configure Actions (or you can download the artifacts yourself after CI runs).
* The app stores the Gist ID in shared preferences so you can change it in the app anytime.
