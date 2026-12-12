---
name: los-radios
description: Radio line-of-sight propagation for the Philippines with the LOS Radios engine. Use when asked to propagate a radio link, do a link check or link budget for VHF/UHF radios, find a relay hill, draw radio coverage or a coverage map, plot a terrain profile, look up phone towers near a point, or check phone signal (Smart, Globe, DITO) at a point. Triggers on propagate, line of sight, link check, radio coverage, relay, LOS Radios, MGRS.
---

# Los Radios: radio line-of-sight propagation

Los Radios answers "can these two radios talk" over Philippine terrain, using the same engine as the Los Radios phone app. It runs locally with Node 20 or newer. Positions never leave the computer.

## When to use

The user gives two positions (MGRS or latitude and longitude) and wants to know if a radio link works, where a relay should go, or how far one site covers.

## How

1. Read the guide: `npx -y github:Atticus-42/los-radios-ai help`
2. Check a link: `npx -y github:Atticus-42/los-radios-ai link-check --a.at "51P TT 32887 00372" --b.at "51P TT 40100 05500"`
3. If it is MARGINAL or NO_LINK, look for a relay: `npx -y github:Atticus-42/los-radios-ai find-relay --a.at "51P TT 32887 00372" --b.at "51P TT 40100 05500"`
4. For one site's reach, write a map: `npx -y github:Atticus-42/los-radios-ai coverage-map --site.at "51P TT 32887 00372" --radiusKm 5`
5. For phone signal at a point in Luzon: `npx -y github:Atticus-42/los-radios-ai phone-signal --at "51P TT 32887 00372"` (it reads the coverage pack cover-luzon; NOT_ANALYSED means no answer, never no signal).

Leave out radio, power, antenna, height, foliage and frequency to use the app defaults; pick a radio with `list-radios`. If an MCP server is better for your client, add it with `claude mcp add los-radios -- npx -y github:Atticus-42/los-radios-ai mcp`.

## Reading the answer

- Verdicts: GOOD is 10 dB or more to spare, MARGINAL is 0 to under 10 dB, NO_LINK is below 0 dB or a radio that cannot tune the frequency, NO_DATA means the terrain is not installed. Never report NO_DATA as a pass.
- Report the verdict first, then the margin, then the plain reasons.
- Repeat the `assumed` list so the user can correct a default.
- The first run downloads the map pack for the area and lists it in `fetched`. Use `--offline` to forbid downloads.
- Files (KMZ, PNG, SVG) are written to the output folder named in the answer.
