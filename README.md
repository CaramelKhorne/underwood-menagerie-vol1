# Underwood: Menagerie of Mayhem #1 — Foundryborne Daggerheart

An **unofficial, personal-use conversion** of 35 adversaries and 145 individual features from *Menagerie of Mayhem #1*, for Foundry VTT v14 and the Foundryborne Daggerheart system (`daggerheart`).

## Source attribution

- **Original adversary design and writing:** Mike Underwood.
- **Original cover and interior artwork:** Tania Herrero.
- **Original cover design and additional artwork:** Andrew Bauman.
- This conversion is not official Darrington Press or Critical Role content.

The module includes a world Actor compendium importer, Tiers 1–4, native attacks and feature entries, 35 circular transparent PNG tokens, selected illustrations, and GM-managed boss phase transitions. It does not fully automate multi-target effects or countdowns.

## Install by Foundry manifest

Once the ZIP is uploaded in this repository, paste this URL into **Foundry Setup → Add-on Modules → Install Module → Manifest URL**:

`https://raw.githubusercontent.com/CaramelKhorne/underwood-menagerie-vol1/main/module.json`

The manifest downloads `underwood-menagerie-vol1-v1.0.2.zip` from this repository. **Until that ZIP exists in the repository root, the manifest installation will fail.** The ZIP is prepared, but needs uploading separately.

After installing, activate the module in a world using Foundryborne Daggerheart. A GM entering the world automatically creates the **Underwood: Menagerie of Mayhem #1** world Actor compendium.

## Finish publishing the ZIP

1. Open [Add file → Upload files](https://github.com/CaramelKhorne/underwood-menagerie-vol1/upload/main) on this repository.
2. Upload the prebuilt file named exactly `underwood-menagerie-vol1-v1.0.2.zip`, without renaming it.
3. Commit the upload to `main`.
4. Then install by manifest URL above.

The ZIP contains `underwood-menagerie-vol1/module.json`, alongside `scripts/import.mjs`, `data/adversaries.json`, and `art/`. The contained folder and module ID match exactly.

## Notes

- On first activation, the module imports only missing adversaries, preserving any edits to existing compendium actors.
- Manual reimport (GM browser console): `await game.menagerieOfMayhem.importMissing()`
- Artwork and rules text remain credited to the original creators. A public GitHub repository allows others to access files; possessing a PDF does not necessarily confer redistribution rights.
- Not verified in a live Foundry installation; perform a test import before a game session.

## Version 1.0.2 — Missing-adversary fix

Seven adversaries were present in the 1.0.1 package but failed Foundryborne schema validation because the Very Close attack-range ID was `veryclose` rather than the required `veryClose`: **Grinning Wolfrider, Umbral Huntmaster, Blood Mage: Abomination, Ooze Cube, Young Thorn Dragon: Snarling Sadist, Terror of the Depths, God-King**.

Update the module in Foundry, relaunch the Daggerheart world as GM, and the existing importer will add any absent actors to the world compendium without replacing the actors already there. No compendium deletion is required.
