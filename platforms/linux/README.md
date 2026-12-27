# Linux (x64 / arm64) WebView & Debian .deb

This branch (`compile/linux`) is dedicated exclusively to compiling **Linux (x64 / arm64) WebView & Debian .deb**.

## Output
- `DayaApp + DayaApp.deb + DayaApp.desktop`

## Notes
Builds a static Linux binary, .desktop launcher, PNG icon, and installable .deb package.

## Local Compile Command
```bash
./daya build package/pak/webview_app/main.dya dist/DayaApp.deb webview --target linux-x64 --icon icon/icon.png --name "Daya App" --version "3.0.0" --publisher "Dwi Bakti N"
```

## GitHub Actions
Pushing to `compile/linux` automatically runs only the `compile/linux` job in `.github/workflows/build-app.yml` and uploads the result to workflow **Artifacts**.
