### 1.8.2
- Fix `teleportOutOfBoundsPickups` for Hallowed Concepts patch 1.5.1
    - *Uses Harmony instead of MMHOOK since the NuGet package has (still) not been updated*

### 1.8.1
- Fix `sendItemCostInChat` for the Hallowed Concepts patch *(preliminary?)*

## 1.8.0
- Add `unwrapCommandEssence`

### 1.7.1
- Update readme
    - Change 'compatibility' section to 'versions' (for downpatching)
    - Add 'known issues' section
- Expand logging output for `teleportOutOfBoundsPickups`

## 1.7.0
- Initial fix for the Alloyed Collective patch
    - <mark>*This version of the mod is not compatible with earlier patches of the game. Please use the previous version of this mod if playing on an older game version!*</mark>
- Refactor `preventEarlyHalcyonShrineActivation` to utilise updated game libs
- Remove `chanceDollMessage`
    - *Can't use this version of the mod on a downpatched game anyway*

### 1.6.2
- Condense logging output from `voidPickupConfirmAll`

### 1.6.1
- Change the default value for `chanceDollMessage` to `false`
    - ***Risk of Rain 2 V1.3.6 [Seekers of the Storm Roadmap Phase 1 — Items & Elites]** introduces a vanilla implementation of this tweak*
        - `<color=#53ff00>{0} offered to the shrine and was greatly rewarded!</color>`, rather than `<style=cShrine>{0} offered to the shrine and was rewarded greatly!</color>`
            - *Supports second-person POV (i.e. uses "You" instead of player name)*
            - *Message is coloured green*
        - Can still be enabled, but the message will lose the second-person POV and be a bit nonsensical
            - ...`and was greatly rewarded greatly!`
        - Tweak will be retained in case of downpatching

## 1.6.0
- Port features from [PressureDrop](https://thunderstore.io/package/itsschwer/PressureDrop/) <sup>[***src***](https://github.com/itsschwer/pressure-drop)</sup>
    - `voidPickupConfirmAll`
- Refactor `rescueShipPortal` positioning logic to be relative to the mesh game object
    - *Should now work better with mods that place their own `Moon2DropshipZone` prefab instances*

## 1.5.0
- Add `preventEarlyHalcyonShrineActivation`
- Adjust `teleportOutOfBoundsPickups` logic

### 1.4.1
- Fix pre-emptive hooking of `pressurePlateGracePeriod` methods

## 1.4.0
- Port features from [PressureDrop](https://thunderstore.io/package/itsschwer/PressureDrop/) <sup>[***src***](https://github.com/itsschwer/pressure-drop)</sup>
    - `sendItemCostInChat`
        - `includeScrapInItemCost`
    - `pressurePlateGracePeriod` *(formerly `pressurePlateTimer`)*

## 1.3.0
- Add `teleportOutOfBoundsPickups`

## 1.2.0
- Add `exitToLobbyButton`
- Fix `chanceDollMessage` erroneously using the `rescueShipPortal` configuration option
- Reword the `rescueShipPortal` prompt to differentiate from the *Green Portal (Seekers of the Storm)* prompt
- Rewrite how hooks and configuration options are managed

## 1.1.0
- Add `chanceDollMessage`
- Update icon
- Start assembly versioning

# 1.0.0
- Initial release
