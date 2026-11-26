# Heydilab Plugins for Claude

Official Claude plugin marketplace for [Heydilab](https://github.com/UZmachynBy/heydilab-claude-plugins). Create
on-brand slide decks and one-pagers directly in Claude using your company's real brand colors and fonts.

## Install in Claude (Pro / Max — claude.ai and Claude Desktop)

1. Open **Customize → Plugins → Add → Add marketplace**.
2. Enter `UZmachynBy/heydilab-claude-plugins` and confirm.
3. Open the **Heydilab** plugin, switch to the **Connectors** tab, click **Connect**, sign in with Google and select
   your company.

## Install in Claude Code

```bash
/plugin marketplace add UZmachynBy/heydilab-claude-plugins
/plugin install heydilab@heydilab
```

Then run `/mcp`, select `heydilab`, and sign in with Google in your browser.

## Install for a Team / Enterprise Organization

1. Download the ready-to-upload `heydilab-<version>.zip` archive from the
   [Releases](https://github.com/UZmachynBy/heydilab-claude-plugins/releases/latest) page.
   *(Do not use GitHub's "Code → Download ZIP" button — Claude expects `.claude-plugin/plugin.json` at the archive root.)*
2. In Claude, open **Organization settings → Plugins & skills → Add → Upload a plugin**, upload the ZIP, and set it to
   **Installed by default** or **Required**.
3. Add the Heydilab MCP server in **Organization settings → Connectors → Add custom** using the MCP URL shown on the
   "Connect Claude" page in Heydilab.
4. Each teammate opens **Customize → Plugins → Connectors → Connect** and signs in with Google.

## Documentation

See [`plugins/heydilab/README.md`](plugins/heydilab/README.md) for usage examples, disconnecting, and troubleshooting.
