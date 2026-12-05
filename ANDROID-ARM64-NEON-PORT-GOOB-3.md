# GOOB 3 — Android ARM64 NEON Port

## Port decision

The existing GOOB 3 AArch64 NEON NNUE implementation is portable to Android. Its selection guard is based on `__aarch64__` / `__ARM_NEON`, and it uses the standard `arm_neon.h` intrinsics. It does not depend on Apple frameworks or macOS APIs. The same implementation is used for Apple Silicon and Android AArch64.

The handwritten NEON kernels accelerate the NNUE output/forward pass. The accumulator update loops remain ordinary C loops and are left to Clang's ARM64 auto-vectorizer. No search, evaluation, NNUE arithmetic, or network layout was rewritten.

## Android build target

- Target: `aarch64-linux-android`
- NDK: r27c (`27.2.12479018`)
- Minimum API: 24
- Compiler: `aarch64-linux-android24-clang`
- ISA: `-march=armv8-a+simd`
- Tuning: `-mtune=cortex-a76` (tuning only; does not raise the ISA baseline)
- Output: `src/bin/android/GOOB-3-android-arm64-neon`
- Executable: PIE, Android dynamic linker `/system/bin/linker64`, 16 KiB PT_LOAD alignment
- Runtime: no `libc++_shared.so`; this is a C engine linked against Android's system C runtime

The build does not require DotProd. ARMv8-A NEON is the baseline, so this binary does not rely on the A16's optional DotProd extension.

## API 24 aligned allocation

The upstream `goob_aligned_alloc()` selected C11 `aligned_alloc()` for C11 builds. Android's Bionic only introduced `aligned_alloc()` at API 28, so that path would not provide an API 24-compatible executable. On Android only, the helper now uses `posix_memalign()` and retains `free()` for release. Other platforms keep their existing allocation paths.

## Embedded network

The Android workflow downloads the official GOOB 3.0 `quantised.bin` release asset to `src/weights/quantised.bin`, then validates both file size and SHA-256 before compilation:

- Size: `6,326,336` bytes
- SHA-256: `7f18a0fbfca4b50108a190fc0c40c86c78df513ceffb378c122a2ef4781a5526`
- Release URL: `https://github.com/Gabrielkaos/ChessEngineGoobC/releases/download/3.0/quantised.bin`

`src/nnue_loader.c` already uses `INCBIN(EmbeddedNet, EVALFILE)`. The verified network is therefore assembled into the executable at build time. The resulting engine does not need an external network file at runtime. The release network, its format, and the engine's architecture constants are not modified by this port.

## Workflow verification

`.github/workflows/android.yml` is manually triggered and performs:

1. NDK r27c installation.
2. Download, size check, and SHA-256 verification of the release network.
3. Android ARM64 NEON build.
4. ELF checks for AArch64, PIE, Android linker, and 16 KiB PT_LOAD alignment.
5. Disassembly check for NEON widening multiply-accumulate instructions (`smlal` / `smlal2`).
6. Dependency check to reject `libc++_shared.so`.
7. Engine-only artifact upload with a SHA-256 checksum.

The workflow has not yet been run on GitHub Actions or on the user's Android device. Passing CI will verify the cross-build and static binary properties; a DroidFish runtime smoke test is still required to confirm device execution and NNUE loading.
