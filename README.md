# DiscTailor Kits

**Android preview only.** This is the test catalogue for [DiscTailor](https://batinium.github.io/gta-sa-ps2-recompiled/). Production updates are still in development.

A title kit tells DiscTailor which settings or supported features to use for an exact PS2 disc revision. A kit can adjust existing options such as menu timing or HUD scaling. A new renderer feature or compiler fix still needs an app or tool update.

## For players

Use **Launcher settings → Catalogue and updates → Refresh kits** in a compatible preview. Open a game's kit panel to read the update notes, compare versions and decide whether to apply one. You can keep playing with your installed kit offline.

You only need DiscTailor and your own matching game disc. Keep your disc image, personal pack and saves on your device. The [signed test catalogue](preview/catalog.json) contains small data profiles. No game downloads or separate kit app are required.

The first test covers San Andreas, Liberty City Stories and Vice City Stories. Boot and gameplay evidence applies to each exact kit version. An untested profile still needs a playtest.

## Add a game

Follow the [contribution guide](CONTRIBUTING.md) to submit one unsigned standard profile for review. Each version lives at `kits/<serial>/<boot-sha1>/<version>/profile.json`. A person reviews the changes before the owner signs a new catalogue. A pull request alone cannot update anyone's device.
