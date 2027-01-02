# DiscTailor Kits

**Two signed channels.** Release builds use `catalog.json` and preview builds use `preview/catalog.json`. Each build checks its own signing key. These catalogues serve [DiscTailor](https://batinium.github.io/DiscTailor/). Profiles may list Android arm64, iOS arm64, Linux x64 or arm64, macOS x64 or arm64, and Windows x64 or arm64. A compatible build uses a profile only when its declared platform and kit interface match. These profile labels do not promise that an app build is available or that gameplay was tested.

A title kit tells DiscTailor which settings or supported features to use for an exact PS2 disc revision. A kit can adjust existing options such as menu timing or HUD scaling. Reviewed instruction changes for a matching disc can ship in a standard kit and require rebuilding its personal pack. A new renderer feature or compiler fix still needs an app or tool update.

The [Library](catalogue.json) lists games and previews. Futurama and Metal Gear Solid: Portable Ops are previews only. The [mod catalogue](mods.json) lists recipes and author links. Neither file can authorize an installation.

## Production kits · revision 1

The first row for each game is its latest kit. DiscTailor checks the exact disc fingerprint and platform before offering it. See the [signed catalogue](catalog.json) for settings and requirements.

| Game | Disc | Kit | Minimum app | Release notes | Included settings | Verified tests |
| --- | --- | --- | --- | --- | --- | --- |
| Bully | `SLUS_212.69` | 1.0.0 | 0.1.0 | Mailbox Armageddon keeps targets distinct and restores gravity. | `depth_of_field`, `iop_yield_urgent`, `script_fixes` | None recorded |
| Liberty City Stories | `SLUS_214.23` | 1.0.0 | 0.1.0 | Menu frames, game timing and HUD scaling. | `hud`, `menu_frames`, `timing` | None recorded |
| San Andreas | `SLUS_209.46` | 1.0.0 | 0.1.0 | HUD scaling and post-processing defaults. | `heat_haze`, `hud`, `motion_blur` | None recorded |
| Vice City Stories | `SLUS_215.90` | 1.0.0 | 0.1.0 | Menu frames, game timing and HUD scaling. | `hud`, `menu_frames`, `timing` | None recorded |

## Browse by console

The [console index](console-index.json) lists the latest production profiles where available. Before production activation it lists preview profiles. PlayStation 2 has installable profiles. PSP, PlayStation and PlayStation Vita have reserved categories for future kits.

## Game compatibility

These results cover local disc trials. Each row records what a player observed on one disc revision, device and build. A title can appear here before it has a reviewed kit.

| PS2 game and disc revision | Tested on | Furthest observed | Tested enhancements | Performance and limits |
| --- | --- | --- | --- | --- |
| Ben 10 – Protector of Earth (USA), SLUS-21661, boot SHA-1 `ac2ef382635c908680d7d5d6fc7144256d6e7a8d` | Android arm64, Honor Magic V6, 0.1.0 preview, pack `d8fa51f214d8` | Player confirmed boot after rebuilding | Widescreen, HUD layout and control remapping untested on this build. | Player reported slow performance. Frame rate, sustained gameplay and save reload are unverified. |
| Futurama (USA), SLUS-20439, boot SHA-1 `211e457923a2ccf9db3b796ca4604efbd428e82c` | Android arm64, Honor Magic V6, 0.1.0 preview, pack `c2cdbb3c8db8` | Black screen before first guest graphics | Could not test in-game enhancements. | Startup report shows the only guest thread dormant by 250 ms. |

To contribute a result, identify the game, region, platform and app build. Say what you saw, how far you played, and whether you tried saving and loading. For a tested enhancement, name the setting and the scene or action you checked, such as HUD placement at 16:9 or a rebound button during play. For a black screen, make a **Startup diagnostics** report from the game's **Report a problem** page and review it before sharing. A maintainer reviews reports before updating this table.

## For players

Use **Launcher settings → Catalogue and updates → Refresh kits** in a compatible build. Open a game's kit panel to read the update notes, compare versions and decide whether to apply one. You can keep playing with your installed kit offline.

You only need DiscTailor and your own matching game disc. Keep your disc image, personal pack and saves on your device. Signed catalogues contain small data profiles. No game downloads or separate kit app are required.

When rolling out the reviewed-instruction format, keep the existing catalogue compatible with older APKs. Those readers reject unknown build fields before they evaluate a profile’s minimum app version. Serve patched profiles on a compatible feed, or migrate readers first.

The starter profiles cover San Andreas, Liberty City Stories and Vice City Stories. Their boot and gameplay flags remain false until someone tests that exact version on the stated app and platform. Adding a platform label does not count as a boot or gameplay test.

## Add a game

Follow the [contribution guide](CONTRIBUTING.md) to submit one unsigned standard profile for review. Each version lives at `kits/ps2/<serial>/<boot-sha1>/<version>/profile.json`. A person reviews the changes before the owner signs a new catalogue. A pull request alone cannot update anyone's device.
