
### Understanding the Example Lootbox Configuration

The example YAML configuration defines how to set up lootboxes and their rewards in the plugin. Here's a breakdown of the key components:

#### Lootbox Configuration:

```yaml
item:
  material: CHEST  # Material of the lootbox
  name: "&r&cExample Lootbox"  # The display name of the lootbox (supports color codes)
  lore:
    - "&r&7This is an example lootbox"  # A list of lore (description) for the lootbox
```

- **material:** The type of the lootbox (e.g., CHEST, DISPENSER, etc.).
- **name:** The name displayed for the lootbox, which supports color codes (`&r`, `&c`, etc.).
- **lore:** A list of lore lines that will be shown when the lootbox is inspected (also supports color codes).

#### Animation Configuration:

```yaml
animation:
  type: 0  # Type of animation (0 for no animation, 1 for shuffle, etc.)
  settings:  # Settings depend on the animation type
    message: "&r&dMartian&fLootbox&8 | &r&6&l* &e&l{AMOUNT}x {ITEM}"  # The message format displayed during the animation
    broadcast:
      enable: true  # Whether to broadcast the lootbox opening event
      header: '&r&e&l(!) &e{PLAYER} has just opened the &c&lExample Lootbox &eand has gotten'
      message: '&r&6&l* &e&l{AMOUNT}x {ITEM}'  # The broadcast message format
    sound:
      start: random.click  # Sound effect when the lootbox animation starts
      prize: player.levelup  # Sound effect when the prize is revealed
    skippable: false  # Whether the animation can be skipped
```

- **type:** The animation type (e.g., 0 for no animation, 1 for shuffle animation, etc.).
- **settings:** Customizable settings specific to the animation type, such as the message format, broadcast settings, sound effects, and whether the animation can be skipped.

#### Reward Configuration:

```yaml
rewards:
  - item: diamond  # The item you want to give (diamond in this case)
    amount: 1  # The amount of the item to give
  - item: diamond_sword  # The item you want to give (diamond sword)
    name: "&r&cDiamond Sword"  # The display name for the item (supports color codes)
  - item: diamond_helmet  # Another example item
    name: "&r&cDiamond Helmet"  # The display name for the item
    amount: 1  # The amount of the item
    enchantments:  # Enchantments to apply to the item
      - enchant: "protection"  # Enchantment type
        level: 4  # Enchantment level
  - item: paper  # A different item (e.g., a bank note)
    amount: 1  # Amount of the item
    name: "&r&cBank Note"  # Custom name for the bank note
    lore:  # Lore (description) for the bank note
      - "&r&7Right click to claim!"
    nbt:  # NBT data (e.g., custom tags)
      tag: "banknote"  # Custom tag
      value: 1000  # The value associated with the banknote
```

- **item:** Specifies the item type (e.g., `diamond`, `diamond_sword`, etc.).
- **amount:** Specifies how many of the item to give.
- **name:** The display name of the item (supports color codes).
- **lore:** A list of lore (description) lines for the item (also supports color codes).
- **enchantments:** A list of enchantments to apply to the item.
  - **enchant:** The enchantment type (e.g., "protection", "sharpness", etc.).
  - **level:** The level of the enchantment.
- **nbt:** NBT data (e.g., custom tags and values).

