This page will cover formats in which configuration sections take.

When defining these sections, each takes a set of properties. Make sure you include all the required ones when declaring one.

## Potions

| Property name | Property type | Description | Required |
|--|--|--|--|
| Type | String | [The potion effect type.](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XPotion.java#L62) | Yes |
| Duration | Integer| The duration of the potion in ticks. 20 ticks = 1 second. Set to -1 to make it permanent. | Yes |
| Amplifier | Integer | The potion amplifier, starting from 0. | Yes |

```yml
Type: absorption
Duration: 300
Amplifier: 0
```

## Item
| Property name | Property type | Description | Required |
|--|--|--|--|
| Type | String | [The item type](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XMaterial.java#L69) | Yes |
| DisplayName | String | The item's display name. Accepts color codes | No|
| Lore | List of strings | The item's lore. Accepts color codes | No | 
| Amount | Integer | The item amount. Defaults to 1 | No |
| Enchantments | Map of [enchantments](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XEnchantment.java#L56) to integers | The item enchantments | No |
| ItemFlags | List of strings | [The item flags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) | No |
| Skull | UUID String | The UUID of the player's skull | No |
| Unbreakable | true/false | Whether is the item unbreakable or not | No |

```yml
Type: blaze_rod
Amount: 1
Enchantments: 
  luring: 1 # Add a fancy glow effect
DisplayName: '&6Inferno'  
Lore:  
 - ''  
 - '&eClick to shot a fireball!'  
ItemFlags: 
 - hide_enchants
Unbreakable: false  
```

## Slot Item
| Property name | Property type | Description | Required |
|--|--|--|--|
| Type | String | [The item type](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XMaterial.java#L69) | Yes |
| Slot | Integer | [The slot in the inventory. Start from 0](https://bugs.mojang.com/secure/attachment/61101/Items_slot_number.jpg). Set to `-1` to use the first empty slot.| Yes
| DisplayName | String | The item's display name. Accepts color codes | No|
| Lore | List of strings | The item's lore. Accepts color codes | No | 
| Amount | Integer | The item amount. Defaults to 1 | No |
| Enchantments | Map of [enchantments](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XEnchantment.java#L56) to integers | The item enchantments | No |
| ItemFlags | List of strings | [The item flags](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html) | No |
| Skull | UUID String | The UUID of the player's skull | No |
| Unbreakable | true/false | Whether is the item unbreakable or not | No |

```yml
Type: blaze_rod
Slot: 0 # First slot in the hotbar
Amount: 1
Enchantments: 
  luring: 1 # Add a fancy glow effect
DisplayName: '&6Inferno'  
Lore:  
 - ''  
 - '&eClick to shot a fireball!'  
ItemFlags: 
 - hide_enchants
Unbreakable: false  
```
