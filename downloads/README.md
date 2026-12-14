# Downloads

Installers are published as **GitHub Release assets**, not as files in this
folder: GitHub rejects repository files larger than 100 MB, and the Windows
installer is ~230 MB. Release assets have no such limit, and the README's
download button points at

```
https://github.com/zeklat/aither/releases/latest/download/Aither_2.6.4_x64-setup.exe
```

which resolves to the asset of the newest release.

## Publishing a new installer

From the machine that built the setup exe:

```bash
gh release create v2.6.4 \
  "C:/Users/HP ZBOOK/Documents/aither/src-tauri/target/release/bundle/nsis/Aither_2.6.4_x64-setup.exe" \
  --repo zeklat/aither \
  --title "Aither 2.6.4" \
  --notes "First public build of Aither for Windows x64."
```

Rules of thumb:

- Tag = `v<version>` matching the installer file name (`Aither_<version>_x64-setup.exe`).
- Keep the asset file name exactly `Aither_<version>_x64-setup.exe` so the
  README button keeps working for `releases/latest`.
- Mark pre-release builds with `--prerelease` so `latest` keeps pointing at the
  stable one.
- Small files (release notes, checksums, screenshots) may live in this folder;
  put a `SHA256SUMS.txt` next to them when you do.
