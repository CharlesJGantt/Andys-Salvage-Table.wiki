# Making Your Add-on Compatible

**This page is for add-on developers.** If you are a player, the short version is: items from another add-on only salvage if that add-on's developer has added support, and there is nothing you can do from your side. You can ask them to — it takes about ten lines and costs them nothing.

## What you must do

Five steps, once, in your Behavior Pack's script.

1. **Decide which of your craftable items should be salvageable.** Anything a player crafts is a fair candidate. Anything they find, mine, or are given is not — there is no recipe to reverse.
2. **Write down each item's full original recipe**, exactly as it is crafted, and how many the recipe produces at once.
3. **Pick a category and a tier** for each item. The category is what a world owner switches on and off; the tier chooses the recovery rate.
4. **Send an `andy_salvage:register` scriptevent** when your world loads. One message holds about 15 recipes; past that, split them across several sends.
5. **Verify it took** with `/scriptevent andy_salvage:status`.

That is the whole contract. There is no dependency to declare, no manifest change, no file to ship, and nothing for the player to configure. They install both add-ons and it works.

## Why it has to be opt-in

Andy's Salvage Table reverses crafting recipes. It ships Minecraft's own, but it cannot see yours — **Bedrock's Script API gives a script no way to read recipes at all.** Not another pack's, and not Minecraft's either; that is why this add-on extracts the vanilla recipes at build time and bakes them in.

There is no recipe registry, no crafting event among the seventy the API defines, and no way to read another pack's files. So your items are invisible to the table unless you say what they are made of.

## The short version

```js
import { system, world } from "@minecraft/server";

const SALVAGE_RECIPES = {
  pack: "My Add-on",
  items: [
    {
      id: "mypack:ruby_sword",
      ingredients: [["mypack:ruby", 2], ["minecraft:stick", 1]],
      batch: 1,
      category: "weapons",
      tier: "diamond"
    }
  ]
};

world.afterEvents.worldLoad.subscribe(() => {
  try {
    system.sendScriptEvent("andy_salvage:register", JSON.stringify(SALVAGE_RECIPES));
  } catch {
    // Andy's Salvage Table is not installed. Nothing to do; carry on.
  }
});
```

**Wrap the send and never wait for an acknowledgement.** If the Salvage Table is not installed there is no subscriber, nothing listens, and nothing happens — sending it is safe either way, so you do not need to detect whether it is present. There is no reply to read.

Send it on **every** world load. Registrations are not saved (see [Things worth knowing](#things-worth-knowing)).

That example sends one recipe. If your add-on has more than about fifteen, read [Sending more than about 15 recipes](#sending-more-than-about-15-recipes) before you write the send yourself.

## The payload

The message is JSON with two top-level fields.

| Field | Required | Meaning |
| --- | --- | --- |
| `pack` | no | Your add-on's name, for the operator readout and the content log. Trimmed to 64 characters. Defaults to "an unnamed add-on" |
| `items` | yes | The list of mappings. About 15 fit in one message; split larger catalogs across several sends |

Each entry in `items`:

| Field | Required | Type | Meaning |
| --- | --- | --- | --- |
| `id` | **yes** | string | The item being salvaged. Must be namespaced, must be a real item in that world, and must not be a `minecraft:` item |
| `ingredients` | **yes** | array | What the recipe consumed, as `[id, count]` pairs |
| `batch` | no | integer | How many the recipe produces at once. Defaults to `1` |
| `category` | no | string | Defaults to `utility` |
| `tier` | no | string | Defaults to `basic` |

### Limits

Every one of these is enforced. An entry that breaks one is refused; the entries beside it are unaffected.

| Limit | Value |
| --- | --- |
| Ingredients per recipe | 1 to 9 — what a crafting grid can physically express |
| Ingredient count | Whole number, 1 to 64 |
| `batch` | Whole number, 1 to 64 |
| Registered items, all add-ons combined | 4000. Past that the rest of the message is refused |
| Rejection reasons reported per message | The first 20 |
| **Characters per scriptevent message** | **2048** — a Bedrock limit, not ours. About 15 typical recipes. See [Sending more than about 15 recipes](#sending-more-than-about-15-recipes) |

## Getting `ingredients` and `batch` right

**Send the recipe exactly as it is crafted. Do not subtract anything for the loss.** The Salvage Table applies the recovery rate itself, and scales it by the item's remaining durability where the item has any.

`batch` is the recipe's **output count**, and it is the field people get wrong. Sixteen Glass Panes come from six Glass, so a pane's entry is:

```js
{ id: "mypack:tinted_pane", ingredients: [["mypack:tinted_glass", 6]], batch: 16 }
```

Not `batch: 1`, and not six-divided-by-sixteen in the ingredients. Getting this wrong is the one mistake that unbalances a world — and it also decides how many a player needs before anything comes back at all, since the table will not process less than one whole batch.

If your recipe is shapeless or shaped makes no difference; only what it consumed and how many it produced.

## Choosing a category

The category is what a world owner switches on and off, so put your item where a player would expect to find it.

| Category | For |
| --- | --- |
| `armor` | Helmets, chestplates, leggings, boots, horse armor |
| `tools` | Pickaxes, axes, shovels, hoes, shears, and similar |
| `weapons` | Swords, bows, crossbows, tridents, shields |
| `blocks` | Crafted building blocks |
| `redstone` | Repeaters, pistons, observers, and other components |
| `transport` | Rails, boats, minecarts |
| `storage` | Chests, barrels, and other containers |
| `utility` | The catch-all: decorative items, lanterns, frames, anything else |

## Choosing a tier

The tier picks the recovery rate. **Choose the one matching the most valuable thing your recipe consumes**, not the item's own rarity.

| Tier | Default rate | Use when the recipe consumes |
| --- | --- | --- |
| `basic` | 75% | Wood, stone, everyday materials |
| `component` | 75% | Redstone, quartz, lapis, emerald, or similar |
| `copper` | 50% | Copper |
| `iron` | 50% | Iron |
| `gold` | 50% | Gold |
| `diamond` | 30% | Diamond |
| `netherite` | 25% | Netherite |

A world owner can change any of these rates, and can switch `netherite` off entirely — it is off by default. If you tier an item as `netherite`, expect it to be unsalvageable in most worlds.

## What gets refused, and why

Everything is validated, because it arrives from a pack the Salvage Table did not write. A refusal is written to the content log under your `pack` name.

- **The id, or any ingredient id, is not a real item in that world.** This is the most common one. A typo would otherwise break the whole salvage at payout time rather than just that one output, so it is caught up front.
- **The id is a `minecraft:` item.** Vanilla is not up for grabs; one add-on quietly changing what a Diamond Sword is worth in every world it is installed in is not something a player could see or diagnose. **Ingredients may be vanilla** — only the item being registered may not be.
- **An id is not namespaced.** Both the item id and every ingredient id need a `namespace:name` form.
- **The id is already registered by a different add-on.** First claim wins, because letting the later one overwrite would make the outcome depend on pack order, which nobody can inspect.
- **A count, `batch`, `category`, or `tier` is outside its range**, or is not a whole number where one is required.

A bad entry never discards the good ones beside it.

## Things worth knowing

- **Registrations are not saved.** They live in memory and are rebuilt from your message on every world load. Uninstalling your add-on removes its mappings cleanly, and an update to it takes effect immediately. Send them every load; do not send once and assume they persist.
- **Re-registering your own items is not a conflict.** Sending the same list every load is exactly what is expected, and re-sending updates the entry.
- **Registration needs no permission.** It arrives at world load where there is no player to check, so it is deliberately open. It can only ever add a mapping for an item that is not vanilla and not already claimed.
- **A world owner can refuse add-on recipes** with a single toggle, without uninstalling anything. If your items report "Add-on recipes are off in this world", that is the world's choice, not a failure on your side.
- **Safety protections still apply.** An enchanted or renamed instance of your item is protected exactly like a vanilla one, whatever you registered.
- **Registrations accumulate across messages**, so splitting a large catalog over several sends is expected and safe.

## Sending more than about 15 recipes

**Bedrock caps a scriptevent message at 2048 characters.** That is the limit on the message itself, not something Andy's Salvage Table imposes, and it is the one practical constraint on this whole contract.

A typical recipe entry is about 130 characters of JSON, so **one message holds roughly 15 recipes**. If your add-on adds more craftable items than that, you must split them across several messages.

Registrations accumulate, so splitting costs you nothing — send as many messages as you need.

**The failure mode is worth knowing**, because it does not point at the real cause: an over-long message does not arrive intact, so the Salvage Table cannot parse it and logs *"a salvage registration was not valid JSON and was ignored"*. Your JSON is fine; the message was too long. If you see that line and your syntax is correct, this is why.

This helper splits the list for you. Paste it as-is:

```js
import { system, world } from "@minecraft/server";

const LIMIT = 2000; // a little under Bedrock's 2048, for headroom

function registerSalvageRecipes(pack, items) {
  const send = (batch) => {
    if (batch.length === 0) return;
    try {
      system.sendScriptEvent("andy_salvage:register", JSON.stringify({ pack, items: batch }));
    } catch {
      // Andy's Salvage Table is not installed. Nothing to do.
    }
  };

  let batch = [];
  for (const item of items) {
    const candidate = batch.concat([item]);
    if (batch.length > 0 && JSON.stringify({ pack, items: candidate }).length > LIMIT) {
      send(batch);       // flush what fits
      batch = [item];    // start the next message with this one
    } else {
      batch = candidate;
    }
  }
  send(batch);
}

world.afterEvents.worldLoad.subscribe(() => {
  registerSalvageRecipes("My Add-on", MY_SALVAGE_RECIPES);
});
```

It keeps every message under the limit, sends them in order, and never drops or repeats an entry. A catalog of 300 recipes goes out as about 20 messages.

## Verifying it worked

Run this in game or from a server console:

```
/scriptevent andy_salvage:status
```

The reply includes a line counting what loaded, and names each add-on that registered:

```
Salvage recipes loaded: 909 + 12 from other add-ons
Add-on recipes: My Add-on (12) | allowed: on
```

If your add-on is missing from that line, or the count is lower than you sent, the content log has a line per refusal explaining which entry failed and why. A player can also hold one of your items and check that the salvage screen offers a result.

## Licensing

You are describing your own recipes to another add-on at runtime. Nothing of yours is copied into Andy's Salvage Table, redistributed, or stored anywhere outside the player's own world.
