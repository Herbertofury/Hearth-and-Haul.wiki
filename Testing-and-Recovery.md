# 🔬 Testing and Recovery

[← Home](Home) · [Roadmap](Roadmap) · [Compatibility](Compatibility)

## Evidence has a scope
| Evidence | Establishes | Does not establish |
| --- | --- | --- |
| Archive checksum | Exact recovered bytes match the recorded identity | Correct gameplay |
| Clean build and reobfuscation | Named source compiles and packages | Client/server compatibility |
| Dedicated server startup | Artifact loads in that environment | Rendering or interaction correctness |
| Native renderer scene | Actual Minecraft renders tested assets | Worn/placed behavior inside a world |
| Integrated-world gameplay | Recorded interactions work in that setup | Every dependency combination |
| Save/reload and multiplayer tests | Exercised persistence and ownership flows work | Unbounded no-loss guarantees |

## Recovered historical identities
The stored FINAL manifest identifies these original Backpacks 2.0.2.4 artifacts. Preserve their names and checksums; record independent recomputation separately.

- JAR: `252e83b9f7fbe20fd15a4de047d4b02f1abcf87852dbbe7944beb386a85b1342`
- Source ZIP: `d5798b9031fcf69412d1d1c08ce1a0f562b8cdd68465c11b92cd0327549c2052`
- Evidence ZIP: `419e173a43af3b1a0559e179b021d54032580b51b9b5961b27a1dc0c8556e424`

The final stored record is newer than the intermediate Candidate 2 chat checkpoint. Do not substitute an intermediate artifact simply because its chat is easier to find. Preserve authorship and original licensing/asset notices.

## Fresh recovery gate
- [ ] Record source revision, JAR hash, byte size and exact dependency versions.
- [ ] Build using recovered instructions and supported Java.
- [ ] Reach dedicated-server ready state, save and shut down cleanly.
- [ ] Enter an isolated QA world in a native Minecraft client.
- [ ] Inspect Bee wings and Warden antennae in held, worn and placed contexts.
- [ ] Inspect Warden/Creaking emissive details in bright and dark scenes.
- [ ] Exercise crafting, locator, naming, pickup and Creative placement identity.
- [ ] Verify inventory contents, upgrades and ownership survive save/reload and transitions.
- [ ] Exercise multiplayer and relevant Sophisticated/Curios integrations.
- [ ] Capture genuine screenshots with exact artifact and context recorded.

These boxes describe fresh recovery validation, not a claim that historical work was never tested.

## Compact, useful proof
Prefer text logs, structured test results, hashes and curated native screenshots. Keep reusable toolchains in their canonical location. Do not commit caches, game libraries, credentials, private-storage IDs or copied runtime profiles. Preserve the last known-good recovery path until replacement tests pass.

## Publication
Separate recovered artifacts from newly branded builds. A metadata rename changes the hash and needs a new receipt. Check off roadmap items only with implementation and evidence, and keep repository docs and wiki aligned.
