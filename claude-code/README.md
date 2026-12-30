# gh44 for Claude Code

## Install

1. Copy the themes into Claude Code's themes folder. From the repository root:

   ```sh
   mkdir -p ~/.claude/themes && cp claude-code/*.json ~/.claude/themes/
   ```

2. Run `/theme` and pick **gh44 Dark** or **gh44 Light**.
   Restart Claude Code if they don't show up.
3. Use a gh44 terminal theme too, like [Warp](../warp/) or [Herdr](../herdr/).
   Claude Code draws on the terminal's own background.

Each theme is one mode, so pick the other one when the terminal switches modes.
Claude Code doesn't let themes change the syntax colors inside code blocks.

## Edit

These files are generated. Edit [`palette/tokens.json`](../palette/tokens.json) and run `node scripts/build.mjs` from the repository root.
