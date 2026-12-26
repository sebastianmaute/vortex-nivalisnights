# Vortex support for Nivalis Nights

Adds [Nivalis Nights](https://store.steampowered.com/app/1488490/) to
[Vortex](https://www.nexusmods.com/about/vortex/), the Nexus Mods mod manager, so that you can install its
[mods](https://www.nexusmods.com/nivalisnights) without copying files by hand.

## Install

You need [Vortex](https://www.nexusmods.com/about/vortex/) 2.x and Nivalis Nights on Steam. BepInEx is installed for you.

1. In Vortex, open **Extensions**, search for "Nivalis Nights" and install the extension. You can also get it from
   [Nexus Mods](https://www.nexusmods.com/site/mods/2413).
2. Restart Vortex, open **Games** and click **Manage** on Nivalis Nights.
3. Let Vortex download and enable **Bepis Injector Extensible** (BepInEx), then deploy.
4. Install mods with **Mod Manager Download** on their Nexus Mods pages, enable them and deploy.

**Already modded the game by hand?** Back up `BepInEx`, `dotnet`, `winhttp.dll`, `doorstop_config.ini` and
`.doorstop_version` from the game folder first. Vortex keeps existing files as `*.vortex_backup` and restores them when you purge.

**Tip:** keep Vortex's staging folder on the same drive as the game. Vortex can then use hard links, which need no
administrator rights.

## What it does

- **Finds the game** on Steam.
- **Installs BepInEx 6**, using the community [BepInEx IL2CPP Pack](https://www.nexusmods.com/nivalisnights/mods/25)
  that the game's mods are made for.
- **Puts mods in the right place**, whether they are packed as `BepInEx/plugins/...`, as plain DLLs, with a config file,
  in Thunderstore style or as a FOMOD installer.
- **Refuses MelonLoader builds** and tells you to get the BepInEx file instead.
- **Keeps shared folders tidy**: readme files that would clash between mods are left out.

## Known issues

- The BepInEx splash screen causes several hundred harmless `TypeLoadException` warnings in the log, and sometimes a false
  "chainloader has crashed" message. The game starts normally.
- BepInEx pack 1.0.2 fails to download with HTTP 403 (as of 2026-10-23). Stay on 1.0.1.
- A crash in `UnityPlayer.dll` when you quit comes from the game and also happens without Vortex.

[Technical notes](docs/technical-notes.md) has the details and more cases.

## Development

[Technical notes](docs/technical-notes.md) describes the installers, the test checklist and the test results. The research
behind the extension is in [vortex-extension-groundwork](https://github.com/sebastianmaute/vortex-extension-groundwork),
and changes are listed in the [changelog](CHANGELOG.md).

Requires Node 22+ and npm. `.npmrc` sets `legacy-peer-deps` (vortex-api's React 18 peers conflict with react-select's
range; Vortex supplies these at runtime).

```sh
npm install
npm test            # installer unit tests (fixtures = listings of real Nexus archives)
npm run typecheck
npm run deploy:dev  # build + copy to %APPDATA%\Vortex\plugins\game-nivalisnights, then restart Vortex
npm run package     # build + release/game-nivalisnights-<version>.zip (files at archive root)
```

Layout: `src/index.ts` (registration), `src/installers.ts` (pure installer logic), `src/common.ts` (ids, priorities),
`assets/` (`gameart.png` 640×360, no text, `BepInEx.cfg`, `nexus/header-640x360.jpg` for the mod page),
`test/fixtures/` (file lists from real archives).

The TypeScript build uses plain `tsc` (CommonJS). `@nexusmods/vortex-api` is mapped to its type file via `paths`
because the package only exposes types through `exports`; at runtime Vortex resolves the module itself.

## License

[EUPL-1.2](LICENSE) © 2026 Sebastian Maute. Third-party material (game art, the BepInEx pack downloaded at runtime,
type definitions) is listed in [NOTICE.md](NOTICE.md).
