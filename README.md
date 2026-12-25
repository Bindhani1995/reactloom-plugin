# ReactLoom plugin

![ReactLoom logo](assets/logo.png)

Build accessible React UI with [ReactLoom](https://www.reactloom.dev), a free, MIT-licensed component library. This plugin gives your coding assistant two things:

- **The ReactLoom MCP server**, which looks up components, blocks, icons, hooks, theme setup and block source code.
- **A skill** with ReactLoom's rules for packages, setup, accessibility, theming, right-to-left layouts, forms and AI chat.

It works with Claude Code, Cursor and Gemini CLI.

## Try it

- "Use ReactLoom to build an orders grid with Excel export."
- "Find a ReactLoom dashboard block and show its TypeScript source."
- "Show me how to add ReactLoom chat to a Next.js app."

## Install

Gemini CLI:

```bash
gemini extensions install https://github.com/Bindhani1995/reactloom-plugin
```

For Claude Code, Cursor, VS Code, Codex and other tools, see the [setup guide](https://www.reactloom.dev/docs/mcp).

## What it connects to

The plugin runs no code on your machine. It connects to one server, `https://www.reactloom.dev/api/mcp`, over HTTPS. The server is public, needs no account and every tool is read-only.

When your assistant calls a tool, the tool's arguments, such as search text, are sent to that server. They are used to answer the request and are not logged or stored. Your IP address is used only for rate limiting. Keep private data out of requests. See the [privacy policy](https://www.reactloom.dev/docs/privacy).

To keep lookups on your machine, use the local server instead: `npx -y @reactloom/mcp`.

## Tools

| Tool | What it returns |
|---|---|
| `search`, `fetch` | Matches across components, blocks and rules, and the full entry for a match |
| `list_components`, `get_component` | Package, install command, import, stylesheet and docs link |
| `list_blocks`, `get_block` | Ready-made screens and the command that adds each one |
| `get_source` | TypeScript source of a block |
| `list_icons`, `list_hooks` | Icons and public hooks |
| `get_theme_setup`, `get_rules` | Theme setup and coding rules |

## Support

Questions and bugs: [feedback form](https://www.reactloom.dev/docs/feedback). Security reports: security@reactloom.dev.

## License

[MIT](LICENSE)
