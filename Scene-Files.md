# Scene files

Start with the [box scene shipped in v0.1.0a24](https://github.com/jeremylongworth-source/Genvix/blob/v0.1.0a24/examples/first-box.scene.json). It is a small schema 0.1 example you can read without running the software.

| Key | What it describes in the box example |
| --- | --- |
| `schema_version` | The scene format version, `0.1` in this example. |
| `project` | The scene identifier and the declared unit system. |
| `objects` | A named object with box geometry and dimensions. |
| `timeline` | The declared duration and frame rate. |
| `output` | The output directory and PNG format. |

## Schema references

- [Scene schema 0.1](https://github.com/jeremylongworth-source/Genvix/blob/v0.1.0a24/src/genvix/schemas/scene-v0.1.json) · Format used by the tested box scene.
- [Scene schema 0.2](https://github.com/jeremylongworth-source/Genvix/blob/v0.1.0a24/src/genvix/schemas/scene-v0.2.json) · Adds an animation section supporting whole-duration linear translation and Euler rotation. This is a format reference, not a Windows production qualification claim.

Use trusted local files. A scene can pass validation without being renderable, physically accurate or safe to run with untrusted extensions. See [Command line](https://github.com/jeremylongworth-source/Genvix/wiki/Command-Line) for the validation command.
