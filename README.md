[readme.md](https://github.com/user-attachments/files/36181258/readme.md)
# Megingjord Carry Weight v1.0.0.0 (`MegingjordCarryWeight`)

A lightweight Valheim BepInEx plugin that scales the carry weight bonus of **Megingjord** (`BeltStrength`) based on its item quality level (`★1` through `★7`), designed to pair seamlessly with **RecipeManager** and **MeadWorks: Crafting**.

---

## Features

* **Quality-Scaled Carry Weight:** Automatically adjusts Megingjord's equipped carry weight bonus per upgrade level (defaulting to `+150` at Quality 1 up to `+450` at Quality 7).
* **Configurable Progression:** Customize the base bonus and per-level scaling in the BepInEx config file (`com.arrowsmith.megingjordcarryweight.cfg`).
* **Upgrade-Only Forge Integration:** Works cleanly with **RecipeManager** (`upgradeOnly: true`) so players must still obtain their base Quality 1 Megingjord from Haldor before upgrading it at a Forge up to `★7`—without cluttering the Craft tab.
* **Cross-Platform Ready:** Compatible with Windows PC, Linux dedicated servers, and Steam Deck.

---

## Default Carry Weight Scaling

| Quality Level | Megingjord Bonus | Total Carry Weight (Base 300) |
| :---: | :---: | :---: |
| **★1 (Base)** | `+150` | `450` |
| **★2** | `+200` | `500` |
| **★3** | `+250` | `550` |
| **★4** | `+300` | `600` |
| **★5** | `+350` | `650` |
| **★6** | `+400` | `700` |
| **★7** | `+450` | `750` |

---

## Requirements

* **BepInExPack Valheim**
* **RecipeManager** (by `MidnightsFX`) — required if you want to enable Forge upgrades past Quality 1 (`★2`–`★7`).

---

## Installation

### 1. Install the Plugin (`MegingjordCarryWeight.dll`)

Place `MegingjordCarryWeight.dll` into your `BepInEx/plugins/` folder on **both the client and dedicated server**:

* **Windows Client / Server:**
  `<ValheimDirectory>\BepInEx\plugins\MegingjordCarryWeight.dll`
* **Steam Deck / Linux:**
  `/home/deck/.local/share/Steam/steamapps/common/Valheim/BepInEx/plugins/MegingjordCarryWeight.dll`

*(If your server uses a plugin whitelist mod such as `ServerManager`, make sure `MegingjordCarryWeight.dll` is added to your allowed plugins list.)*

---

### 2. Configure RecipeManager (`Items.yaml` & `Recipes.yaml`)

To allow players to upgrade Megingjord up to **Quality 7** at the Forge without making it craftable from scratch, add the following entries to your **RecipeManager** config files (`BepInEx/config/RecipeManager/`).

> **Important for Dedicated Servers & Steam Deck:**
> * Place these configurations on **both the server and clients** (a dedicated server syncs its `Items.yaml` and `Recipes.yaml` entries to connected players).
> * File names and prefab names are **case-sensitive** on Linux/Steam Deck (`Items.yaml`, `Recipes.yaml`, `BeltStrength`, `GemstoneRed`).

#### `BepInEx/config/RecipeManager/Items.yaml`

Add under `itemAdditions:` at the bottom of `Items.yaml`:

```yaml
itemAdditions:
  MegingjordQuality7:
    action: Modify
    prefab: BeltStrength
    quality:
      maxLevel: 7
```

#### `BepInEx/config/RecipeManager/Recipes.yaml`

Add under `recipeModifications:` at the bottom of `Recipes.yaml` (if you already have a `recipeModifications:` header, paste `UpgradeMegingjord:` directly beneath it without duplicating the top header):

```yaml
recipeModifications:
  UpgradeMegingjord:
    action: Add
    prefab: BeltStrength
    recipeName: Recipe_BeltStrength_Upgrade
    craftedAt: forge
    minStationLevel: 2
    maxStationLevel: 7
    upgradeOnly: true
    enabled: true
    recipe:
      ingredients:
        - prefab: Iron
          craftCost: 0
          upgradeCosts: {2: 30}
        - prefab: Chain
          craftCost: 0
          upgradeCosts: {2: 5}
        - prefab: TrophyWraith
          craftCost: 0
          upgradeCosts: {2: 1}
        - prefab: Silver
          craftCost: 0
          upgradeCosts: {3: 30}
        - prefab: WolfPelt
          craftCost: 0
          upgradeCosts: {3: 10}
        - prefab: TrophyHatchling
          craftCost: 0
          upgradeCosts: {3: 2}
        - prefab: BlackMetal
          craftCost: 0
          upgradeCosts: {4: 30}
        - prefab: LinenThread
          craftCost: 0
          upgradeCosts: {4: 15}
        - prefab: TrophyGoblinBrute
          craftCost: 0
          upgradeCosts: {4: 1}
        - prefab: Carapace
          craftCost: 0
          upgradeCosts: {5: 30}
        - prefab: Eitr
          craftCost: 0
          upgradeCosts: {5: 15}
        - prefab: TrophySeekerBrute
          craftCost: 0
          upgradeCosts: {5: 1}
        - prefab: FlametalNew
          craftCost: 0
          upgradeCosts: {6: 30, 7: 45}
        - prefab: AskHide
          craftCost: 0
          upgradeCosts: {6: 15}
        - prefab: TrophyMorgen
          craftCost: 0
          upgradeCosts: {6: 1}
        - prefab: GemstoneRed
          craftCost: 0
          upgradeCosts: {7: 3}
        - prefab: TrophyFallenValkyrie
          craftCost: 0
          upgradeCosts: {7: 1}
```

---

## Upgrade Progression Overview

| Target Quality | Forge Level | Required Materials |
| :---: | :---: | :--- |
| **★2** | Level 2 | `30x Iron`, `5x Chain`, `1x Wraith Trophy` |
| **★3** | Level 3 | `30x Silver`, `10x Wolf Pelt`, `2x Drake Trophy` |
| **★4** | Level 4 | `30x Black Metal`, `15x Linen Thread`, `1x Fuling Berserker Trophy` |
| **★5** | Level 5 | `30x Carapace`, `15x Refined Eitr`, `1x Seeker Soldier Trophy` |
| **★6** | Level 6 | `30x Flametal`, `15x Asksvin Hide`, `1x Morgen Trophy` |
| **★7** | Level 7 | `45x Flametal`, `3x Bloodstone (GemstoneRed)`, `1x Fallen Valkyrie Trophy` |

---

## Configuration

After launching the game once with the mod installed, a configuration file is generated at:
`BepInEx/config/com.arrowsmith.megingjordcarryweight.cfg`

You can edit this file to customize the carry weight bonus values (make sure the config matches across server and clients if you change the defaults).

---

## Troubleshooting

* **Megingjord doesn't appear in the Forge Upgrade tab:**
  * Ensure you have a Megingjord (`BeltStrength`) in your inventory (it will never appear in the **Craft** tab because `upgradeOnly: true` is enabled).
  * If your belt is already `★2` and won't upgrade to `★3`, verify that the dedicated server's `Items.yaml` includes `MegingjordQuality7` (`maxLevel: 7`) and that the server was restarted so it syncs `1 item entry` to clients.
