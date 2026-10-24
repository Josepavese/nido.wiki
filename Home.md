# Nido field guide

**Real VMs. Agent-ready.**

Nido manages local QEMU virtual machines through the CLI, terminal dashboard and stdio MCP. Use this wiki to find the right guide; operational instructions live in the repository so they can change together with the code.

## Start here

- [Quickstart and product overview](https://github.com/Josepavese/nido#readme)
- [Documentation index](https://github.com/Josepavese/nido/blob/main/docs/README.md)
- [Install Nido](https://github.com/Josepavese/nido/blob/main/installers/README.md)
- [Connect an MCP client](https://github.com/Josepavese/nido/blob/main/docs/mcp.md)

## Work with VMs

- [Provisioning, SSH, ports, templates and 9p sharing](https://github.com/Josepavese/nido/blob/main/docs/usage.md)
- [Images, catalog refresh and blueprints](https://github.com/Josepavese/nido/blob/main/docs/images.md)
- [Windows hosts and evaluation guests](https://github.com/Josepavese/nido/blob/main/docs/windows.md)
- [Reusable agent testing skill](https://github.com/Josepavese/nido/blob/main/docs/agent-skills.md)
- [CLI JSON contract](https://github.com/Josepavese/nido/blob/main/docs/CLI_JSON_SPEC.md)
- [Terminal themes](https://github.com/Josepavese/nido/blob/main/docs/customization.md)

## Build and maintain

- [Contributing](https://github.com/Josepavese/nido/blob/main/CONTRIBUTING.md) and [testing](https://github.com/Josepavese/nido/blob/main/TESTING.md)
- [Runtime architecture and hardware qualification](https://github.com/Josepavese/nido/blob/main/docs/ARCHITECTURE.md)
- [Maintainer tools](https://github.com/Josepavese/nido/blob/main/docs/MAINTAINERS.md)
- [Distribution channels](https://github.com/Josepavese/nido/blob/main/docs/DISTRIBUTION.md)
- [Roadmap](https://github.com/Josepavese/nido/blob/main/docs/ROADMAP.md) and [changelog](https://github.com/Josepavese/nido/blob/main/CHANGELOG.md)

## Which version does a guide describe?

Links above follow current `main`. For an installed release, select its tag in the repository file view and compare `nido help` or `nido mcp-help`. Use the actual catalog for available image versions, rather than a copied OS release list. VM creation, guest readiness and physical hardware qualification are separate claims. Preserve useful guest data before deleting a disposable VM.

## Shared local events in v4.8.7

[Release v4.8.7](https://github.com/Josepavese/nido/releases/tag/v4.8.7) ships
synchronized terminal dashboards and opt-in MCP resource notifications with
filters and mute. The [event catalog and delivery contract](https://github.com/Josepavese/nido/blob/v4.8.7/docs/events.md)
own the behavior and qualification checkpoint.

Update with `nido update`, then reopen TUI/MCP sessions to load the new binary.
Existing VM data and processes are preserved. QMP monitor coverage begins at
its next ordinary VM start; filesystem/process observation is immediate.
