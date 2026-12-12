# Megingjord Weightlifting Belt (`MegingjordWeightliftingBelt`) — v1.0.3

A BepInEx plugin for **Valheim** that scales the carry weight bonus of **Megingjord** (`BeltStrength`) across quality tiers `★1`–`★7` (`Q1`–`Q7`) with server-authoritative synchronization, live admin GUI/console updates, and seamless integration with **RecipeManager** and **MeadWorks**.

*(Previously published as **Megingjord Carry Weight** / `MegingjordCarryWeight` in `v1.0.0`–`v1.0.2`.)*

## Features (v1.0.0 – v1.0.3)

* **Quality-Scaled Carry Weight (`v1.0.0+`):** Automatically adjusts Megingjord's equipped carry weight bonus per upgrade level (`Q1`–`Q7`), defaulting to `150` total (`+0` extra above vanilla `150`) up to `450` total (`+300` extra above vanilla `150`).
* **Server-to-Client Config Sync (`v1.0.1+`):** Servers push `Q1`–`Q7` carry-weight settings to connecting players (`ZNet.RPC_PeerInfo`) and broadcast live updates whenever an admin changes a value.
* **Client-Side Tamper Protection (`v1.0.1+`):** Connected multiplayer clients enforce server-synced `Q1`–`Q7` totals over local `.cfg` values, clearing synced overrides cleanly on logout (`Game.Logout`) for offline/single-player play.
* **Admin Console Controls (`v1.0.1+`):** Verified server admins (`adminlist.txt` / `m_adminList`) can inspect or update `Q1`–`Q7` carry weights live via the `F5` console (`mjcw`).
* **Admin GUI Config Sync (`v1.0.2+`):** Hooked `ConfigEntry.SettingChanged` so server admins listed in `adminlist.txt` can edit `Q1`–`Q7` totals directly in-game through BepInEx config GUIs (such as MeadWorks or ConfigurationManager). Changes route through server-verified `ZRoutedRpc` (`Arrowsmith_MJCW_AdminSetValue` / `Arrowsmith_MJCW_SyncValues`) with `Steam_` prefix normalization, save to the server config, and broadcast to all connected players.
* **Non-Admin UI Revert Protection (`v1.0.2+`):** Edits made by non-admin clients in configuration menus are immediately reverted to the server's active values and rejected server-side.
* **Upgrade-Only Forge Integration:** Designed to pair with **MidnightMods-RecipeManager** (`upgradeOnly: true`) so players obtain the base Megingjord from Haldor and upgrade it at a Forge up to `★7` without cluttering the Craft tab.
* **Cross-Platform Ready:** Compatible with Windows PC, Linux/AMP dedicated servers, and Steam Deck.

## Default Carry Weight Scaling

Standard defaults are listed below—single-player/offline hosts can customize `Q1`–`Q7` to their liking, while dedicated servers running the mod enforce server-authoritative values that verified server admins can adjust to any value they like:

| Quality Level | Default Configured Total (`Q1`–`Q7`) | Extra Bonus Above Vanilla `150` | Total Carry Weight (Base `300`) |
| :---: | :---: | :---: | :---: |
| **★1 (`Q1` Base)** | `150` | `+0` (`150` vanilla) | `450` |
| **★2 (`Q2`)** | `200` | `+50` | `500` |
| **★3 (`Q3`)** | `250` | `+100` | `550` |
| **★4 (`Q4`)** | `300` | `+150` | `600` |
| **★5 (`Q5`)** | `350` | `+200` | `650` |
| **★6 (`Q6`)** | `400` | `+250` | `700` |
| **★7 (`Q7`)** | `450` | `+300` | `750` |

> **Vanilla Offset Note:** Vanilla Valheim already grants `150` carry weight for Megingjord (`150` total at `Q1`), so the plugin only adds extra carry weight above `150` (and clamps extra bonus to `0` if configured below `150`).

## Requirements

* **BepInExPack Valheim** (`5.4.2360` or compatible)
* **RecipeManager** (by `MidnightMods`) — required if you want to enable Forge upgrades past Quality 1 (`★2`–`★7`).

## Installation

### 1. Install the Plugin (`MegingjordWeightliftingBelt.dll`)

Place `MegingjordWeightliftingBelt.dll` into your `BepInEx/plugins/` folder on **both the client and dedicated server**:

* **Windows Client / Server:**
  `<ValheimDirectory>\BepInEx\plugins\MegingjordWeightliftingBelt.dll`
* **Steam Deck / Linux:**
  `/home/deck/.local/share/Steam/steamapps/common/Valheim/BepInEx/plugins/MegingjordWeightliftingBelt.dll`

> **Upgrading from `v1.0.0`–`v1.0.2` (`MegingjordCarryWeight`):**
> Remove any older `MegingjordCarryWeight.dll` from your `BepInEx/plugins/` folder on both clients and servers to prevent duplicate plugin loading. If your server uses a plugin whitelist or policy mod such as `ServerManager`, replace `MegingjordCarryWeight.dll` with `MegingjordWeightliftingBelt.dll` in your allowed plugins.

### 2. Recipe Locations & RecipeManager Setup (`Items.yaml` & `Recipes.yaml`)

Recipe and item definitions used alongside this mod live in your **RecipeManager** config folder:

* `BepInEx\config\RecipeManager\Items.yaml`
* `BepInEx\config\RecipeManager\Recipes.yaml`

*(Other files in `BepInEx\config\RecipeManager\` include `Conversions.yaml`, `Pieces.yaml`, and `StatusEffects.yaml`.)*

To allow players to upgrade Megingjord up to **Quality 7** at the Forge without making it craftable from scratch, add the following entries under `BepInEx/config/RecipeManager/`:

> **Important for Dedicated Servers & Steam Deck:**
> * Place these configurations on **both the server and clients** (a dedicated server syncs its `Items.yaml` and `Recipes.yaml` entries to connected players).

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

## Upgrade Progression Overview

| Target Quality | Forge Level | Required Materials |
| :---: | :---: | :--- |
| **★2** | Level 2 | `30x Iron`, `5x Chain`, `1x Wraith Trophy` |
| **★3** | Level 3 | `30x Silver`, `10x Wolf Pelt`, `2x Drake Trophy` |
| **★4** | Level 4 | `30x Black Metal`, `15x Linen Thread`, `1x Fuling Berserker Trophy` |
| **★5** | Level 5 | `30x Carapace`, `15x Refined Eitr`, `1x Seeker Soldier Trophy` |
| **★6** | Level 6 | `30x Flametal`, `15x Asksvin Hide`, `1x Morgen Trophy` |
| **★7** | Level 7 | `45x Flametal`, `3x Bloodstone (GemstoneRed)`, `1x Fallen Valkyrie Trophy` |

## Configuration & Live Admin Controls

After launching the game or server once with the mod installed, a configuration file is generated at:
`BepInEx/config/MegingjordWeightliftingBelt.cfg`

*(If upgrading from `v1.0.2` or earlier, your previous settings were stored in `BepInEx/config/com.arrowsmith.megingjordcarryweight.cfg` and can be copied over if customized.)*

* **Single-Player / Offline:** As the host/player, you can set `Q1`–`Q7` to any values you like in your local `.cfg` or config UI.
* **Dedicated Servers With the Mod Installed:** Standard values are listed in the table above, and the server's synced values take precedence for connected players—verified server admins (`adminlist.txt`) can set `Q1`–`Q7` to whatever custom values they want via in-game config GUIs (`v1.0.2+`, such as MeadWorks or ConfigurationManager) or the `F5` console (`mjcw <quality 1-7> <totalWeight>`), saving to the server and syncing to all players. Non-admin client edits are reverted to server values.
* **Console Commands (`F5`):**
  * `mjcw status` — Lists `Q1`–`Q7` active total carry weights and the extra bonus over vanilla `150`.
  * `mjcw <quality 1-7> <totalWeight>` — *(Server admin only)* Sets the total carry weight for quality `1`–`7`, saves the server config, and syncs the update to online players.

## Troubleshooting

* **Megingjord doesn't appear in the Forge Upgrade tab:**
  * Ensure you have a Megingjord (`BeltStrength`) in your inventory (it will never appear in the **Craft** tab because `upgradeOnly: true` is enabled).
  * If your belt is already `★2` and won't upgrade to `★3`, verify that the dedicated server's `Items.yaml` includes `MegingjordQuality7` (`maxLevel: 7`) and that the server was restarted so it syncs `1 item entry` to clients.
