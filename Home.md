# Nido field guide

**Real VMs. Agent-ready.**

Nido manages local QEMU virtual machines through the CLI, terminal dashboard and stdio MCP. Use this wiki to find the right guide; operational instructions live in the repository so they can change together with the code.

## Start here

- [Quickstart and product overview](https://github.com/Josepavese/nido#readme)
- [Documentation index](https://github.com/Josepavese/nido/blob/main/docs/README.md)
- [Install Nido](https://github.com/Josepavese/nido/blob/main/installers/README.md)
- [Connect an MCP client](https://github.com/Josepavese/nido/blob/main/docs/mcp.md)

## Work with VMs

- [AMD64 and ARM64 guest support under review](Guest-architectures)

- [Provisioning, SSH, ports, templates and 9p sharing](https://github.com/Josepavese/nido/blob/main/docs/usage.md)
- [Images, catalog refresh and blueprints](https://github.com/Josepavese/nido/blob/main/docs/images.md)
- [Windows hosts and evaluation guests](https://github.com/Josepavese/nido/blob/main/docs/windows.md)
- [Reusable agent testing skill](https://github.com/Josepavese/nido/blob/main/docs/agent-skills.md)
- [CLI JSON contract](https://github.com/Josepavese/nido/blob/main/docs/CLI_JSON_SPEC.md)
- [Terminal dashboard and responsive preview](Terminal-dashboard)
- [Terminal themes](https://github.com/Josepavese/nido/blob/main/docs/customization.md)

## Build and maintain

- [Contributing](https://github.com/Josepavese/nido/blob/main/CONTRIBUTING.md) and [testing](https://github.com/Josepavese/nido/blob/main/TESTING.md)
- [Runtime architecture and hardware qualification](https://github.com/Josepavese/nido/blob/main/docs/ARCHITECTURE.md)
- [Maintainer tools](https://github.com/Josepavese/nido/blob/main/docs/MAINTAINERS.md)
- [Distribution channels](https://github.com/Josepavese/nido/blob/main/docs/DISTRIBUTION.md)
- [Roadmap](https://github.com/Josepavese/nido/blob/main/docs/ROADMAP.md) and [changelog](https://github.com/Josepavese/nido/blob/main/CHANGELOG.md)

## Which version does a guide describe?

Links above follow current `main`. For an installed release, select its tag in the repository file view and compare `nido help` or `nido mcp-help`. Use the actual catalog for available image versions, rather than a copied OS release list. VM creation, guest readiness and physical hardware qualification are separate claims. Preserve useful guest data before deleting a disposable VM.

## Room to Roost in v4.9.0

[Release v4.9.0](https://github.com/Josepavese/nido/releases/tag/v4.9.0) brings an
adaptive TUI kit, compact dialogs and signed APT/DNF distribution. See the
[terminal preview](Terminal-dashboard), [changelog](https://github.com/Josepavese/nido/blob/v4.9.0/CHANGELOG.md)
and [installation guide](https://github.com/Josepavese/nido/blob/v4.9.0/installers/README.md).

Update with `nido update`, then reopen TUI/MCP sessions to load the new binary.
VM data and processes are preserved. The [shared event contract](https://github.com/Josepavese/nido/blob/v4.9.0/docs/events.md)
owns dashboard synchronization and opt-in MCP notifications.
