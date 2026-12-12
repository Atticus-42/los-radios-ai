# Los Radios: radio line-of-sight propagation for AI agents

LOS Radios checks radio line of sight and link budgets for VHF/UHF radios over Philippine terrain. Ask for a link check between two points, a relay hill, a coverage map or a terrain profile, and get the same answer the Los Radios phone app gives, as short JSON plus KMZ, PNG and SVG files.

It is a local MCP server and a command line in one file. It uses the app's own engine (Longley-Rice ITM, land cover, forest correction), so a result here matches the app for the same inputs.

Your positions never leave your computer. The only network call is `packs fetch`, which downloads map packs from the public pack site. After that every tool works offline.

## Requirements

Node 20 or newer. Nothing else is installed: the whole program is one file.

## Try it now (no setup)

```
npx -y github:Atticus-42/los-radios-ai help
npx -y github:Atticus-42/los-radios-ai link-check --a.at "51P TT 32887 00372" --b.at "51P TT 40100 05500"
```

The first check that needs terrain downloads the region it needs and says so in the output (`fetched`). To download ahead of time, or to work offline later:

```
npx -y github:Atticus-42/los-radios-ai packs fetch test-luzon towers
```

Add `--offline` to any command to forbid every network call. With no terrain on disk the answer is then NO_DATA.

## Add it to your AI tool

The command is always `npx -y github:Atticus-42/los-radios-ai mcp`.

### Claude Desktop

Open Settings, Developer, Edit Config, and add this to `claude_desktop_config.json` (on Windows it is in `%APPDATA%\Claude`). A `.mcpb` file for a one-click install is attached to each release.

```json
{
  "mcpServers": {
    "los-radios": {
      "command": "npx",
      "args": ["-y", "github:Atticus-42/los-radios-ai", "mcp"]
    }
  }
}
```

### Claude Code

```
claude mcp add los-radios -- npx -y github:Atticus-42/los-radios-ai mcp
```

Add `--scope user` before the name to make it available in every project. On native Windows, if Claude Code cannot start `npx`, use `claude mcp add los-radios -- cmd /c npx -y github:Atticus-42/los-radios-ai mcp`.

### Codex

Add this to `~/.codex/config.toml`, or run `codex mcp add los-radios -- npx -y github:Atticus-42/los-radios-ai mcp`:

```toml
[mcp_servers.los-radios]
command = "npx"
args = ["-y", "github:Atticus-42/los-radios-ai", "mcp"]
```

### Gemini CLI

Add this to `~/.gemini/settings.json` (or run `gemini mcp add los-radios npx -y github:Atticus-42/los-radios-ai mcp`):

```json
{
  "mcpServers": {
    "los-radios": {
      "command": "npx",
      "args": ["-y", "github:Atticus-42/los-radios-ai", "mcp"]
    }
  }
}
```

### Cursor

Add this to `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "los-radios": {
      "command": "npx",
      "args": ["-y", "github:Atticus-42/los-radios-ai", "mcp"]
    }
  }
}
```

On Windows, if a client cannot start `npx` directly, set `"command": "cmd"` and put `"/c", "npx"` first in `args`.

## For agents that look for instructions

This repository carries `AGENTS.md` and `SKILL.md` (an agent skill named `los-radios`), and the pack site serves `llms.txt` and `ai.html` at https://atticus-42.github.io/los-radios-packs/llms.txt and https://atticus-42.github.io/los-radios-packs/ai.html. `server.json` is the MCP Registry entry (`io.github.Atticus-42/los-radios`).

## Tools

- `list_radios`: the radios in the catalog with ids, bands, power steps and antennas.
- `link_check`: can two radios at two positions talk. Verdict first, then margins, distance, path loss, the worst clearance point and plain reasons.
- `find_relay`: relay hills that beat the direct link, least climb first.
- `coverage_map`: coverage around one site, written as a KMZ and a PNG, with the share of area in each class.
- `profile`: terrain profile between two points, written as an SVG.
- `towers_near`: phone towers near a point: OpenCelliD cells, OpenStreetMap masts, and Smart and Globe sites with their sector directions and heights.
- `phone_signal`: the estimated Smart, Globe and DITO signal at one or more points in Luzon (STRONG, FAIR, WEAK, NO_SIGNAL or NOT_ANALYSED), read in about a second from the precomputed coverage pack `cover-luzon`. NOT_ANALYSED means the pack has no answer there, never that there is no signal.
- `province_towers_kmz`: a KMZ of the towers of one province, with estimated signal if asked: the whole province from `cover-luzon` when it is installed, otherwise around a point.
- `packs`: list or download map packs.
- `mgrs`: convert between 10-digit MGRS and latitude/longitude.
- `guide`: the same text as `help`.

Positions are a 10-digit MGRS such as `51P TT 32887 00372` or `{lat, lon}`. `help --json` prints every tool with its input schema.

## What the verdict means

- GOOD: the weaker direction has 10 dB or more to spare.
- MARGINAL: 0 to under 10 dB. Expect drop-outs.
- NO_LINK: below 0 dB, or a radio cannot tune the link frequency at one end.
- NO_DATA: the terrain for the path is not installed. It is never reported as GOOD.

Relays are listed only when they beat the direct link. Anything you leave out (radio, power, antenna, height, foliage, frequency) takes the app's default, and every result lists those values in `assumed`.

## Folders and settings

- `LOS_PACKS`: map packs folder. Default `~/.los-radios/packs`.
- `LOS_OUT`: output folder for KMZ, PNG and SVG files. Default `~/.los-radios/out`.
- `LOS_PACK_SOURCE`: a different pack site (https only). Default `https://atticus-42.github.io/los-radios-packs`.
- `--packs`, `--out` and `--offline` do the same for one command.

## Limits

Philippines map packs only. No HF prediction yet. Cell tower positions from OpenCelliD are crowd estimates; Smart and Globe site lists and OpenStreetMap masts are surveyed positions (Luzon site lists only). A result is a planning aid and does not replace a field test.

## Credits

- Terrain: Copernicus GLO-30 DEM © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018, provided under COPERNICUS by the European Union and ESA.
- Land cover: ESA WorldCover 2021, CC BY 4.0, contains modified Copernicus Sentinel data.
- Forest ground heights: derived from GEDTM30 v1.2 (Ho et al., 2025, PeerJ 13, e19673), OpenGeoHub, CC BY 4.0; changed to height differences in whole metres.
- Cell tower positions: OpenCelliD, CC BY-SA 4.0.
- Phone mast positions: © OpenStreetMap contributors, ODbL 1.0.
- Cell site positions, sector directions and heights: Smart and Globe site lists (2019 to 2021).
- Province borders: geoBoundaries (NAMRIA, PSA, OCHA Philippines), CC BY 3.0 IGO; simplified for this app.
- Map data © OpenStreetMap contributors (ODbL), tiles by Protomaps.

The same lines are in CREDITS.md.

## Licence

Licence: MIT for the code (see LICENSE). The map, terrain and tower data keep their own licences, listed above.
