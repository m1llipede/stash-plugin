# Stash Plugin (Google Antigravity & Claude Code)

Official plugin bundle for **[Stash](https://stash.style)** — measured design systems (`DESIGN.md`), `SKILL.md` workflows, W3C tokens, shadcn themes, WCAG contrast verification, and 230+ MIT WebGL, Three.js, and GSAP components from 1,500+ real websites.

Free remote MCP 2.0 server (`https://stash.style/mcp`) — no API key required.

## Install in Google Antigravity
```bash
agy plugin install https://github.com/m1llipede/stash-plugin
```

## Install in Claude Code
```bash
/plugin marketplace add m1llipede/stash-plugin
/plugin install stash@stash-marketplace
```

Or connect the MCP server directly:
```bash
claude mcp add --transport http stash https://stash.style/mcp
```

## Install in Cursor / VS Code
Add to `.cursor/mcp.json` or `.vscode/mcp.json`:
```json
{
  "mcpServers": {
    "stash": {
      "url": "https://stash.style/mcp"
    }
  }
}
```

## Included MCP Tools (10)
- `search_sites`, `get_design_md`, `get_tokens`, `get_theme`
- `search_components`, `get_effect`, `get_element`, `get_motion`
- `check_contrast` (exact WCAG 2.1 ratio + AA/AAA verdicts)

## Links
- Website: https://stash.style
- Skills Gallery: https://stash.style/skills
- MCP Discovery: https://stash.style/.well-known/mcp.json
- Official MCP Registry: `style.stash/stash@2.0.0`
- Glama Connector: https://glama.ai/mcp/connectors/style.stash/stash
