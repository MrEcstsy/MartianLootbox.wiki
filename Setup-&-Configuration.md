The plugin is simple to configure, with lootboxes stored in the `lootboxes` folder inside your plugin's data directory. Each lootbox is defined by a `.yml` file, where you can customize rewards, animations, and other settings.

### Example Lootbox Configuration:

```yaml
item:
  material: CHEST # Material of the lootbox
  name: "&r&cExample Lootbox"
  lore:
    - "&r&7This is an example lootbox"
animation:
  type: 0 # Type of animation of the lootbox
  settings: # Settings will vary depending on the animation type
    message: "&r&dMartian&fLootbox&8 | &r&6&l* &e&l{AMOUNT}x {ITEM}"
    broadcast:
      enable: true
      header: '&r&e&l(!) &e{PLAYER} has just open the &c&lExample Lootbox &eand has
        gotten'
      message: '&r&6&l* &e&l{AMOUNT}x {ITEM}'
    sound:
      start: random.click
      prize: player.levelup
    skippable: false
    reward-preview:
      enable: true
      items:
        filler: "BLACK_STAINED_GLASS_PANE"
        name: " "
        navigation:
          back:
            material: "RED_DYE"
            name: "&r&c&lBack"
            lore:
              - "&r&7Click to go back"
          next:
            material: "GREEN_DYE"
            name: "&r&a&lNext"
            lore:
              - "&r&7Click to go next"

rewards:
  - item: diamond
    amount: 1
  - item: diamond_sword
    name: "&r&cDiamond Sword"
  - item: diamond_helmet
    name: "&r&cDiamond Helmet"
    amount: 1
    enchantments:
      - enchant: "protection"
        level: 4
  - item: paper
    amount: 1
    name: "&r&cBank Note"
    lore:
      - "&r&7Right click to claim!"
    nbt:
      tag: "banknote"
      value: 1000
  - item: gold_ingot
  - item: iron_ingot
  - item: oak_plank
  - item: dirt
  - item: grass_block
  - item: stone
  - item: cobblestone
  - item: obsidian
  - item: netherrack
  - item: end_stone
  - item: end_stone_brick
  - item: end_stone_brick_slab
  - item: stick
  - item: cobweb
  - item: sugar_cane
  - item: glowstone_dust
  - item: gold_nugget
  - item: iron_nugget
  - item: iron_block
  - item: gold_block
  - item: diamond_block
  - item: emerald_block
  - item: netherite_block
  - item: coal_block
  - item: redstone_block
  - item: lapis_block
  - item: lapis_lazuli
  - item: cactus
bonus-rewards: 
  - item: diamond_sword
    enchantments:
      - enchant: "sharpness"
        level: 6
```