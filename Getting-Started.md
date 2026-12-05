# Getting started

Use Windows x64 with CPython 3.13. The v0.1.0a24 preview was tested on CPython 3.13.17 x64.

1. Download **genvix-0.1.0a24-py3-none-any.whl** and **genvix-0.1.0a24.tar.gz** from the [v0.1.0a24 release](https://github.com/jeremylongworth-source/Genvix/releases/tag/v0.1.0a24). Use the named source distribution asset, not GitHub’s automatically generated “Source code” links. The release page lists SHA-256 checksums for both files.
2. Open PowerShell in the directory that contains the downloads. Create a new virtual environment and install the downloaded wheel:

```powershell
py -3.13 -m venv .venv
$python = (Resolve-Path '.venv/Scripts/python.exe').Path
& $python -m pip install --only-binary=:all: --index-url https://pypi.org/simple .\genvix-0.1.0a24-py3-none-any.whl
& $python -m pip check
& $python -I -B -m genvix version
```

The version command should report `0.1.0a24`. Pip downloads runtime dependencies from PyPI. No dependency wheelhouse or FFmpeg binaries are bundled.

3. Keep this PowerShell session open, then follow [First PNG](https://github.com/jeremylongworth-source/Genvix/wiki/First-PNG).
