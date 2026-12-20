# PyForge

> **Status: active development (pre-alpha).**
> PyForge is an early-stage project and is not ready for production use yet.
> The package currently published on PyPI is a placeholder stub; the API,
> architecture, and package layout may change at any time.

PyForge is a future **native application builder for Python programs**.
The goal is to turn a Python project into a standalone native application for
different operating systems — **Linux, macOS, and Windows** — without requiring
users to have Python installed.

## Current status

- The project is in active development.
- The C core, CLI, platform bootloaders, and Python bindings are not implemented yet.
- `python-pyforge` is currently a pure-Python placeholder package (stub) that
  reserves the package name and validates the release pipeline.
- The build pipeline is already prepared for future native C code:
  **CMake** + **scikit-build-core**.

## Planned architecture

| Path | Purpose |
| --- | --- |
| `src/` | C core and platform-specific implementation |
| `include/pyforge/` | Public C headers |
| `cli/` | Command-line interface |
| `bootloader/` | Platform bootloaders (`linux/`, `darwin/`, `windows/`, `common/`) |
| `bindings/python/` | Python package and future Python bindings (`pyforge`) |
| `tests/` | Test suite |
| `examples/` | Example projects |
| `docs/` | Documentation |
| `third_party/` | Third-party dependencies |

## Build and release

The project combines two tools:

- **Poetry** — dependency management, development environment, and publishing
  (`poetry install`, `poetry publish`).
- **scikit-build-core** — PEP 517 build backend used for building wheels and
  sdists (`poetry build`), with CMake configured for future compiled C code.

Requirements for building from source:

- Python `>=3.9,<3.15`
- Poetry 2.x
- CMake `>=3.15`
- Ninja
- A C compiler (GCC, Clang, or MSVC)

Commands:

```bash
# Create/update the development environment and install the stub package
poetry install

# Build sdist and wheel (handled by scikit-build-core + CMake)
poetry build

# Publish the built artifacts from dist/ to PyPI
poetry publish
```

While PyForge contains no compiled code, the wheel is built as a
platform-independent `py3-none-any` package so the stub can be installed on any
OS. When native C targets are added to `CMakeLists.txt`, update the
`[tool.scikit-build]` section in `pyproject.toml` (remove the temporary
`wheel.py-api` / `wheel.platlib` overrides) so wheels receive proper
platform-specific tags.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).

Copyright (c) 2026 badlinuxuser.
