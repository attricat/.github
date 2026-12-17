## Attricat

Attricat keeps parts, documents, suppliers and machines in one place, with their change history. Underneath, it is a catalog for structured records whose shape changes over time.

You describe each kind of record with a blueprint, written in YAML. Publishing a blueprint freezes it as a revision, and every record stays on the revision it was created with until someone migrates it. Values that differ by market, language, or channel live in contexts and inherit down a tree, so you set them once and override only where needed. Publishing a record approves it for a channel, and a later edit withdraws that approval unless the blueprint lets the editor's role keep it.

People, integrations, and AI agents all change data through the same path. The server validates each change, writes it to the audit log, and keeps the previous values. An agent's changes wait for a person to approve them, unless that person turns on auto-approval for a record's conversation.

- Website: [attricat.com](https://attricat.com)
- Docs: [docs.attricat.com](https://docs.attricat.com) (English and Polish)
- Extensions: [extensions.attricat.com](https://extensions.attricat.com)

### Core and tools

| Repository | What it is |
| --- | --- |
| [attricat](https://github.com/attricat/attricat) | The core: Rust (Axum) API, `acli` command-line client, and React web app. AGPL-3.0. |
| [browser-extension](https://github.com/attricat/browser-extension) | Web Clipper for Chromium browsers and Firefox. Creates a record from the page you are on. Build it from source for now; it is not in the browser stores. |
| [attricat-extension-sdk](https://github.com/attricat/attricat-extension-sdk) | Packages, Rust crates, and guides for writing extensions. MIT. |
| [attricat-extensions](https://github.com/attricat/attricat-extensions) | The official extension registry and the source of extensions.attricat.com. MIT. |
| [attricat-render](https://github.com/attricat/attricat-render) | HTTP service that turns Typst documents into PDF or PNG. The Documents extension needs it. MIT. |

### Extensions

All of these are in the official registry and MIT-licensed.

| Repository | What it does |
| --- | --- |
| [attricat-connector-csv](https://github.com/attricat/attricat-connector-csv) | Imports and exports CSV files from the Explorer or as scheduled blueprint jobs. |
| [attricat-extension-documents](https://github.com/attricat/attricat-extension-documents) | Generates PDF datasheets, summaries, and price sheets from records. |
| [attricat-extension-formulas](https://github.com/attricat/attricat-extension-formulas) | Keeps computed fields up to date from formulas written in a blueprint. |
| [attricat-extension-nip-lookup](https://github.com/attricat/attricat-extension-nip-lookup) | Fills in a company's name and address from its Polish NIP or EU VAT number. |
| [attricat-extension-fakturownia](https://github.com/attricat/attricat-extension-fakturownia) | Syncs clients with Fakturownia both ways and issues sales invoices from records. |
| [attricat-extension-stock-valuation](https://github.com/attricat/attricat-extension-stock-valuation) | Values stock at a moving weighted average and works out production cost. |
| [attricat-extension-cutting-planner](https://github.com/attricat/attricat-extension-cutting-planner) | Plans how to cut bars and sheets from stock and remnants. Polish interface only. |
| [attricat-extension-example](https://github.com/attricat/attricat-extension-example) | Reference extension that uses nearly every part of the extension system. Read it alongside the SDK. |

### Where to start

- **Try it:** [Run Attricat on your machine](https://docs.attricat.com/operate/deployment/#try-it-on-your-machine), then follow the [Quickstart](https://docs.attricat.com/start/quickstart/) and [Core concepts](https://docs.attricat.com/start/concepts/)
- **Model your data:** [Author a blueprint](https://docs.attricat.com/builders/blueprints/) and the [Blueprint reference](https://docs.attricat.com/reference/blueprint/)
- **Extend it:** [Build an extension](https://docs.attricat.com/extensions/build/). Server code runs as a WebAssembly component, the UI is sandboxed, and an extension can do only what an administrator grants it.
- **Run it:** [Deploy Attricat](https://docs.attricat.com/operate/deployment/) and the [Configuration reference](https://docs.attricat.com/reference/configuration/)

Open bugs and feature requests as issues on the repository they concern. To run the core from source, follow [CONTRIBUTING.md](https://github.com/attricat/attricat/blob/main/CONTRIBUTING.md).
