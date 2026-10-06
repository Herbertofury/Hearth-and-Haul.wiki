# 🧰 Compatibility

[← Home](Home) · [Roadmap](Roadmap) · [Testing and Recovery](Testing-and-Recovery)

## Target experience
Hearth and Haul is intended to work fully with **Sophisticated Backpacks** and **Sophisticated Storage**, while retaining the character of its creature-themed packs and future enterable homes. Full compatibility is a goal to prove per version, not a claim covering every release.

## Recovered historical baseline
The stored Backpacks 2.0.2.4 FINAL verification and Sophisticated compatibility records identify the following environment. These are **historical report entries**, not fresh tests of the new repository.

| Component | Version in recovered record |
| --- | --- |
| Minecraft Java | 1.20.1 |
| Forge | 47.4.23 |
| Java | 17.0.20.1 |
| Sophisticated Backpacks | 3.26.3.2157 |
| Sophisticated Core | 1.5.1.2335 |
| Curios | 5.14.1 |
| VanillaBackport | 1.1.7.10 |

The stored audit describes packaged-server boot, native client package validation and Curios Warden rendering. Recovered artifacts and raw evidence must be reconciled before those results are republished as current certification. No equivalent Sophisticated Storage test result has yet been established in this repository setup.

## What compatibility must cover
- Inventory capacity, upgrades, filters, sorting and automation
- Worn, held, dropped and placed packs; transitions between these states
- Crafting, naming, pickup and Creative-mode inventory identity
- Server-authoritative ownership, multiplayer access and disconnect recovery
- Save/reload, death/recovery, dimension changes and mod updates
- Optional-dependency absence and clear messages for unsupported versions
- Enterable interiors and nested storage once dimensional homes exist

## Save safety
The display name **Hearth and Haul** must not silently change registry IDs, stored inventory keys or other persistent identities from the recovered project. Test migrations on disposable copies of worlds first. Keep the last known-good artifact and concise evidence until the replacement passes; do not accumulate full duplicate runtime profiles as proof.

## Installation status
The target line is Minecraft **1.20.1 Forge**. Until the exact source and dependency declarations are reconciled, use the recovered project instructions rather than an invented installer recipe. Do not mix Fabric/NeoForge builds or assume a newer dependency is compatible because its version number is higher.

## Reporting an integration problem
Record the exact mod JAR hash, Minecraft/loader/Java versions, dependency versions, whether the pack is held/worn/placed, a minimal reproduction, and the relevant log excerpt. Share a disposable reproduction world only if needed; never include account tokens or private server credentials.
