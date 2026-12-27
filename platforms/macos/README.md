# macOS (Apple Silicon / Universal) .app & .dmg

This branch (`compile/macos`) is dedicated exclusively to compiling **macOS (Apple Silicon / Universal) .app & .dmg**.

## Output
- `DayaApp.app + DayaApp.dmg`

## Notes
Packages a macOS .app bundle with Info.plist, icon.icns, and app.dayapak, plus a .dmg disk image.

## Local Compile Command
```bash
./daya build package/pak/webview_app/main.dya dist/DayaApp.dmg webview --target macos-arm64 --icon icon/icon.png --name "Daya App" --version "3.0.0" --publisher "Dwi Bakti N"
```

## GitHub Actions
Pushing to `compile/macos` automatically runs only the `compile/macos` job in `.github/workflows/build-app.yml` and uploads the result to workflow **Artifacts**.
