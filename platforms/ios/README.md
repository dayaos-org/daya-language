# iOS Swift WKWebView (.ipa / Xcode Project)

This branch (`compile/ios`) is dedicated exclusively to compiling **iOS Swift WKWebView (.ipa / Xcode Project)**.

## Output
- `DayaApp.ipa / DayaApp.ipa.zip`

## Notes
Generates a Swift WKWebView Xcode project (AppDelegate.swift, Info.plist, AppIcon.appiconset, project.yml) ready for Xcode / xcodebuild .ipa export.

## Local Compile Command
```bash
./daya build package/pak/webview_app/main.dya dist/DayaApp.ipa ios --icon icon/icon.png --name "Daya App" --version "3.0.0" --publisher "Dwi Bakti N"
```

## GitHub Actions
Pushing to `compile/ios` automatically runs only the `compile/ios` job in `.github/workflows/build-app.yml` and uploads the result to workflow **Artifacts**.
