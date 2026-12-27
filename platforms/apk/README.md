# Android Native WebView (.apk)

This branch (`compile/apk`) is dedicated exclusively to compiling **Android Native WebView (.apk)**.

## Output
- `DayaApp.apk`

## Notes
Generates a native Android WebView project (MainActivity.java, AndroidManifest.xml, mipmap icon) and compiles DayaApp.apk via Gradle 8.9 + Android SDK 34.

## Local Compile Command
```bash
./daya build package/pak/webview_app/main.dya dist/DayaApp.apk apk --icon icon/icon.png --name "Daya App" --version "3.0.0" --publisher "Dwi Bakti N"
```

## GitHub Actions
Pushing to `compile/apk` automatically runs only the `compile/apk` job in `.github/workflows/build-app.yml` and uploads the result to workflow **Artifacts**.
