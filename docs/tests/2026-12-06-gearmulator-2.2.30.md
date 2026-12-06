# Gearmulator 2.2.30 migration · 2026-12-06

The candidate is based on `21a4011` with the local source changes in this checkout. Gearmulator is pinned to `451e71abb1bd4c7edb35d7fc7d514456270c7218`. See [source provenance](../../src/VENDORED.md) for the scope of the import.

The microQ uses the existing 4,096-frame standard rings, DSP mapping fallback, HDI path, MIDI drain, and MPC offline preroll.

## Local verification

- **Source integration.** The upstream comparison matched the existing DSP56300, mc68k and AsmJit revisions. The Git whitespace check passed.
- **BLD-02 · ARM64 module.** **Pass.** The Linux AArch64 candidate exports only `VSTPluginMain`, requires glibc up to 2.34, and has no RPATH or RUNPATH. Module SHA-256 `3be160c7e208eaea8626f9f2882fa683a0102d83dc8f7a9b169cf3471da3a8b5`.
- **Native checks.** The imported shared synth library was exercised by the Windows x64 synthLib suite in the Xenia candidate. No microQ firmware render was run.

## MPC One Gen 2

**Not run.** The hardware session was deferred. On-device CPU, PSS and playable latency, saved-project recall, and Arrange Bounce to Audio Track (AUD-05) remain to be measured with the exact ARM64 module. For AUD-05, the bounced track must be verified after reopening with the source muted.
