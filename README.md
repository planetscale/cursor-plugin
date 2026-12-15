# PlanetScale Cursor Plugin

Plugin for installing the [PlanetScale MCP server](https://planetscale.com/docs/connect/mcp), [Database Skills](https://db-skills.com/), and PlanetScale skills into Cursor.

## Prerequisites

- Cursor with access to the Cursor Marketplace
- A PlanetScale account for authenticated MCP features

## Install from the Cursor Marketplace

Search for **PlanetScale** in the [Cursor Marketplace](https://cursor.com/marketplace) and install the plugin.

### Verify it loaded

Open Cursor Settings and check the MCP section to confirm the `PlanetScale` MCP server is listed and connected.

The plugin uses root `mcp.json`, which Cursor discovers automatically.

## Skills Source and Sync

This plugin pulls in skills from upstream PlanetScale repositories via Git submodules.

- Source repo: `https://github.com/planetscale/database-skills`
- Submodule path: `database-skills`
- Skills path: `database-skills/skills`
- Tracked branch: `main`

- Source repo: `https://github.com/planetscale/skills`
- Submodule path: `skills`
- Skills path: `skills`
- Tracked branch: `main`

### Local bootstrap

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/planetscale/cursor-plugin.git
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

### Weekly updates

The [shared workflow](https://github.com/planetscale/skills/actions/workflows/sync-plugins.yml) checks both upstream repositories every Monday at 09:00 UTC. It opens or refreshes one PR containing the updated skills, MCP configuration, changelog and patch version when something changes. Make skill edits upstream.

On merge, Release Please tags the change and the release workflow packages both submodules.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup and pull request guidance.

## License

This project is licensed under the [Apache License 2.0](LICENSE).
