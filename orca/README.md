# gh44 for Orca

App, code editor and terminal colors, in dark and light. Needs Orca 1.4.246 or later.

## Install

1. Install the plugin. From the repository root:

   ```sh
   orca plugin install ./orca
   ```

2. Open **Settings → Appearance** and pick **gh44 Light** as the light theme and
   **gh44 Dark** as the dark theme.
3. Pick the same names for the terminal theme.
4. Leave the editor theme on its default. It follows the app theme, with the same code colors as Zed.

## Edit

These files are generated. Edit [`palette/tokens.json`](../palette/tokens.json) and run `node scripts/build.mjs` from the repository root.
