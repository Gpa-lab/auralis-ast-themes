# Contributing themes

Thank you for helping build the Auralis skin ecosystem.

## Before contributing

- Check the current `AST_FORMAT.md` and the schemas that match the package format version.
- Use only supported declarative properties and stable component identifiers.
- Do not include scripts, executables, native libraries, or arbitrary code.
- Make sure you have permission to redistribute every image, icon, font, and other asset.
- Preserve required author and license attribution.

## Theme package expectations

A contribution should include:
- A valid `.ast` package or the source files needed to build one.
- Skin name, author, description, version, and format compatibility metadata.
- Preview images where possible.
- A short note describing supported Auralis versions and any limitations.
- Attribution and licensing details for third-party assets.

## Testing

Before submitting:
1. Validate the package with the repository's current validator, when available.
2. Import it into a compatible Auralis build.
3. Apply it and inspect the main screens in portrait and landscape.
4. Check missing-asset fallbacks and switching to another skin.
5. Export and re-import it when the app supports round-trip export.

Do not claim app compatibility based only on a successful ZIP extraction.

## Licensing

Do not submit assets unless you own them or have redistribution rights. State the license clearly. A repository contribution does not automatically grant rights to unrelated third-party assets.
