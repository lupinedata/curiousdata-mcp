# CuriousData MCP

CuriousData builds proprietary, research-grade datasets with multi-agent AI, overseen by experienced data engineers. This MCP server connects your CuriousData workspace to the AI tools you already use, such as Cursor, Claude and ChatGPT. Ask a question in plain language and the assistant finds the right dataset, reads its field dictionary, runs a read-only query and answers with the source and how fresh the data is.

Website: https://curiousdataco.com

This repository only holds listing and install details. The server is hosted by CuriousData; there is nothing to build or run locally.

## Endpoint

| | |
|---|---|
| URL | `https://curiousdataco.com/api/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth sign-in in your browser with your Google account. Revocable workspace keys from your CuriousData workspace also work. |

## Plans

Every account includes the free US Metro Migration sample dataset, so you can try the connection before buying anything. Paid workspace plans and custom datasets are listed at https://curiousdataco.com/pricing. MCP queries are subject to fair-use rate limits.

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

In Claude Code, run:

```bash
claude mcp add --transport http curiousdata https://curiousdataco.com/api/mcp
```

Then run `/mcp` inside Claude Code to sign in.

### ChatGPT

Add CuriousData as a custom connector in ChatGPT settings and use this URL:

```
https://curiousdataco.com/api/mcp
```

In Codex, add this to `~/.codex/config.toml`:

```toml
[mcp_servers.curiousdata]
url = "https://curiousdataco.com/api/mcp"
```

Then sign in:

```bash
codex mcp login curiousdata
```

### Grok Build

Install from the [Grok Build Directory](https://grok-build.directory/plugins/curiousdataco) listing (click install there), or add it by hand by putting this in Grok Build's `mcp.json`:

```json
{
  "mcpServers": {
    "CuriousDataCo": {
      "url": "https://curiousdataco.com/api/mcp"
    }
  }
}
```

Then sign in with Google (or a workspace key) when prompted.

### Other MCP clients

Any client that supports Streamable HTTP with OAuth can connect to `https://curiousdataco.com/api/mcp`.

## Try it

Once connected, ask: "Using CuriousData, list my datasets". Then ask a question the free sample can answer, for example which metros gained the most movers.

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
| `list_requests` | List Requests | List data requests and their status. |
| `get_data_request` | Get Data Request | Check the status of a data request. |
| `list_agreements` | List Agreements | List reviewed agreements linked to datasets. |
| `get_connection_status` | Get Connection Status | Show the endpoint and sign-in options. |
| `create_data_request` | Create Data Request | Create a data request. |
| `submit_data_request` | Submit Data Request | Submit a data request for review. |
| `update_data_request` | Update Data Request | Update an open data request. |
| `cancel_data_request` | Cancel Data Request | Cancel a data request. |
| `answer_request_questions` | Answer Request Questions | Answer follow-up questions on a request. |
| `draft_data_request` | Draft Data Request | Draft a request for a new dataset. |
| `get_request_quotes` | Get Request Quotes | List the quotes on a request with price, delivery time and scope. |
| `compare_quotes` | Compare Quotes | Rank the quotes on a request by cost and speed. |
| `propose_award` | Propose Award | Propose a quote for a person to approve in the portal. |
| `list_pending_approvals` | List Pending Approvals | List actions proposed by AI tools that are waiting for a person to approve. |
| `get_contract` | Get Contract | Get the agreed scope, fields, acceptance rules and price. |
| `get_latest_validation_report` | Get Latest Validation Report | Get the latest delivery status and its validation checks. |
| `get_delivery_receipt` | Get Delivery Receipt | Get the receipt and checksum for a delivery. |

Read tools are marked read-only. Tools that change a data request say so in their annotations, and awards always need a person to confirm in the CuriousData portal.

## Data and privacy

Usage records for each call keep the tool name, sizes and timing, not the text of your questions, your SQL or the rows returned. Call records are deleted after 30 days. Access tokens are stored only as hashes, and you can revoke a connection in your workspace at any time. CuriousData does not use your workspace content to train AI models. Full details are in the privacy policy.

## Registry

Listed in the official MCP Registry as `com.curiousdataco/curiousdata`. See [server.json](server.json). Also listed in the [Grok Build Directory](https://grok-build.directory/plugins/curiousdataco).

## Terms and contact

Use of the CuriousData service, its datasets and this MCP connection is governed by the Terms of service and the Privacy policy, not by the license of this repository.

- Terms of service: https://curiousdataco.com/terms
- Privacy policy: https://curiousdataco.com/privacy
- Trust center: https://curiousdataco.com/trust-center
- Contact: hello@curiousdataco.com

## License

The files in this repository are available under the MIT License. See [LICENSE](LICENSE). The license does not cover the CuriousData service or datasets, or the CuriousData name and logo, which belong to CuriousData.
