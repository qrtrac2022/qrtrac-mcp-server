# QRTRAC MCP Server

Connect Claude, ChatGPT, Cursor or any MCP client to your [QRTRAC](https://qrtrac.com) account to create and manage **dynamic QR codes** in plain language.

A dynamic QR code keeps the same printed image while its destination can change at any time, and every scan is counted. With this server, your AI assistant can create codes, repoint codes that are already printed, and report on scans.

| | |
|---|---|
| **Endpoint** | `https://mcp.qrtrac.com/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 (PKCE S256, dynamic client registration) |
| **Registry name** | `com.qrtrac/qrtrac` ([official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=qrtrac)) |
| **Docs** | https://qrtrac.com/mcp/ |

This is a hosted server, so there is nothing to install or run. This repository holds its public documentation and registry metadata.

![QRTRAC in an AI assistant](assets/screenshot.png)

## Requirements

A QRTRAC account on any plan, including the free trial. You can create an account from the sign-in screen while connecting.

## Connect

**Claude** (claude.ai, Desktop, mobile): Settings → Connectors → *Add custom connector* → paste `https://mcp.qrtrac.com/mcp` → sign in to QRTRAC and choose a team.

**Claude Code**
```bash
claude mcp add --transport http qrtrac https://mcp.qrtrac.com/mcp
```

**ChatGPT**: install [QRTRAC QR Codes & Links](https://chatgpt.com/plugins/plugin_asdk_app_6ad0d0ba4634819183acb35c38b49259) from the plugin directory ([guide](https://qrtrac.com/help/advanced/chatgpt-app/)).

**Cursor / VS Code / other clients** (any client that supports remote servers):
```json
{
  "mcpServers": {
    "qrtrac": { "url": "https://mcp.qrtrac.com/mcp" }
  }
}
```

**Clients that only support stdio** can use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):
```json
{
  "mcpServers": {
    "qrtrac": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.qrtrac.com/mcp"] }
  }
}
```

Your client opens a browser window to sign in. Each connection is limited to the one QRTRAC team you pick there.

## Tools (24)

| Tool | What it does | Type |
|---|---|---|
| `get_connection` | Show the connected account, team and permissions | read |
| `list_qr_codes` | List QR codes in the team, with search | read |
| `get_qr_code` | Get one QR code's details | read |
| `list_qr_templates` | List the team's saved QR design templates | read |
| `create_qr_code` | Create a dynamic QR code for a URL (colours, logo, folder, expiry) | write |
| `update_qr_code` | Change a code's destination or settings; printed copies follow | destructive |
| `duplicate_qr_code` | Copy an existing code | write |
| `delete_qr_code` | Delete a code | destructive |
| `bulk_delete_qr_codes` | Delete several codes | destructive |
| `create_vcard_qr_code` | Create a digital business card (vCard) code | write |
| `update_vcard_qr_code` | Edit a vCard code | destructive |
| `create_link_list_qr_code` | Create a list-of-links (link-in-bio) page with a QR code | write |
| `update_link_list_qr_code` | Edit a link-list page | destructive |
| `upload_image` | Upload a logo or icon for use in codes and pages | write |
| `list_folders` | List folders | read |
| `create_folder` | Create a folder | write |
| `rename_folder` | Rename a folder | write |
| `delete_folder` | Delete a folder | destructive |
| `move_qr_code_to_folder` | Move a code into a folder | write |
| `get_qr_analytics` | Scan totals and daily trend for one code | read |
| `get_scan_breakdown` | Scans by country and device | read |
| `get_scan_report` | Team scan report for a date range | read |
| `get_team_scan_summary` | Top-performing codes in the team | read |
| `get_org_scan_report` | Organisation-wide report across teams (owners/admins) | read |

Every tool sets `title`, `readOnlyHint` and `destructiveHint`, so clients can ask for confirmation before destructive actions. Analytics dates are UTC, and a plain `YYYY-MM-DD` covers the whole day.

## Example prompts

- "Create a QR code for https://example.com/menu, put it in a folder called Restaurant, and give me the image."
- "My Spring Menu QR code should now point to https://example.com/winter-specials."
- "Which of my QR codes got the most scans in the last 30 days, and from which countries?"
- "Make a digital business card QR code for Jane Doe, Head of Sales, jane@example.com."
- "Build a link-in-bio page with links to our website, Instagram and booking page."

## Permissions and data

OAuth scopes: `qr:read`, `qr:write`, `analytics:read`. The server only acts within the team you choose at sign-in, and it receives only the arguments of each tool call, never your chat history.
You can revoke access at any time by removing the connector in your client.

- Privacy policy: https://qrtrac.com/privacy-policy/
- Terms: https://qrtrac.com/terms-conditions/

## Support

support@qrtrac.com · https://qrtrac.com/contact/ · [open an issue](../../issues)

## License

The documentation and metadata in this repository are MIT-licensed. The QRTRAC service itself is proprietary.
