# AMD64 and ARM64 guests

The implementation is under review in [PR #336](https://github.com/Josepavese/nido/pull/336).
It has not been published as a release. The released v4.9.0 guest runtime is still
AMD64-only; native ARM64 Nido host binaries already existed for Linux and macOS.

PR #336 adds native guest selection by default, explicit CLI `--arch`, MCP `arch`
and a TUI **Arch** selector, along with ARM64 QEMU/UEFI profiles, architecture-aware
caches and templates, and a Windows ARM64 release artifact. Native acceleration
requires matching host/guest ISA and an available KVM, HVF or WHPX backend.
Foreign guests use TCG software emulation.

Read the [versioned implementation guide](https://github.com/Josepavese/nido/blob/94e4399/docs/architectures.md)
for the available catalog variants, dependencies, the explicit data-preserving
`nido migrate` procedure, and physical hardware qualification limits. Operational
instructions stay in the repository together with the implementation.
