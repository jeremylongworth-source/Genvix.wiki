# Release scope

The [v0.1.0a24 GitHub prerelease](https://github.com/jeremylongworth-source/Genvix/releases/tag/v0.1.0a24) was tested on one Windows x64 host with CPython 3.13.17. The named wheel installed with its checked dependencies, passed startup checks, and produced one 160 × 120 RGB PNG from the box scene using the Win32 backend. That is the scope of the public quickstart.

## Outside the preview

- Production rendering, GPU operation, video export and other platforms or scenes are not qualified by this result.
- The result does not establish numerical accuracy, engineering suitability, security or precision-aperture behavior. See the [release notice](https://github.com/jeremylongworth-source/Genvix/blob/v0.1.0a24/NOTICE.md) for details.
- The documented preview command does not impose a whole-process-tree timeout.
- The two GenVix release assets do not bundle runtime dependencies. Pip fetches their wheels separately; some native dependency attribution questions remain open.

Use the release-specific notes, not the default branch, to confirm the scope of any particular download. As new workflows are tested, add a dated, version-specific entry identifying the tested environment, command, success criteria, and limits.
