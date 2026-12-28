# Auralis AST Themes

The companion repository for Auralis interface skins and the **Auralis Skin Theme (`.ast`)** package format.

This repository is intended to hold:
- The versioned `.ast` package specification.
- JSON schemas and validation guidance.
- Built-in and example skin resources.
- Reusable component definitions and style variants.
- Icon-pack format and compatibility guidance.
- Community skin contribution guidance.

> **Status:** Repository initialized. The format and ecosystem are being developed alongside the Auralis Android application. A theme or schema is not considered app-compatible until it has been validated against an actual Auralis build.

## Related project

- [Main Auralis repository](https://github.com/Gpa-lab/Auralis)
- [Auralis legal documents](https://github.com/Gpa-lab/auralis-legal)

## What is an .ast skin?

An `.ast` file is a portable skin package intended to describe an Auralis interface appearance declaratively. A package can describe supported visual tokens, typography, effects, components, layouts, animations, and referenced assets.

Skins must not contain executable scripts or arbitrary application code.

## Repository layout

- `docs/` — format, authoring, compatibility, and contribution documentation.
- `schemas/` — machine-readable validation schemas.
- `themes/` — built-in and example skin source packages.
- `examples/` — small reference packages for testing and learning.
- `tools/` — validation and packaging utilities.

Only files that are actually present in this repository should be treated as published resources. The folders and documentation will be added incrementally.

## Safety principles

Imported themes are untrusted data. Auralis must validate package structure, metadata, asset references, file paths, file sizes, and supported properties. It must not execute JavaScript, Lua, shell commands, or other scripts supplied by a skin.

## Compatibility

Every published theme should identify its format version and any known Auralis compatibility requirements. Unknown optional properties should be handled safely; unsupported required features should produce a useful compatibility warning rather than crashing the app.

## License

No license has been declared yet. Do not assume that theme artwork, fonts, or other assets may be redistributed. Each contributed theme should include attribution and licensing information for assets when applicable.
