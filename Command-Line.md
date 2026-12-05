# Command line

Use the interpreter from [Getting started](https://github.com/jeremylongworth-source/Genvix/wiki/Getting-Started) and run these commands from the extracted source archive:

```powershell
& $python -I -B -m genvix --help
& $python -I -B -m genvix version
& $python -I -B -m genvix validate examples/first-box.scene.json --json
& $python -I -B -m genvix capabilities
```

| Command | What it does |
| --- | --- |
| `version` | Reports the installed runtime version. |
| `validate SCENE --json` | Checks the local scene and emits validation details without rendering. |
| `preview SCENE` | Writes a single PNG. Use the exact tested arguments in [First PNG](https://github.com/jeremylongworth-source/Genvix/wiki/First-PNG). |
| `capabilities` | Prints JSON describing implemented paths and their limits. Backend discovery does not prove that a graphics context will work. |

The packaged CLI also exposes `render`, `doctor` and `inspect-run`. Their presence does not extend this release’s qualification. Check the [tagged CLI source](https://github.com/jeremylongworth-source/Genvix/blob/v0.1.0a24/src/genvix/cli/__init__.py) and [notice](https://github.com/jeremylongworth-source/Genvix/blob/v0.1.0a24/NOTICE.md) before interpreting those commands or their outputs.
