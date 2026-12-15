# gh44 for Telegram

Themes for Telegram Desktop (macOS, Windows, Linux). The native macOS app and the
phone apps use other theme formats.

## Install

1. Open **Settings → Chat Settings** and click **Choose from file**.
2. Pick `telegram/gh44-dark.tdesktop-theme` or `telegram/gh44-light.tdesktop-theme`.
3. Click **Apply this theme** in the preview.

You can also send the file to **Saved Messages** and click it there.

Telegram keeps one theme, so apply the other file to switch modes. Turn off
**Settings → Chat Settings → Auto-night mode**, or it swaps in Telegram's own night theme.

Each file is a zip with the colors (`colors.tdesktop-theme`) and a plain chat
background in the theme's background color.

## Edit

These files are generated. Edit [`palette/tokens.json`](../palette/tokens.json) and run `node scripts/build.mjs` from the repository root.
