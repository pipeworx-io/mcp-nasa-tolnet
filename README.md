# @pipeworx/nasa-tolnet

Ground-based ozone lidar profiles from the NASA Tropospheric Ozone Lidar Network (TOLNet): ozone against altitude above a site, with the instrument, site, principal investigator and data DOI.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2098+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `tolnet_sites(query?)` -- the network's instruments and sites (Table Mountain CA, Goddard MD, Langley VA, Hampton VA, Boulder CO, Huntsville AL, New York NY, Fort McKay Canada): instrument id, site, latitude and longitude, principal investigator, DOI and citation link. TOLNet publishes no per-instrument date range, so the answer says so and points to `tolnet_profiles`.
- `tolnet_profiles(instrument?, product?, start_date?, end_date?, limit?, page?)` -- ozone profile files, newest first: file id, file name, instrument, start and end time (UTC), product type (HIRES, CALVAL, CLIM), processing type, revision, near-real-time flag, DOI, and the total file count. Pages of 40. An empty match returns `count: 0` with the reason.
- `tolnet_profile(file_id, time?, max_levels?)` -- the ozone vertical profile in one file at the profile nearest a UTC time (the newest profile that has values when no time is given): altitude above sea level (km) against ozone mixing ratio (ppbv) and ozone number density (1e16 molecules per cubic metre). At most 200 levels, and the answer says when it reduced them (evenly spaced selection, no averaging; lowest and highest levels kept). Carries file name, DOI, citation, instrument position and fetch time. Profiles whose every level is a fill value are skipped and counted.

## Why this is not a duplicate

- `airnow` and the EPA air-quality packs report surface monitor readings. TOLNet reports ozone at heights from near the ground into the stratosphere above a site.
- `nasa-cmr` lists collection and granule metadata and returns no values. This reads the profile values themselves.
- `nasa-tempo` gives satellite column amounts; this gives the ground-based vertical structure used to check them.

## Auth

Keyless. `https://tolnet.larc.nasa.gov/api` answers without credentials (verified live 2026-12-03), so the pack declares no platform key and sends no Earthdata token. Responses are cached for 15 minutes.

## Data sources

- NASA TOLNet, hosted by the Atmospheric Science Data Center at Langley Research Center. Each response carries the instrument's data DOI (for example `10.5067/Lidar/Ozone/TOLNet/NASA-JPL`) and citation link. NASA data is US public domain; TOLNet asks users to cite the DOI and to contact the PI for some legacy products.

## Behaviour worth knowing

- TOLNet gives no ozone uncertainty in the per-file JSON this pack reads, so `uncertainty` is `null` with a note. Nothing is estimated.
- Fill values (-999 and -9.99e19) become `null`. The last profile of a day is often a partial one with no values; it is skipped, and `profiles_without_values_skipped` says how many.
- The listing is restricted to HDF GEOMS files (the ozone profile files). Surface in-situ ASCII files, images and raw uploads are not listed.
- A requested time that is more than two hours from the nearest profile in the file returns that profile with a warning and the offset in minutes.
- Altitude is above sea level, not above the instrument; the instrument altitude is in the answer.
- Not parsed: the original HDF files. The pack reads TOLNet's own JSON for the same data.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "nasa-tolnet": {
      "url": "https://gateway.pipeworx.io/nasa-tolnet/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/nasa-tolnet/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/nasa-tolnet/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/nasa-tolnet/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2098+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/tolnet_sites \
  -H 'Content-Type: application/json' \
  -d '{"query":"Table Mountain"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/tolnet_sites`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-nasa-tolnet` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/nasa-tolnet/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "nasa-tolnet": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-nasa-tolnet"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Nasa Tolnet data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
