# Heydilab for Claude

Make on-brand materials in Claude (claude.ai, Claude Desktop, and Claude Code) from your company's Heydilab brand book.
The plugin connects to the Heydilab MCP server and reads your logos, brand colors and fonts directly, so every deck and
one-pager matches your real brand settings.

## Skills

| Skill | What it does |
| :--- | :--- |
| `brand-slides` | Builds a 16:9 slide deck or a 1080×1527 portrait one-pager with your company's logo, brand colors and fonts only, and renders a PDF on the Heydilab server |

## Setup

### Claude (claude.ai and Claude Desktop)

#### Pro / Max

1. Open **Customize → Plugins → Add → Add marketplace** and enter `UZmachynBy/heydilab-claude-plugins`.
2. Open the **Heydilab** plugin → **Connectors** tab → click **Connect**.
3. Sign in with Google in Heydilab and choose the company whose brand book Claude may read.

#### Team / Enterprise (Organization Owner)

1. Download `heydilab-<version>.zip` from the latest GitHub Release of `UZmachynBy/heydilab-claude-plugins`.
2. Open **Organization settings → Plugins & skills → Add → Upload a plugin**, upload the ZIP, and mark it **Installed
   by default** or **Required**.
3. Open **Organization settings → Connectors → Add custom** and add the Heydilab MCP server address shown on the
   "Connect Claude" page in Heydilab.
4. Each teammate opens **Customize → Plugins → Connectors → Connect** and signs in with Google.

### Claude Code

1. Add the marketplace and install the plugin:

   ```bash
   /plugin marketplace add UZmachynBy/heydilab-claude-plugins
   /plugin install heydilab@heydilab
   ```

2. Run `/mcp`, choose `heydilab`, sign in with Google in your browser and select your company.
3. Optional: override the server address with the `HEYDILAB_MCP_URL` environment variable (only needed for custom or
   local deployments).

If sign-in does not start automatically in Claude Code, add the server with the Heydilab client ID and callback port:

```bash
claude mcp add --transport http --client-id heydilab-claude-code --callback-port 47823 heydilab <server address>
```

## Usage

Ask Claude, for example:

- *"Create a 5-slide 16:9 presentation about our new product for B2B clients: problem, solution, 3 key benefits, a short
  case study, and a call to action."*
- *"Create a vertical one-pager overview for a prospective client: who we are, what we deliver, 3 key numbers, and contact
  details at the bottom."*

Claude reads your logos, brand colors and fonts first, renders the PDF on the Heydilab server (the server inserts
your real logo files), inspects the contact sheet for overflow, and returns the PDF file along with a 7-day link. If Heydilab cannot be reached or you have no access to the
brand book, Claude tells you instead of inventing colors, fonts or a logo.

## Disconnecting

Claude renews access automatically. To disconnect:

- **claude.ai / Claude Desktop:** open the plugin's **Connectors** tab and disconnect `heydilab`.
- **Claude Code:** open `/mcp` and choose **Clear authentication**.
- **Heydilab website:** revoke the connection under **Connected AI clients**.

To switch to another company, disconnect and sign in again.

## Troubleshooting

- **"This version of the Heydilab plugin is no longer supported. Update the Heydilab plugin to X.Y.Z or later…"**
  - *Pro / Max:* open **Customize → Plugins** and click **Check for updates** (or reinstall from the marketplace).
  - *Team / Enterprise:* ask your organization owner to download the latest ZIP from Releases and click **Upload new
    version** under **Organization settings → Plugins & skills**.
  - *Claude Code:* run `claude plugin update` (or enable auto-update under `/plugin` → Marketplaces).
  - Start a new chat after updating.
- **Not invited to a company:** ask your company designer for an invitation link, join the company in Heydilab, and
  connect again.

## Privacy

The plugin talks only to the Heydilab MCP server. Each tool call sends the OAuth access token obtained during sign-in
and the plugin version; your conversation is not sent. The token grants read-only access to the brand book of the
company you selected.
