# Contributing a kit

Submit one exact disc revision per pull request. Use your own disc for local inspection and testing. Do not upload the disc or extracted files.

## Prepare a profile

If you have a DiscTailor developer checkout with the standard kit tools, run these commands there after reviewing the adapter. Replace `example`, `Example` and `DISC` with your adapter ID, game name and local disc path.

```sh
python3 tools/title_kit.py prepare --id example --iso "DISC" --name "Example" --version 1.0.0
python3 tools/title_kit.py check build/kit-submission --iso "DISC"
```

Keep your development checkout separate. Copy only the printed profile to a branch of this repository. If you cannot validate the profile, describe that in the PR and leave unproven claims false.

Put PS2 submissions under `kits/ps2/`. The [console index](console-index.json) also reserves `psp`, `ps1` and `vita` for future kit formats. Each PS2 version has one file at the following path.

```text
kits/ps2/<serial>/<boot-sha1>/<version>/profile.json
```

Use the serial and boot executable SHA-1 from the exact disc revision. The profile's title identity must match that SHA-1. Include the image SHA-256 and reviewed code, data and seed ranges produced for that same disc. Keep ranges aligned, ordered and non-overlapping. Do not guess or copy ranges from another revision.

Use a numeric `MAJOR.MINOR.PATCH` version. Once accepted, a version and its file are immutable. Preserve previous versions in your PR. The owner publishes up to 16 versions per title in the current catalogue. Older published profiles remain in Git history. For a correction, submit a higher version in the same revision directory. For a different boot executable, use its own SHA-1 directory and submit a new review.

The standard profile contains the exact disc identity, public title name, version, minimum app version, verification status, supported standard platforms and interfaces, and build fingerprint and ranges. Platform IDs are `android-arm64`, `ios-arm64`, `linux-x64`, `linux-arm64`, `macos-x64`, `macos-arm64`, `windows-x64` and `windows-arm64`. List only platforms supported by the profile; each compatible build checks its own platform and interface. These IDs do not establish that an app build is available or tested. Optional `notes` should be brief and useful to players. Optional controls data may contain read-only touch presets. Keep the Settings button available. A standard kit may carry reviewed PS2 instruction replacements under `build.sets` with the `reviewed-words-v1` requirement. Prepare these in the developer checkout using Port Assist and the patch review tool. The prepare command exports the reviewed sets, and checking with the matching disc verifies each original instruction and its function boundary. The limit is 128 distinct aligned instructions across all sets. Native hooks, scripts, runtime memory writes and iOS block-index patching are outside this format.

A changed instruction set or code map requires a new personal game pack. Updating only notes or touch presets preserves the build identity. Include brief player-facing notes and report any gameplay testing separately. Agents can prepare the unsigned profile and run the checks locally. A person submits the PR and the maintainer reviews and signs the catalogue.

## Evidence

Set `verification.boot` to true only after observing the game reach a first picture on the stated app version and platform. Set `verification.gameplay` to true only after interactive gameplay is confirmed. Gameplay requires boot. The profile's booleans do not replace the evidence in your pull request.

Report the region, serial, disc revision, app or source version, platform and what you personally checked. State results separately for build, first picture, interactive gameplay, controls, sound and save reload. Mark each untested item clearly. Keep notes short and limited to useful compatibility information.

## Keep the repository data-only

Do not add arbitrary binaries or assets, disc images, CHD files, executables, extracted game files, game code, generated code, disassembly, screenshots, personal packs, saves, logs, SDK records, signing material, keys or credentials. A kit profile is data and cannot grant trust or install itself.

The owner maintains the signed release catalogue at `catalog.json` and the independent test catalogue at `preview/catalog.json`. Leave both files and the generated console index out of community contributions. Verification claims require evidence for the exact disc version, app and platform.

## Review and community conduct

Every kit pull request is reviewed manually for exact-disc identity, schema, version history, range evidence, compatibility claims and prohibited files. Passing a format check alone does not establish boot or gameplay. Maintainers may request changes or leave unsupported claims marked unverified.

Community discussions and pull requests are handled by people manually. Do not use bots, scripts or automated replies to create or modify community content.
