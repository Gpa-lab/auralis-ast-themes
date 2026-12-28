# Auralis Skin Theme (.ast) Format

**Status: Draft specification — format version 1.0**

This document records the intended package structure and safety model for Auralis Skin Theme (`.ast`) files. The app importer, exporter, validator, and schemas must agree with this document before a release is described as fully compatible.

## 1. Purpose

An `.ast` package is a ZIP-based, declarative bundle of visual customization data for Auralis. It is intended to make skins portable between compatible Auralis installations.

A skin may describe supported:
- Design tokens and colors.
- Typography.
- Visual effects and surface treatments.
- Reusable components and their variants.
- Screen layouts, including portrait and landscape arrangements.
- Animation definitions.
- Referenced images, icons, and fonts.
- Preview images and skin metadata.

A skin is not an application, plugin, or executable extension.

## 2. Package structure

The format uses a ZIP archive with the `.ast` extension. The planned logical contents are:

```text
ExampleSkin.ast
├── manifest.json
├── tokens.json
├── typography.json
├── effects.json
├── components.json
├── layouts.json
├── animations.json
├── assets.json
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
└── previews/
    └── preview.png
```

The manifest identifies the skin and its format compatibility. The JSON files describe supported appearance data. The assets directory contains only files referenced by the package definitions. Previews are optional.

The final required/optional status and exact property names for each file must be defined by the matching published JSON schemas. Do not infer schema fields from this overview.

## 3. Versioning and compatibility

- Packages must declare their format version.
- Auralis must distinguish an unsupported major format version from unknown optional properties.
- Required unsupported capabilities must produce a clear compatibility warning.
- Unknown optional properties may be ignored safely.
- Stable component and property identifiers must be used; display labels are not identifiers.
- Schema changes must be documented and versioned.

A package must never be treated as compatible solely because it can be unzipped.

## 4. Asset and path rules

All paths inside a package are relative to the package root.

Reject:
- Absolute paths.
- Parent-directory traversal such as `../`.
- Drive-letter paths.
- Backslash-based path tricks.
- Duplicate or conflicting archive entries.
- References that resolve outside the extracted package directory.

Asset references must resolve to files included in the package. Missing optional assets should use a documented fallback; missing required assets should produce an import error.

## 5. Security limits

The initial safety limits are:

| Limit | Maximum |
| --- | ---: |
| Number of files | 200 |
| Total unpacked size | 25 MB |
| Image width or height | 2048 px |

The importer must also protect against decompression bombs, malformed archives, oversized JSON, malformed images, unsafe font files, and resource exhaustion.

Allowed package content is declarative data and supported assets only. Do not include or execute JavaScript, Lua, shell scripts, binaries, native libraries, or arbitrary application code.

## 6. Import behavior

Auralis should:
1. Open the package through Android's document picker or a supported shared content URI.
2. Validate the archive and file paths before extraction.
3. Validate metadata and JSON against the schemas for the declared format version.
4. Check compatibility with the current Auralis version and supported component IDs.
5. Present skin details and warnings before installation.
6. Install into app-managed skin storage only after the user confirms.
7. Keep the currently active skin unchanged if import fails or is cancelled.

Updating a skin with the same identifier must require explicit user confirmation.

## 7. Export behavior

An export should include every required definition and asset needed to reproduce the skin. It should not include private application data, user music, credentials, or unrelated files.

An exported package should be re-importable by a compatible Auralis version without losing supported settings.

## 8. Attribution and licensing

A skin manifest and accompanying documentation should identify the author and include attribution and licensing information for included artwork, fonts, and other third-party assets where applicable. Do not assume that an asset may be redistributed just because it is available online.

## 9. Implementation status

This document is a draft of the intended format contract. A feature should only be marked implemented when:
- Matching schemas exist and validate packages.
- The Auralis importer and exporter implement the same contract.
- Round-trip import/export tests pass.
- Unsafe and malformed packages are rejected safely.

See [the main Auralis repository](https://github.com/Gpa-lab/Auralis) for the application project.
