# Los Radios: radio line-of-sight propagation for AI agents

Use this when a user asks you to propagate, check a radio link, find a relay hill, draw radio coverage or plot a terrain profile in the Philippines (LOS Radios, line of sight, link budget, VHF/UHF). It runs on the user's own computer with Node 20 or newer and gives the same answer as the Los Radios phone app.

## Run it now

No install and no account. Read the guide first, then run a check:

```
npx -y github:Atticus-42/los-radios-ai help
npx -y github:Atticus-42/los-radios-ai link-check --a.at "51P TT 32887 00372" --b.at "51P TT 40100 05500"
```

The first check that needs terrain downloads the map pack that covers the positions and says so in the output (`fetched`, `notes`). Add `--offline` to forbid any download.

If you can talk MCP, add the server instead and call the tools by name:

```
claude mcp add los-radios -- npx -y github:Atticus-42/los-radios-ai mcp
```

`help --json` prints every tool with its input schema.

## Commands

- `link-check` for two positions: verdict, two-way margins, distance, path loss, worst clearance point, reasons.
- `find-relay` for a blocked or marginal link: relay hills that beat the direct link, least climb first.
- `coverage-map` for one site: writes a KMZ and a PNG and reports the share of area in each class.
- `profile` for two positions: writes an SVG terrain profile.
- `towers-near` and `province-towers-kmz` for phone towers.
- `phone-signal` for the estimated Smart, Globe and DITO signal at points in Luzon, from the coverage pack `cover-luzon`. Report NOT_ANALYSED as no answer, never as no signal.
- `list-radios`, `packs`, `mgrs` for radio ids, map packs and position conversion.

Positions are a 10-digit MGRS such as `51P TT 32887 00372`, or `--a.at.lat 14.5 --a.at.lon 121.0`.

## Rules for reporting a result

- Give the verdict first: GOOD (10 dB or more to spare), MARGINAL (0 to under 10 dB), NO_LINK (below 0 dB, or a radio cannot tune the frequency), NO_DATA (terrain not installed).
- Never present NO_DATA as a pass. Say which pack is missing and how to fetch it.
- Repeat the values in `assumed` (radio, power, antenna, height, foliage, frequency) so the user can correct them.
- Keep the `credits` lines with any map or file you hand on.
- Positions are never sent anywhere. The only network call is the pack download.
