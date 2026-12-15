# Flamingo File Tools

[![israeldi/flamingo-file-tools-mcp MCP server](https://glama.ai/mcp/servers/israeldi/flamingo-file-tools-mcp/badges/score.svg)](https://glama.ai/mcp/servers/israeldi/flamingo-file-tools-mcp)

Use four focused file-processing APIs from an MCP assistant. The local bridge reads a file you select, sends one deliberate request through RapidAPI, and saves new results in your selected folder.

Find Flamingo File Tools in the [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=flamingo-file-tools) under `io.github.israeldi/flamingo-file-tools`. See its [TensorBlock MCP Index profile](https://tensorblock.co/mcp/servers/github-israeldi-flamingo-file-tools-mcp-fa20e47f) for the community directory entry.

[Check the installation before adding an API key](#check-the-installation-before-adding-an-api-key) or [choose a file workflow](https://israeldi.github.io/flamingo-file-tools/).

| Task | API and subscription | Walkthrough without an API key |
| --- | --- | --- |
| Export supported MDB/ACCDB scalar tables to typed JSON or CSV ZIP | [Access File Extractor](https://rapidapi.com/IsraelDiego/api/access-file-extractor) | [Compare a CSV ZIP with typed JSON](https://github.com/israeldi/flamingo-api-examples/tree/1de73a725fcb6aaf3d85152c3149ebaf97f15ac4/access-export-formats) |
| Reduce PNG/JPEG assets inside an HTML5 advertising ZIP and check a byte budget | [CreativePack](https://rapidapi.com/IsraelDiego/api/creativepack) | [Check a sample ZIP against a byte budget](https://israeldi.github.io/creativepack/#check-the-byte-budget-before-processing) |
| Inspect or add visible text to a supported layered PDF | [PatternCopy PDF](https://rapidapi.com/IsraelDiego/api/patterncopy-pdf) | [Compare layers in an original and delivery PDF](https://israeldi.github.io/patterncopy/#compare-an-original-and-a-delivery-copy-offline) |
| Turn a supported ONIX request into an explicit book-update projection for review | [ShelfRelay ONIX](https://rapidapi.com/IsraelDiego/api/shelfrelay-onix) | [Review one book update and its field evidence](https://israeldi.github.io/shelfrelay-onix/#run-a-one-book-check-offline) |

The bridge is free source code. **Processing requires your own RapidAPI application key and a separate subscription to each API you use.** Review the current free compatibility allowance, paid plans and limits on its listing. Requests, failures and deliberate retries can consume allowance. There are no automatic processing calls on startup or tool discovery, and no automatic retries.

The optional [Flamingo File Tools skill](./skills/flamingo-file-tools/SKILL.md) helps an agent select one file task, run it deliberately, and return reviewable artifacts. Skill source version `0.2.1` includes independent Python standard-library clients for macOS/Linux, so that route needs no separate MCP bridge or pip installation. A compatible agent runs the selected script unchanged temporarily. Python 3.10+, a working HTTPS trust store, a private workspace, your private application key and a separate subscription to the selected API remain necessary. An existing private `RAPIDAPI_KEY` remains supported. The optional [private-file setup](./skills/flamingo-file-tools/references/key-setup.md) uses hidden input in the user's own Terminal on the same host and OS account as the agent; remote execution needs its own private setup route. Only the processing client reads the explicitly selected key file. Never send keys or credential files in chat. Setup does not call an API, verify a subscription or replace an existing credential. The existing MCP server is still an alternative for clients already configured to use it.

The [free Agensi listing](https://www.agensi.io/skills/flamingo-file-tools-access-pdf-zip-onix) serves approved package `v1.2`, containing skill source `0.2.1`, four temporary processing clients and the optional private key setup helper. Its public latest-approved structure contains 15 files, including five scripts. Agensi loads the selected client into a compatible agent; it does not host the processing service. Loading instructions alone makes no upload or processing request. API access and usage are separate from the free skill.

## Install

Before installing, [watch the fictional Access export walkthrough](https://israeldi.github.io/products/access-file-extractor-demo/) to see how the CSV ZIP and typed JSON represent the same tables. The recording is free to watch without an API key.

To receive future bundle release notes, [subscribe to Flamingo File Tools releases in your feed reader](https://github.com/israeldi/flamingo-file-tools-mcp/releases.atom). You can also [browse past releases](https://github.com/israeldi/flamingo-file-tools-mcp/releases).

Download the [current Flamingo File Tools MCPB bundle](https://github.com/israeldi/flamingo-file-tools-mcp/releases/latest/download/flamingo-file-tools.mcpb) and the [SHA-256 checksum file](https://github.com/israeldi/flamingo-file-tools-mcp/releases/latest/download/SHA256SUMS) into the same folder. Run `shasum -a 256 -c SHA256SUMS` in that folder to verify the bundle before opening it. The [latest official MCP Registry record](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.israeldi%2Fflamingo-file-tools/versions/latest) lists the release version and bundle SHA-256. Open the bundle in a client that supports MCP bundles and choose an empty private workspace folder for the first check. Leave the optional RapidAPI application key field empty. MCPB support varies by client. This is a standard local stdio MCP server for clients supporting that transport; it is not a remote web connector.

For manual stdio installation, use Node.js 20 or later, clone this repository and run `npm ci --omit=dev --ignore-scripts`. Configure your client to run `node /absolute/path/to/server/index.mjs` with `FLAMINGO_WORKSPACE_DIR` set to the selected folder. Leave `RAPIDAPI_KEY` unset for the first check. Keep filled client configurations out of public repositories and support reports.

### Check the installation before adding an API key

Refresh the tools in your MCP client. It should list `capabilities`, `access_extract`, `creativepack_optimize`, `patterncopy_inspect`, `patterncopy_stamp`, and `shelfrelay_preview`. Call only `capabilities` with no arguments. It returns the server version, the supported file workflows, and their requirements. The check runs locally with an empty workspace and uses no RapidAPI requests.

When you’re ready to process a file, add your RapidAPI application key through the client’s sensitive configuration field or private environment. Use an active subscription to the selected API.

### Use the skill with Skills CLI

With Node.js 22.20 or later, run this from the project where you want to use the skill. The command selects `flamingo-file-tools` from the published `v0.1.2` tag.

```bash
npx skills@1.11.0 add israeldi/flamingo-file-tools-mcp@v0.1.2 --skill flamingo-file-tools
```

To see the available skill before installing it, replace `--skill flamingo-file-tools` with `--list`. Read the [skill source](https://github.com/israeldi/flamingo-file-tools-mcp/blob/v0.1.2/skills/flamingo-file-tools/SKILL.md) before use. The skill provides workflow instructions and temporary Python clients. File processing uses your own RapidAPI key and an active subscription to the selected API.

## Try a fictional example

Copy the original files from [samples](./samples) into your workspace. They contain invented demonstration data, with hashes and provenance.

Ask your assistant to inspect a particular sample, name the destination service, explain the upload and allowance, and wait for your consent before processing. Each processing call requires `consent: true`. For example:

> Use Access File Extractor to export sample-access.accdb as JSON. I authorize uploading this fictional sample through RapidAPI for this one request.

Other examples:

- Optimize `sample-creative.zip` in lossless mode against a 150,000-byte budget. An `over_budget` result is valid and means further creative changes may be needed.
- Inspect `sample-pattern.pdf`; after reviewing compatibility, separately stamp it with `Licensed to Alex Example — Order 1042`. Inspection and stamping are two separate requests. Review the returned PDF visually at print scale and confirm every page has clear space for the text.
- Preview `sample-onix-request.json`, then review each record's status, diagnostics and proposed fields. HTTP 200 is not proof that all records were accepted. No WooCommerce store is changed.

The model can request tool calls; your MCP client controls its approval experience. Check the file and destination yourself. The required consent field does not replace your client's security controls or create permission to process someone else's files.

## Scope and results

Access handles supported local scalar tables, not forms, reports, macros, saved-query execution or linked-database migration. Its limits include 40 MiB input and 32 MiB serialized output. CreativePack handles up to an 8 MiB ZIP and preserves non-image members; a returned archive is not advertising-platform approval. PatternCopy supports a finite PDF profile, up to 20 MiB/100 pages; encrypted and unsupported documents are refused. Its visible text is editable and is not DRM.

ShelfRelay accepts the existing full JSON `records`/`policy` contract, including prior source XML when required. Its physical-ISBN, single-source profile is not universal ONIX validation, grouped print/ebook fulfilment or multi-supplier reconciliation. Limits include 100 records, 8 MiB JSON and 256 KiB per XML source. Unknown or absent fields must not be treated as zero or cleared values. Use the [WooCommerce connector](https://github.com/israeldi/flamingo-api-examples/tree/main/integrations/woocommerce) for separately reviewed store application. Use the [ShelfRelay RapidAPI OpenAPI description](https://github.com/israeldi/flamingo-api-examples/blob/f997bc1a4fdcb84e9cdfd21a8f4e2da707b40fac/shelfrelay/openapi.json) to check the gateway, required headers and request and response schemas when building your own client.

The bridge restricts input to regular files inside the selected folder, rejects symlink traversal, preserves originals and creates a new artifact directory per operation. It never extracts or executes returned ZIP members, downloads cover URLs, or writes to a storefront. Tool results return bounded status and artifact metadata rather than putting full databases, PDFs or source XML into the conversation. Artifact contents remain untrusted data.

Use a folder you control, without untrusted people or processes modifying it concurrently. Path and symlink checks are safeguards for that workspace model, not an operating-system sandbox against a hostile local writer. On POSIX systems, the workspace and traversed subdirectories must belong to your user and must not be writable by a group or other users. On Windows, choose an appropriately restricted folder using its normal ACL controls.

Review saved results against the source before using them. Keep the workspace private and manage its retention and backups. Read [data handling](./PRIVACY.md) before connecting confidential files.

## Development and verification

`npm ci --ignore-scripts` then `npm test` exercises the MCP protocol and request/output contracts with fictional fixtures and injected transports. These checks do not establish customer adoption or a new live gateway result. Bundle installation in a particular desktop client is not inferred from protocol checks.

New bridge code is MIT licensed; dependencies retain their own licenses and notices. The samples are original fictional demonstrations; the input PDF uses standard Helvetica. See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
