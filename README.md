# CuriousData MCP

CuriousData provides AI-ready datasets that you query straight from your AI assistant. Ask a question in Cursor, Claude, ChatGPT or Codex, and the assistant finds the right dataset, runs a read-only query and answers with the source and how fresh it is.

Website: https://curiousdataco.com

This repository only holds listing and install details. The server is hosted by CuriousData; there is nothing to build or run locally.

## Endpoint

| | |
|---|---|
| URL | `https://curiousdataco.com/api/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth sign-in in your browser. No API key needed. |

## Install

### Cursor

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=curiousdata&config=eyJ1cmwiOiJodHRwczovL2N1cmlvdXNkYXRhY28uY29tL2FwaS9tY3AifQ%3D%3D)

Or open this deeplink directly:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=curiousdata&config=eyJ1cmwiOiJodHRwczovL2N1cmlvdXNkYXRhY28uY29tL2FwaS9tY3AifQ%3D%3D
```

Or add this to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "curiousdata": {
      "url": "https://curiousdataco.com/api/mcp"
    }
  }
}
```

Sign in when Cursor opens the CuriousData consent page.

### Claude

Open the [add connector link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CuriousData&connectorUrl=https%3A%2F%2Fcuriousdataco.com%2Fapi%2Fmcp), or go to Settings, then Connectors, then Add custom connector, and enter:

```
https://curiousdataco.com/api/mcp
```

### Claude Code

```bash
claude mcp add --transport http curiousdata https://curiousdataco.com/api/mcp
```

Then run `/mcp` inside Claude Code to sign in.

### Codex

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.curiousdata]
url = "https://curiousdataco.com/api/mcp"
```

Then sign in:

```bash
codex mcp login curiousdata
```

### ChatGPT

Add CuriousData as a custom connector in ChatGPT settings and use this URL:

```
https://curiousdataco.com/api/mcp
```

### Other MCP clients

Any client that supports Streamable HTTP with OAuth can connect to `https://curiousdataco.com/api/mcp`.

## Try it

Once connected, ask: "Using CuriousData, list my datasets".

## Tools

| Tool | Title | What it does |
|---|---|---|
| `list_workspaces` | List Workspaces | List the workspaces you can access. |
| `get_workspace_profile` | Get Workspace Profile | Show settings and counts for a workspace. |
| `list_catalog_listings` | List Catalog Listings | List live catalog datasets available to a workspace. |
| `list_datasets` | List Datasets | List datasets in a workspace. |
| `find_datasets` | Find Datasets | Find datasets that can answer a question. |
| `describe_dataset` | Describe Dataset | Show a dataset's columns, types and notes. |
| `query_dataset` | Query Dataset | Run a read-only SQL query against a dataset. |
| `list_dataset_releases` | List Dataset Releases | List published citable releases for a dataset. |
| `get_dataset_release` | Get Dataset Release | Get metadata and citations for a release. |
| `read_dataset_release` | Read Dataset Release | Read rows from a citable release snapshot. |
| `get_data_request` | Get Data Request | Check the status of a data request. |
| `get_connection_status` | Get Connection Status | Show the endpoint and sign-in options. |
| `draft_data_request` | Draft Data Request | Draft a request for a new dataset. |
| `create_data_request` | Create Data Request | Create a data request. |
| `submit_data_request` | Submit Data Request | Submit a data request for review. |
| `update_data_request` | Update Data Request | Update an open data request. |
| `cancel_data_request` | Cancel Data Request | Cancel a data request. |
| `answer_request_questions` | Answer Request Questions | Answer follow-up questions on a request. |
| `compare_quotes` | Compare Quotes | Rank the quotes on a request by cost and speed. |
| `propose_award` | Propose Award | Propose a quote for a person to approve in the portal. |
| `get_delivery_receipt` | Get Delivery Receipt | Get the receipt and checksum for a delivery. |

Read tools are marked read-only. Tools that change a data request say so in their annotations, and awards always need a person to confirm in the CuriousData portal.

## Registry

Listed in the official MCP Registry as `com.curiousdataco/curiousdata`. See [server.json](server.json).

## Legal

- Privacy policy: https://curiousdataco.com/privacy
- Terms: https://curiousdataco.com/terms

## License

MIT. See [LICENSE](LICENSE).
