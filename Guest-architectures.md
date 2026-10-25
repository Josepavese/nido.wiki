# AMD64 and ARM64 guests

[Nido 4.10.0 - Native Wings](https://github.com/Josepavese/nido/releases/tag/v4.10.0) introduces native guest selection by default, explicit CLI `--arch`, MCP `arch` and a TUI **Arch** selector. Release binaries cover Linux, macOS and Windows on both AMD64 and ARM64.

ARM64 QEMU/UEFI profiles, architecture-aware caches and templates preserve each guest ISA. Native acceleration requires matching host/guest ISA and an available KVM, HVF or WHPX backend. Foreign guests use TCG software emulation.

**Upgrade from earlier versions:** stop VMs and close old Nido clients, install the release and run `nido migrate` once before reopening clients. The conversion saves original metadata and preserves disks, backing paths, identities, ports and credentials. The Go module remains `/v4`.

Read the [versioned architecture guide](https://github.com/Josepavese/nido/blob/v4.10.0/docs/architectures.md) for catalog variants, dependencies, the explicit migration procedure and physical hardware qualification limits. Operational instructions stay in the repository with the implementation. MCP remains local stdio, with opt-in event notifications; Glama provides discovery and local setup instructions.
