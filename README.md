# BBGE Client Releases

Public release repository for BBGE Client desktop distribution.

This repository stores versioned desktop release assets, installer files, update manifests, and release metadata used by the BBGE Client auto-update flow.

## Purpose

This repository is used only for publishing BBGE Client desktop release artifacts.

The main BBGE Client source code is maintained in a separate private repository.

## What This Repository Contains

This repository may contain release assets for desktop platforms, including:

- Windows installer files
- macOS installer files
- Linux installer files
- Tauri updater manifests
- Versioned release metadata

## What This Repository Does Not Contain

This repository must not contain:

- Application source code
- Development branches
- Internal configuration files
- Secrets, tokens, or certificates
- Unreleased build artifacts committed directly to the repository

## Release Assets

Each GitHub Release may include platform-specific desktop installers and updater metadata.

Example release assets:

```txt
BBGE_x.x.x_x64-setup.exe
BBGE_x.x.x_x64_en-US.msi
BBGE_x.x.x_x64.dmg
BBGE_x.x.x_amd64.AppImage
latest.json
```

Actual asset names may vary depending on the build target, operating system, architecture, and release pipeline.

## Auto Update

The BBGE Client desktop application uses this repository as a public distribution source for update metadata and release assets.

Desktop update manifests published here are consumed by the Tauri auto-updater.

Do not manually edit release assets unless required for a release hotfix.

## Release Process

Releases should be published through the automated release pipeline from the private BBGE Client source repository.

Recommended flow:

1. Build the desktop application from the private source repository.
2. Generate platform-specific installer artifacts.
3. Generate the Tauri updater manifest.
4. Create a new GitHub Release in this repository.
5. Upload the generated release assets.
6. Verify that the updater manifest points to the correct release artifacts.

## Repository Usage

Use GitHub Releases for publishing build artifacts.

Do not commit installer files or generated build outputs directly into the repository.

The repository file tree should remain minimal and should usually only contain documentation files such as this README.

## Visibility

This repository is public so BBGE Client desktop applications can download update metadata and release assets without requiring GitHub authentication.

The source code repository remains private.

## Notes

This repository is intended for distribution only.

For development, issues, pull requests, and source code changes, use the private BBGE Client source repository.
