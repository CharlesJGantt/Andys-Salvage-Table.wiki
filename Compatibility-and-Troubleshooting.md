# Compatibility and Troubleshooting

## Compatibility

- Minecraft Bedrock **1.26.30 or newer**
- Both the Behavior Pack and the Resource Pack must be active
- Standard graphics and Vibrant Visuals/PBR
- Single-player, multiplayer, Realms, and compatible Bedrock servers
- No cheats, commands, experimental toggles, or required dependencies
- Achievement-friendly — both packs declare themselves as add-ons, so worlds keep achievements enabled
- Works in every dimension

**Andy's Disenchanting Pillar** — fully compatible, and the two are designed to be used together. They override different vanilla screens, so neither interferes with the other.

**Add-ons that add craftable items** — their items are not salvageable unless that add-on registers its recipes, which is a deliberate opt-in on their side. Nothing breaks either way; unregistered items are simply declined by name.

**Add-ons that override the chest screen** — this add-on adds to `chest_screen.json` conditionally rather than replacing it, so other packs' container screens are left intact. An add-on that replaces that file wholesale may break this one's interface; if the salvage screen looks like a plain chest, that is the likely cause.

## Troubleshooting

### The Salvage Table doesn't appear in the creative menu or recipe book

- Confirm the Behavior Pack is active in the world, not just imported
- Confirm the Resource Pack is also active — the block has no texture without it
- The recipe unlocks once you have a Grindstone or a Stonecutter

### Nothing happens when I use the table

- Confirm both packs are active on the world, and that you left and reopened the world after activating them
- A world owner can switch the add-on off entirely, or switch off hand salvaging on its own. Ask whoever runs the world to check the Salvage Table's world settings
- If the world is set to operators only, only operators can use a table

### My item goes in but the materials grid stays empty

- Hover the gold Recovery % icon; it always says why
- Most often **not enough for one batch** — a recipe that makes sixteen needs sixteen before anything comes back
- Next most often a protection: the item is enchanted, renamed, or a container such as a Shulker Box

### An enchanted item is refused

- That is the default, because salvaging returns materials only and would destroy the enchantments
- Use a Disenchanting Pillar first to keep them, then salvage the bare item
- Or, if the enchantments don't matter to you, a world owner can allow enchanted salvaging in the Salvage Table's world settings

### The automation isn't running

- A container **directly below the table is required**. Without one the machine will not start
- Check the status line at the top of the settings menu — *Output blocked* means the container below cannot take the whole result
- Check the machine's **Automation** toggle, and whether a world owner has switched automation off for the world
- If the redstone mode is *Runs only while powered*, it is waiting for a signal

### Powering the table stops my hoppers

- A powered hopper stops moving items, and dust led into the table powers the hopper under it too
- Use a repeater aimed at the table, or run the signal through a solid block first
- Or use *Runs when unpowered*, which avoids the problem entirely — normal running is unpowered, so nothing is ever locked

### I can't place a hopper against the table

- Crouch with the block in hand. The first crouch-click primes the table and does nothing visible; the next few seconds place normally
- Punching the table once does the same thing

### Items I expect to be salvaged end up in the reject chest

- Open **Recent rejections** in the settings menu — it lists the last eight refusals with the reason for each
- Check the machine's filter preset, and its **Item exceptions** lists
- Check whether a world owner has switched that whole category off for the world

### The output chest fills much faster than the input empties

- Expected. One item often becomes several going back — a Crafting Table becomes three planks, a Chest becomes six. Size the output for the expansion rather than for the input

### Two copies of the add-on are installed

- Open the world's pack list and check for two copies of the Behavior Pack or Resource Pack at different versions
- Remove or deactivate the older copy, then completely leave and reopen the world

## Reporting problems

Include:

- Salvage Table version
- Exact Minecraft Bedrock version and platform
- Standard or Vibrant Visuals graphics
- Single-player, multiplayer, Realm, or server
- Active Behavior and Resource Pack order
- Which Salvage Table settings differ from the defaults
- Exact reproduction steps and any messages shown
- Screenshots or video
- Relevant Content Log entries
- Whether the issue repeats in a new backed-up test world with other add-ons disabled
