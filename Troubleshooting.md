# Troubleshooting

**Python or the virtual environment cannot be found.** Check `py -3.13 --version` in PowerShell and run the setup from the directory holding the downloads. Keep the same shell open so the absolute `$python` variable remains available.

**Installation or `pip check` fails.** Confirm you selected the named v0.1.0a24 wheel, are using Windows x64 with CPython 3.13, and can reach PyPI. Save the exact error and do not proceed to the render until dependency checks pass.

**The scene file cannot be found.** Use the named source distribution, extract it, and run from the extracted directory that contains `examples`. Installing the wheel alone does not add that directory.

**The output already exists.** Use a fresh extraction rather than overriding the output or altering the original example.

**Win32 preview fails or hangs.** Keep the CLI message, the GenVix and Python versions, and the exact command. Use the documented Win32 path rather than assuming another backend is equivalent. The preview command itself does not provide a whole-process-tree timeout.

Before sharing logs, redact workstation paths and private inputs. For vulnerability guidance, see [SECURITY.md](https://github.com/jeremylongworth-source/Genvix/blob/v0.1.0a24/SECURITY.md); do not post vulnerability details publicly.
