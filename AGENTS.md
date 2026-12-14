# midnight-cloud

- Edit `src/*.css`. Leave `build/midnight-cloud.css` alone because the build is generated.
- Preserve tonys183's customizations and the links at https://tonys183.github.io/midnight-cloud/.
- `scripts/theme.config.js` sets the module order. Update it when adding or removing a CSS file.
- `midnight-cloud.theme.css` contains the metadata, options, colors, and addon imports.
- `addons/` contains standalone addons, including disabled ones.
- After changing source files, run `npm run build` and `npm run check:build`.
- After changing selectors, run `npm run check-classes` (or add `-- --canary`, depending on the client).
- Review unresolved class errors manually. Avoid choosing an ambiguous hash.
- Leave the repository's `.git` intact during theme updates.
- For each theme update, bump the version and keep `@version` in `midnight-cloud.theme.css` and `version` in `package.json` in sync. For bug fixes, increment the last number. Group the changes for a single update and bump the version once for the update. Changes limited to documentation or templates do not require a new version.
