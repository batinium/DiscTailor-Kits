# Contributing a kit

Submit one exact disc revision per pull request. Use your own disc for local inspection and testing. Do not upload the disc or extracted files.

## Prepare a profile

If you have a DiscTailor developer checkout with the standard kit tools, run these commands there after reviewing the adapter. Replace `example`, `Example` and `DISC` with your adapter ID, game name and local disc path.

```sh
python3 tools/title_kit.py prepare --id example --iso "DISC" --name "Example" --version 1.0.0
python3 tools/title_kit.py check build/kit-submission --iso "DISC"
```

Keep your development checkout separate. Copy only the printed profile to a branch of this repository. If you cannot validate the profile, describe that in the PR and leave unproven claims false.

Each version has one file at the following path.

```text
kits/<serial>/<boot-sha1>/<version>/profile.json
```

Use the serial and boot executable SHA-1 from the exact disc revision. The profile's title identity must match that SHA-1. Include the image SHA-256 and reviewed code, data and seed ranges produced for that same disc. Keep ranges aligned, ordered and non-overlapping. Do not guess or copy ranges from another revision.

Use a numeric `MAJOR.MINOR.PATCH` version. Once accepted, a version and its file are immutable. Preserve previous versions in your PR. The owner publishes up to 16 versions per title in the current catalogue. Older published profiles remain in Git history. For a correction, submit a higher version in the same revision directory. For a different boot executable, use its own SHA-1 directory and submit a new review.

The standard profile contains the exact disc identity, public title name, version, minimum app version, verification status, supported standard platforms and interfaces, and build fingerprint and ranges. Optional `notes` should be brief and useful to players. Optional controls data may contain read-only touch presets. Keep the Settings button available. Do not add scripts, executable bindings, custom hooks, patches or unknown fields.

## Evidence

Set `verification.boot` to true only after observing the game reach a first picture on the stated app version and platform. Set `verification.gameplay` to true only after interactive gameplay is confirmed. Gameplay requires boot. The profile's booleans do not replace the evidence in your pull request.

Report the region, serial, disc revision, app or source version, platform and what you personally checked. State results separately for build, first picture, interactive gameplay, controls, sound and save reload. Mark each untested item clearly. Keep notes short and limited to useful compatibility information.

## Keep the repository data-only

Do not add arbitrary binaries or assets, disc images, CHD files, executables, extracted game files, game code, generated code, disassembly, screenshots, personal packs, saves, logs, SDK records, signing material, keys or credentials. A kit profile is data and cannot grant trust or install itself.

The owner maintains `preview/catalog.json` for signed Android preview builds and its generated defaults for San Andreas, Liberty City Stories and Vice City Stories. Do not edit or regenerate that file in a community contribution. There is no production catalogue yet.

## Review and community conduct

Every kit pull request is reviewed manually for exact-disc identity, schema, version history, range evidence, compatibility claims and prohibited files. Passing a format check alone does not establish boot or gameplay. Maintainers may request changes or leave unsupported claims marked unverified.

Community discussions and pull requests are handled by people manually. Do not use bots, scripts or automated replies to create or modify community content.
