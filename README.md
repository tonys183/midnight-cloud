# midnight-cloud

<p align="center">
  <img alt="CSS" src="https://img.shields.io/badge/CSS-663399?style=plastic&amp;logo=css&amp;logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=plastic&amp;logo=javascript&amp;logoColor=black">
  <img alt="Node.js 18 or later" src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?style=plastic&amp;logo=nodedotjs&amp;logoColor=white">
  <img alt="Python 3" src="https://img.shields.io/badge/Python-3-3776AB?style=plastic&amp;logo=python&amp;logoColor=white">
  <img alt="BetterDiscord" src="https://img.shields.io/badge/BetterDiscord-3E82E5?style=plastic&amp;logo=betterdiscord&amp;logoColor=white">
  <a href="https://tonys183.github.io/midnight-cloud/"><img alt="GitHub Pages" src="https://img.shields.io/badge/GitHub_Pages-222222?style=plastic&amp;logo=github&amp;logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-blue?style=plastic"></a>
</p>

BetterDiscord theme by **tonys183**, based on [Midnight by refact0r](https://github.com/refact0r/midnight-discord).

## Structure

```text
src/                         # styles organized by component
scripts/                     # build, development, and class checking
build/midnight-cloud.css      # generated CSS
midnight-cloud.theme.css      # metadata, settings, and imports
addons/                      # optional addons
assets/                      # graphic assets
tools/update-classes.py       # Discord class migration
LICENSE                      # MIT license
```

## Configuration

Colors, sizes, background, and visual options are defined in `midnight-cloud.theme.css`.
Addons are enabled through the imports in the same file.

## Development

Requires Node.js 18 or later. Run the commands from the repository root.

```powershell
npm run build          # generate build/midnight-cloud.css
npm run dev            # update the test theme when changes are saved
npm run check:build    # check that the build matches the source files
```

Edit the rules in `src/`. The file in `build/` is generated automatically.
The build order is defined in `sourceFiles` in `scripts/theme.config.js`.
New modules must be registered in that list.

### Testing

`npm run dev` rebuilds the module and generates a complete copy of the theme at the
destination specified by `.theme-dev/dev.json`.
The copy includes the styles from `src/`, the options from `midnight-cloud.theme.css`,
the active addons, and the local assets.

You can also specify the destination when running the command:

```powershell
npm run dev -- --output "$env:APPDATA\BetterDiscord\themes\test.theme.css"
```

In BetterDiscord, enable **test** and disable the published theme to prevent
their styles from overlapping. Keep the process running while you
edit.

If no destination is configured, the preview is saved to `.theme-dev/preview/test.theme.css`.
`npm run dev -- --once` generates the theme once without keeping the watcher running.

## Classes

Check the selectors in `src/` against Stable or Canary:

```powershell
npm run check-classes
npm run check-classes -- --canary
```

The check shows missing classes and candidates with the same name.
It does not modify files. Exit code 1 indicates classes that still need review.
The cache is stored in `.theme-dev/`, which Git ignores.

Generate a migration proposal with Python:

```powershell
python tools/update-classes.py --canary
```

If the previous list is available, you can use it to match the modules:

```powershell
python tools/update-classes.py --canary --previous .theme-dev/classes/stableclasses-YYYY-MM-DD.json
```

You can also use local lists for both versions:

```powershell
python tools/update-classes.py --source .theme-dev/classes/canaryclasses-YYYY-MM-DD.json --previous .theme-dev/classes/stableclasses-YYYY-MM-DD.json
```

The proposal is saved to `.theme-dev/class-migration/output.css` and the report to
`.theme-dev/class-migration/output.report.json`.

Review the replacements and apply them to the modules in `src/`.
After applying the changes, rebuild and run the checks:

```powershell
npm run build
npm run check:build
npm run check-classes -- --canary
```

Review the addons and the configuration file separately.

## Pages

The published CSS is loaded from:

```text
https://tonys183.github.io/midnight-cloud/build/midnight-cloud.css
```

## Credits

- Customizations: tonys183.
- Midnight theme and class-checking tool: refact0r (MIT license).
