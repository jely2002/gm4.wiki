# Config.yml
This file contains all the settings for Gamemode 4. All settings are ordered per module. You have the option to disable a modules as well.

**Config.yml**
```yaml
Advancements:
  enabled: true
BetterArmorStands:
  enabled: true
CustomCrafter:
  enabled: true
  StandardCrafting: true   # Set to true to enable Gamemode 4 crafting
  RecordCrafting: true   # Set to true to enable record crafting
DesireLines:
  enabled: true
  max: 50
  amount: 2
EndermanSupportClass:
  enabled: true
HeartCanisters:
  enabled: true
InkSpittingSquid:
  enabled: true
SpeedPaths:
  enabled: true
  pathBlock: GRASS_PATH   # Set the path block that gives you speed.
  speedFactor: 1  # The amount of speed you receive
BatGrenades:
  enabled: true
WeightedArmour:
  enabled: true
  weight:  #Here you can change the armor weight for this module.
    leather:
      boots: 1
      leggings: 2
      chestplate: 3
      helmet: 1
    chain:
      boots: 1
      leggings: 4
      chestplate: 5
      helmet: 2
    gold:
      boots: 1
      leggings: 3
      chestplate: 5
      helmet: 2
    iron:
      boots: 2
      leggings: 5
      chestplate: 6
      helmet: 2
    diamond:
      boots: 3
      leggings: 6
      chestplate: 8
      helmet: 3
```