# GOOB 4-BETA — Android ARM64 NEON Port

This carries the Android ARM64 build support from the GOOB 3 Android snapshot onto the newer GOOB 4-BETA source without copying the old engine or NNUE implementation.

## Engine and NNUE compatibility

- The new source is the base. Search, time management, board state, NNUE layout, network trailer validation, and current GOOB 4 Phase 3.3 network configuration remain upstream.
- The new `src/nnue_loader.h` already contains an ARM64 NEON implementation for both the standard SCReLU path and the optional Pairwise CReLU path. Those kernels are preserved, not replaced with GOOB 3 code.
- The production network expected by this source is the GOOB 4 Phase 3.3 model at `src/weights/quantised.bin`: 6,326,336 bytes, SHA-256 `ea94179289f76eb83973bdaee8f6b1b81675ac71ba0695c5515cc19da99842f4`.
- The GOOB 3 network has the same nominal file size but a different SHA-256 and must not be substituted for the current production model.

## Android target

- ABI: `arm64-v8a` / AArch64
- Minimum API: 24
- NDK: r27c (`27.2.12479018`)
- ISA: ARMv8-A NEON (`-march=armv8-a+simd`), tuned for Cortex-A76 scheduling
- Output: `src/bin/android/GOOB-4-BETA-android-arm64-neon`
- ELF: PIE, Android linker, 16 KiB `PT_LOAD` alignment
- Runtime network: embedded into the executable through the existing `INCBIN` path; no external network file is needed at runtime

There is no separate DotProd target in this port. The current GOOB NEON kernels use 16-bit quantized weights/activations and widening 16-bit multiply-accumulate operations. Replacing this arithmetic with an int8 SDOT path would require a separately validated quantization change; the port does not alter evaluation precision or network semantics.

## Build

The GitHub Actions workflow expects the exact GOOB 4 Phase 3.3 network to be present in the fork at `src/weights/quantised.bin`. It verifies its size and SHA-256 before compiling, rather than downloading the old GOOB 3 network or silently substituting another model.

The target can also be invoked with the NDK compiler:

```sh
make -C src TARGET=android \
  CC="$ANDROID_NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android24-clang" \
  NNUE_MIRROR=1 NNUE_KING_BUCKETS=4 NNUE_HIDDEN_SIZE=1024 NNUE_PAIRWISE=0 \
  android -j4
```

The API-24 aligned allocator uses `posix_memalign`; Android's C11 `aligned_alloc` is not available on all API-24 devices. The executable embeds the validated network and does not require a runtime `.nnue` file.

## Validation in CI

The workflow checks Android/AArch64/NEON compiler macros, verifies the binary is an AArch64 PIE with `/system/bin/linker64`, checks every `PT_LOAD` segment for 16 KiB alignment, rejects `libc++_shared.so`, and inspects the disassembly for NEON widening multiply-accumulate instructions. It also rejects SDOT in this ARMv8-A baseline artifact.

A successful cross-build still needs a device-side UCI smoke test before tournament use.
