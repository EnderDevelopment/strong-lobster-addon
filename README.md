# Cold-Proof Lobster Add-on for Minecraft Bedrock Edition

A Minecraft Bedrock Edition add-on that introduces a custom lobster mob built as a behavior pack and resource pack pair. The lobster is a cold-proof, water-loving creature: it has zero freezing sensitivity, so it never suffers freezing damage or movement slowness from cold blocks such as powder snow, and its breathing system lets it breathe both air and water, meaning it can never take drowning damage underwater. The entity spawns naturally in ocean biomes, walks on land, swims freely, and behaves like a peaceful ambient animal. The add-on requires no experimental toggles and uses standard Bedrock entity format files, making it easy to drop into any world.

## Install

1. Download the add-on files for this project: `ColdProofLobster_BP` (behavior pack) and `ColdProofLobster_RP` (resource pack).
2. Package both folders into a single `.mcaddon` file (a zip archive containing both pack folders, renamed with the `.mcaddon` extension), or install each folder's contents as separate `.mcpack` files.
3. Open the `.mcaddon` file on any device running Minecraft Bedrock Edition (Windows, Android, iOS, consoles via marketplace-compatible import). Minecraft will import both packs automatically.
4. Create or edit a world and enable both the Cold-Proof Lobster behavior pack and resource pack in the world's pack settings.
5. Note: add the lobster texture as `textures/entity/lobster.png` and the lobster geometry (referenced as `geometry.lobster`) to the resource pack. Without these assets the lobster will render invisible in game.

## Use

1. Launch a world with both packs enabled.
2. Lobsters spawn naturally on the surface of ocean biomes in groups of 1 to 3.
3. To spawn one manually, enable cheats and run `/summon enderdev:lobster`.
4. Watch it walk on land, swim underwater without drowning, and remain unaffected by freezing slowness or damage from cold blocks.
5. The lobster is persistent (it does not despawn), resists knockback slightly, and drops no loot when killed.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/f24d9251-8e44-445c-960b-4e2969148087?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=f24d9251-8e44-445c-960b-4e2969148087
