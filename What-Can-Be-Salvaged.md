# What Can Be Salvaged

The catalog holds **909 recipes**, built from Minecraft's own crafting data rather than written by hand. Of every item Minecraft publishes a crafting recipe for, none is missing.

Everything that is not salvageable is not salvageable for a reason, and this page gives the reasons.

## The short answer

**If you crafted it at a Crafting Table, the Salvage Table can break it down.** Everything below is a consequence of that sentence.

## Cannot be salvaged — there is no recipe to reverse

- **Anything you don't craft.** Mined, found, dropped by a mob, or naturally generated: ores, coral, logs, leaves, Pottery Sherds, Shulker Shells, spawn eggs.
- **Anything made another way.** Smelted (Glazed Terracotta, most ingots), brewed, or transformed in the world — Concrete is Concrete Powder that got wet, not a crafted block.
- **Placed-block forms.** Double slabs and wall-mounted signs aren't items you hold; the item forms of those things do salvage.
- **Smithing-table upgrades**, with one exception: Netherite gear is handled deliberately and returns raw Netherite Scrap — never the ingot, the diamond tool, or the template.
- **Creative and technical blocks** — Command Blocks, Barriers, Structure Blocks.

**Weathered copper is an exception in your favor.** You cannot craft an Oxidized Copper Chain — you craft a Copper Chain and the weather does the rest — but the table salvages all 24 aged and waxed copper variants using their fresh form's recipe. Aging costs nothing and returns nothing.

## Cannot be salvaged — deliberately excluded

- **Banners, Suspicious Stew, and Maps.** The table cannot tell a red Banner from a blue one, so reversing the recipe would confidently hand back the wrong dye or the wrong flower. Being wrong is worse than declining.
- **Items from other add-ons**, unless that add-on adds support for it. See [Making Your Add-on Compatible](Making-Your-Add-on-Compatible).

**Dye is never returned.** A recipe that consumed a dye consumed it — the color is in the thing now. Salvaging a purple Bundle gives you the Bundle back, not the Bundle and a sachet of pigment.

## In the catalog, but refused right now

These are situational. The Recovery % readout always says which one applies.

| Refusal | What it means | How to change it |
| --- | --- | --- |
| **Not enough for one batch** | The recipe makes several at a time, so you need that many. Sixteen Rails come from six Iron and a Stick; fifteen Rails are worth nothing | Collect more. In a farm they wait in the input until there are enough |
| **Enchanted item protected** | Salvaging destroys enchantments | Use a Disenchanting Pillar first, or a world owner can allow it |
| **Renamed or described item protected** | The name and lore are lost when an item is broken down | A world owner can allow it |
| **Container is not empty** | Shulker Boxes and Bundles keep their contents in the item, and nothing can read what is inside | Empty it first, or a world owner can allow it |
| **Too damaged to recover anything** | Below the world's minimum condition, 5% by default | Lower `min_condition`, or accept it |
| **Nothing recoverable** | The rate rounds the whole result to zero. Common for badly worn gold and diamond gear | Raise that tier's rate |
| **High-value gear disabled** | Netherite is off by default; Diamond can be switched off | A world owner can allow each tier |
| **Category disabled** | That category is off for this machine or for the world | Change the machine's filter, or the world category setting |
| **Items from other add-ons can't be salvaged** | That add-on has not registered its recipes | Nothing a player can do; it is up to the other developer |

## Things players ask about

**Chest and Hopper Minecarts** salvage normally. They look like containers but the item never carries contents — breaking one drops its cargo into the world separately.

**Shulker Boxes and Bundles** are the real container items, and they stay protected by default in every color.

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/copper-lantern-salvage.jpg" alt="A Copper Lantern previewed in the Salvage Table" width="600">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/tuff-bricks-salvage.jpg" alt="64 Tuff Bricks previewed in the Salvage Table" width="600">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/cartography-table-salvage.jpg" alt="A Cartography Table previewed in the Salvage Table" width="600">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/cartography-table-salvage-show-percentage.jpg" alt="The same Cartography Table with its Recovery % breakdown" width="600">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/soul-flame-campfire-salvage.jpg" alt="A Soul Campfire previewed in the Salvage Table" width="600">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/soul-flame-campfire-salvage-showing-percentage.jpg" alt="The same Soul Campfire with its Recovery % breakdown" width="600">
</p>

**Compaction recipes are included.** A Diamond Block salvages into roughly two Diamonds — but a Crafting Table gives you all nine back for free. Check the preview before you do this; the table will not stop you.

**Happy Ghast Harnesses** salvage in all sixteen colors, returning Leather, Glass, and the matching Wool.

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/beacon-salvage.jpg" alt="A Beacon previewed in the Salvage Table" width="600">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/eye-of-ender-salvage.jpg" alt="An Eye of Ender previewed in the Salvage Table" width="600">
</p>

**A single Lead** cannot be salvaged because the recipe makes two. Two Leads can.
