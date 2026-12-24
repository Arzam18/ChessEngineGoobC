# Ayano 0.11.0 — Android ARM64 merge notes

Upstream base commit: f8e318574c575d51e9bfe27a0b37e199f9b5c8bb (2026-12-23)
Previous Android-port base: 8724c81c291b40e22be16cb819946864a86bcc49 (2026-12-06)

## Carried forward / adapted

- Restored AArch64 NEON NNUE kernels for accumulator row updates, SCReLU output,
  pairwise activations, baseline deep-head first layer, and floating-point layers.
- Retained the optional SDOT first-layer kernel behind `__ARM_FEATURE_DOTPROD`.
- Added Linux/Android `HWCAP_ASIMDDP` runtime detection before running a DotProd build.
- Kept the newer upstream AVX2 `maddubs` kernel and scalar fallback unchanged.
- Kept the current network data layout and engine/search source from upstream.
- Restored host-native NNUE embedding helper support for cross-compilation.
- Replaced the new upstream x86-only `_mm_prefetch` use with MSVC-x86 or GCC/Clang
  `__builtin_prefetch` selection (AArch64 maps to PRFM).
- Added Android API 24 / NDK r27c CI builds for separate NEON and DotProd variants,
  with static libc++, 16 KiB ELF segment alignment, and disassembly checks.

## Network

The supplied archive includes `nets/README.md` but not `nets/default.nnue`. The workflow
checks the actual checked-out fork. When the network exists (including via Git LFS), it
builds a host-native `embed_net` tool and embeds the network into both Android executables.
Without the network, it labels the artifacts `no-embedded-net`; Ayano then uses classical
evaluation unless an NNUE is loaded through `EvalFile`.

## Validation status

The merge is source-adapted. Run host unit tests and Android NDK CI before device/tournament
use. A DotProd artifact must only be run on an ARM64 device exposing `HWCAP_ASIMDDP`.
