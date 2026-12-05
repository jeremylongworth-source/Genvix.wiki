# Render your first PNG

After [installing the preview](https://github.com/jeremylongworth-source/Genvix/wiki/Getting-Started), extract `genvix-0.1.0a24.tar.gz` into a fresh folder. The archive includes `examples/first-box.scene.json`; the wheel does not.

In the same PowerShell session, change to the extracted `genvix-0.1.0a24` directory. Use the same interpreter from setup:

```powershell
& $python -I -B -m genvix preview examples/first-box.scene.json --width 160 --height 120 --backend win32
```

Open `examples/first-render-output/preview.png`. The verified example produced a 160 × 120 RGB PNG. No FFmpeg or ffprobe is needed. GenVix does not overwrite an existing preview; use a fresh extraction for a clean repeat.

This verifies that the example can be rendered on the tested Windows setup. It does not validate the scene for engineering use. See [Release scope](https://github.com/jeremylongworth-source/Genvix/wiki/Release-Scope) for the full boundary.
