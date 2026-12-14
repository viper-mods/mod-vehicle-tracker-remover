# Changelog

## v0.2.7

- **Real anti-theft GPS tracker & plane theft gatekeeper fix**:
  - Added `CMD_SET_ENTITY_CAN_BE_STOLEN` (`0x61DEA2C9752A9062(veh, false)`), which sets `Comp30 + 0xE0` bit 2 (`0x04`) — the flag checked by GTA VI 1.0.2.1's central theft gatekeeper to actually terminate the anti-theft GPS tracker updater and block `IS_STOLEN` re-stamping and `Wanted_OnCrime` on planes and tracked vehicles.
  - Added `CMD_CLEAR_IMMOBILISER_B` (`0xEF7185CF3B34C7C6(veh, false)`) alongside `0xE0EF4FFB6A7C23C7(veh, false)` so both immobilizer flags (bit 12 and bit 13) are cleared on strip and auto-strip.

## v0.2.6

- **Fixed: double presses in mod menus.** With several mods installed, one tap of an arrow key,
  Enter, the D-pad or A / Cross could count twice (moving two rows, or selecting and then closing
  the menu). Built on VIper 08494111, which stops the controller copy that older mods needed from
  being read a second time; one updated mod with a menu fixes it for every mod menu.

## v0.2.5

- **New controller chord: View + D-pad down** (hold it, 600 ms) opens the mod menus, instead of L3 + R3, which also is the game's focus mode. Change it with `pad_menu_chord` under `[viper]` in this mod's settings (for example `"L3+R3"` for the old one), and `pad_menu_hold_ms` for the hold time. Every mod uses the same chord. Arrow keys and controller buttons count once in menus. New: `game_language` under `[viper]` runs the game in any of its 13 languages, Japanese included (VIper 3b3fe10f).

## v0.2.4

- **Controller menus work alongside every other mod**: **L3 + R3** opens the newest mod's "VIper Mods" picker even when older mods are installed, and while any mod menu is open the game gets no controller or menu-key input at all (B no longer punches, D-pad up no longer opens the phone) until you let go of the buttons. Native DualSense under every runtime, LARP included (VIper 707533a1).

## v0.2.3

- **Controller menus**: this mod's menu now works with a controller, a native DualSense included. Press **L3 + R3** to open it (with several mods, pick it in the "VIper Mods" list); the D-pad or left stick moves, A / Cross selects, B / Circle goes back, LB / RB change pages, and L3 + R3 closes it. `[viper] pad_menu = false` in its settings turns this off (VIper aa18256e).

## v0.2.2

- **Fix: no more crash when the menu opens.** The previous release was built on a VIper menu change (text that shrinks to fit) that made the game crash with a "device removed" error whenever this mod's menu opened. The menu is back to the VIper 0.2.24 one; your keys and settings are kept (VIper 8711262f).

## v0.2.1

- Built on VIper framework 9d713180: menu text that is too long now shrinks, then ends in "…".
- No change to what the mod does or to its keys.

## v0.2.0

- Repository created from the VIper monorepo (`mods/examples/vehicle-tracker-remover`). Same behaviour as the
  store's v0.2.0.
