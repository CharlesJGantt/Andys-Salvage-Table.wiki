# Automation and Farms

A Salvage Table works as a machine with no extra parts. Feed it with hoppers or chests, collect materials underneath, and anything it will not process leaves through a side so it can never jam.

This page is about **building a farm**. For the write-up of each individual menu item — what every button does, why and when to use it, and a suggested starting value — see [Features and Configuration](Features-and-Configuration). For the world-wide limits an operator can impose on every machine at once, see the [Admin and Operator Guide](Admin-and-Operator-Guide).

## The face layout

Every face has a job, and the layout follows the direction the table was placed.

| Face | Job |
| --- | --- |
| **Bottom** | Salvaged materials come out here. **Required** — without a container below, the machine will not run |
| **Reject side** | Anything the table will not process leaves here. Right by default; switchable to left |
| **Top, front, back, and the remaining side** | Inputs. Any container on these is drained |

**Four of the six faces take input**, so in practice you can feed the table from wherever is convenient.

**The table is not a container**, so a hopper cannot push into it — it doesn't need to. Point a hopper at the table and it simply holds items; the table drains it. That is the intended arrangement.

## Show me which side is which

Crouch with an empty hand and use the table → **Show which side is which**. The table marks its own faces in particles for a couple of seconds:

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/showing-side-identification-particles.jpg" alt="Particle markers on every face of a Salvage Table" width="700">
</p>

- **Green sparkles** — items go in here
- **White** — salvaged materials come out (the bottom)
- **Flame** — the reject side

Changing the reject side does the same thing automatically, so you can see the change on the block rather than just reading it in a menu.

## Building against the table

Crouch with a block in hand and you build, exactly as with any vanilla workstation. Crouch with an **empty** hand and you get the settings menu instead.

One quirk worth knowing: the first crouch-click against a table primes it and does nothing visible, and every click for the next few seconds places normally. Punching the table once does the same thing. This is because the table's interaction area has to step aside before a placement can reach the block behind it.

## A minimal farm

1. Place the Salvage Table.
2. Put a **chest or hopper directly underneath** it. This is required.
3. Put a **hopper or chest on any input face**, pointing into the table if it is a hopper.
4. Put a **chest on the reject side** so refused items have somewhere to go.
5. Drop items into the input. That's it.

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/salvage-table-in-world.jpg" alt="A complete Salvage Table farm: input hopper, output chest below, reject chest to the side" width="700">
</p>

**Size the output for expansion, not for the input.** One item often becomes several going back — a Crafting Table becomes three planks, a Chest becomes six. Two rows of crafting tables produce six rows of planks. A single chest underneath will fill long before a double chest of input drains.

## Speed

| Speed | Rate |
| --- | --- |
| Slow | One salvage every 2 seconds |
| Normal | One per second |
| Fast | Two per second |
| Very Fast | Four per second |

One *batch* is processed per step, not a whole stack — so a stack of 64 Crafting Tables takes 64 steps. At Normal that is just over a minute; at Very Fast, sixteen seconds.

A world owner sets a ceiling with `max_speed`, so a busy server can cap every machine at once.

**Suggested starting settings:** Normal. Move to Very Fast only when you have a farm that genuinely produces faster than one item per second.

## Filters

Each table filters independently.

| Preset | Accepts |
| --- | --- |
| **All Safe Items** | Everything with a recipe that passes the safety checks |
| **Equipment Only** | Armor, tools, weapons |
| **Damaged Equipment Only** | The same, but pristine gear passes through untouched |
| **Blocks and Components** | Blocks, redstone, transport, storage, utility |
| **Blocks Only** | Blocks |
| **Custom** | Pick categories individually |

Beyond presets there are **Item exceptions** — an allow list and a deny list of specific item ids. An allow-listed item skips the category filter entirely, which is how you build a table that takes exactly one thing.

**A worked example — a gold farm.** Piglin drops are gold nuggets, gold ingots, rotten flesh, and golden gear. Set the filter to **Equipment Only** and you get: gear salvaged, nuggets and ingots rejected as *category filtered*, rotten flesh rejected as having no recipe. Note that enchanted swords will also reject while enchanted-item protection is on, which for a gold farm is usually what you want — feed the reject chest to a Disenchanting Pillar.

**Suggested starting settings:** All Safe Items. Narrow it only once you know what you are feeding in.

## Rejected items

Anything the table will not process leaves through the reject side, untouched — enchantments, names, and durability intact.

The order is: the container on the reject side first; if there is none or it is full, thrown out dropper-style (if `allow_eject` is on); and if neither works, the item is left exactly where it was and the machine moves on to the next slot. **A rejected item can slow a farm down but can never jam it.**

**Sub-batch amounts are not rejected.** Fifteen Rails are not "refused", they are "not enough yet" — they stay in the input and wait for a sixteenth. Only things that can never be processed leave through the reject side.

**Recent rejections** in the settings menu lists the last eight refusals with the item and the reason. It is the fastest way to work out why something is not being taken.

## Redstone

| Mode | Behavior |
| --- | --- |
| **Ignore redstone** | Default. Runs whenever it has work |
| **Runs when unpowered** | A signal is a kill switch |
| **Runs only while powered** | Nothing happens until a signal arrives |

**Wiring matters.** Power the table with a **repeater aimed at it**, or run the signal **through a solid block** first. Redstone dust led straight into the table powers the hopper underneath it as well, and a powered hopper stops moving items.

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/salvage-table-powered-with-repeater.jpg" alt="A repeater aimed at the Salvage Table, which powers it without locking the hopper" width="700">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/CharlesJGantt/Andys-Salvage-Table/main/images/salvage-table-powered-through-solid-block.jpg" alt="A redstone signal carried through a solid block into the Salvage Table" width="700">
</p>

**"Runs when unpowered" avoids the issue entirely** and is the better kill switch: normal operation is unpowered so nothing is ever locked, and the signal only arrives when you want everything to stop anyway.

Redstone only gates automation. **Salvaging by hand always works**, even on a table paused by redstone.

**Suggested starting settings:** Ignore redstone until you want a switch, then Runs when unpowered with a lever on the table.

## Status

The settings menu shows what the machine is doing:

| Status | Meaning |
| --- | --- |
| Idle | Nothing to do |
| Processing | Working |
| Output blocked | The container below cannot take the whole result. Nothing is consumed; it waits |
| No output container below | There is nothing under the table |
| Paused by redstone | The redstone mode says no |
| Automation off | Switched off on this machine |
| Turned off for this world | A world setting has disabled it |

## Guarantees

- **Nothing is consumed before its destination is checked.** If the container below cannot take the whole result, the table pauses with the input untouched. There is no partial salvage.
- **No duplication and no loss.** The input is consumed exactly once per result paid out.
- **Comparators cannot read a Salvage Table.** When the chest below fills, the machine pauses on *Output blocked* and waits rather than spilling anything.
