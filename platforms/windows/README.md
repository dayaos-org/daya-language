# Windows (x64) WebView & Setup Installer

This branch (`compile/windows`) is dedicated exclusively to compiling **Windows (x64) WebView & Setup Installer**.

## Output
- `DayaApp.exe + DayaApp-setup.exe`

## Notes
Builds a standalone Windows WebView executable and an Inno Setup 7 installer (-setup.exe) with Start Menu, Desktop shortcut, PATH, and .dya file association.

## Local Compile Command
```bash
.\daya.exe build package/pak/webview_app/main.dya dist/DayaApp.exe webview --installer --target windows --icon icon/icon.ico --name "Daya App" --version "3.0.0" --publisher "Dwi Bakti N"
```

## GitHub Actions
Pushing to `compile/windows` automatically runs only the `compile/windows` job in `.github/workflows/build-app.yml` and uploads the result to workflow **Artifacts**.
