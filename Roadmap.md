# 🧭 Roadmap

[← Home](Home) · [Compatibility](Compatibility) · [Testing and Recovery](Testing-and-Recovery)

## 1. Preserve the foundation
- [x] Find the original backpack development chats and stored Drive reports.
- [x] Establish the dedicated Hearth and Haul repository and wiki.
- [ ] Reconcile the exact latest source, JAR, evidence bundle and checksums; publish a clean source tree with original notices.
- [ ] Reproduce the documented build and native client/server checks against a named artifact.
- [ ] Update public branding without changing existing registry IDs or losing inventories.

## 2. Sophisticated, together
**Goal:** full compatibility with Sophisticated Backpacks and Sophisticated Storage.
- [ ] Maintain a versioned compatibility matrix rather than a blanket works-with-everything claim.
- [ ] Exercise storage upgrades, filters, sorting, automation, worn/placed interactions and persistence.
- [ ] Verify inventory identity across pickup, placement, creative mode, death, disconnects and restarts.
- [ ] Test multiplayer ownership and simultaneous access; prevent duplication and item loss.
- [ ] Document optional dependencies and useful failure messages for missing/incompatible versions.

## 3. Packs with personality
Recovered work already includes Bee, Warden and Creaking-themed rendering. New variants should build on that work, not replace it with a generic model.
- [ ] Revalidate existing models in hand, worn and placed, in bright and dark scenes.
- [ ] Design additional fun mob variants with distinct silhouettes, animations and readable storage states.
- [ ] Keep any special abilities configurable and multiplayer-safe.
- [ ] Capture a genuine in-game variant gallery after native QA.

## 4. A home you can carry
**Planned experience:** enter your backpack and find a persistent, buildable little world inside.
- [ ] Define interior ownership, entry/exit rules and a reliable return destination.
- [ ] Preserve builds and inventory through save/reload, dimension travel and server restarts.
- [ ] Make entry safe if the carrier moves, disconnects, dies or drops the pack.
- [ ] Handle nested backpacks explicitly; prevent recursion, item duplication and unreachable players.
- [ ] Support guest permissions and concurrent occupants without stranding anyone.
- [ ] Integrate Sophisticated storage sensibly with interior access and automation.
- [ ] Measure chunk-loading, memory and tick costs; make limits visible and configurable.

## Definition of done
Check off a task only when the matching implementation and evidence exist. A passing compilation is not an in-game test; a historical report is not a fresh rerun. Keep this wiki, repository documentation and issue checklists aligned as each milestone lands.
