# OKHAM

OKHAM develops open, vendor-neutral contracts for systems and agents. Its contracts give teams a shared way to describe a workflow, the rules that govern it, the functions it calls and the data those functions exchange. A project can use them with its existing code.

[OKHAM.org](https://okham.org/) · [Contract map in English](https://okham.org/doc/) · [Mapa de contratos en castellano](https://okham.org/es/doc/)

## Standards

The **0.2.0-rc.1 release candidate** contains eight draft contract families. The schemas and examples for this edition are available in [OKHAM Specs](https://github.com/Okham-org/okham-specs). [Release notes](https://github.com/Okham-org/okham-specs/releases/tag/v0.2.0-rc.1)

### Primary contracts

| Contract | What it describes |
| --- | --- |
| [OBC · Open Business Contract](https://okham.org/doc/read/specs-obc-0.2.0-spec) | The steps in a workflow and the transitions between them. |
| [OPC · Open Policy Contract](https://okham.org/doc/read/specs-opc-0.2.0-spec) | The conditions that determine whether an action is allowed. |
| [OFR · Open Function Registry](https://okham.org/doc/read/specs-ofr-0.2.0-spec) | A callable operation, its inputs, its outputs and its declared effects. |
| [OTC · Open Type Contract](https://okham.org/doc/read/specs-otc-0.2.0-spec) | Shared types for the data, objects and relationships a project uses. |

### Additional contracts

| Contract | When to use it |
| --- | --- |
| [OLR · Open Linting Ruleset](https://okham.org/doc/read/specs-olr-0.2.0-spec) | Share the rules used to check a project’s contracts or code. |
| [OVR · Open Validation Report](https://okham.org/doc/read/specs-ovr-0.2.0-spec) | Record what a verification run checked and what it found. |
| [OUCC · Open UI Component Contract](https://okham.org/doc/read/specs-oucc-0.2.0-spec) | Describe a reusable interface component. |
| [OSR · Open Snippet Registry](https://okham.org/doc/read/specs-osr-0.2.0-spec) | Share a reusable implementation, its language and the environment it requires. |

For example, OFR can describe how to request a delivery slot. OSR can describe a Python implementation of that operation for another project to reuse.

The [active registry](https://okham.org/registry/contracts.json) lists the current families. The [version index](https://okham.org/registry/latest.json) records their latest and stable editions. For a project pinned to 0.1.0, use the [archived specifications, schemas and examples](https://github.com/Okham-org/okham-specs/tree/main/archive/0.1.0).

## For agents and tool builders

Use the [schema directory](https://github.com/Okham-org/okham-specs/tree/main/schemas) to find a versioned JSON Schema. Clients using the Model Context Protocol can find the connection details in the [MCP setup guide](https://okham.org/setup/) or the [machine-readable discovery document](https://okham.org/.well-known/mcp.json).

## Contributing

Issues and pull requests are welcome in [OKHAM Specs](https://github.com/Okham-org/okham-specs). For a proposed change, explain which ambiguity it resolves, identify the affected edition and include an example or a conformance check. Update the documentation and registry references, and add migration notes when existing consumers need to adapt.

Each repository includes its license. For product and runtime projects, see [Okham-io](https://github.com/Okham-io).
