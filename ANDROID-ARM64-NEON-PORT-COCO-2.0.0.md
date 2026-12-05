# Coco 2.0.0 — Android ARM64 NEON port

## Platform decision

The Android build targets the NDK's `aarch64-linux-android24` triple and links
against Android Bionic. A musl binary is not used. The NDK libc++ runtime is
linked statically with `-static-libstdc++`; Bionic remains the system C library.

The existing `armv8` target was sufficient to select AArch64 code generation,
but the active Ravager v3 evaluator selected scalar kernels on ARM. The NEON
code in the legacy `src/nnue.cpp` evaluator is not used by Coco 2.0 because
`COCO_FIXED_RAVAGER` selects the Ravager v3 backend. This port adds baseline
AArch64 NEON kernels to the active Ravager inference path.

## NEON kernels

- NEON piece-square accumulator row updates (signed 16-bit wrapping add/sub).
- NEON threat accumulator row updates (signed 8-bit weights widened to 16-bit).
- NEON pairwise CReLU activation with the same clipping and integer shift as scalar.
- NEON sparse first-layer matrix accumulation; the small floating-point head
  remains scalar to preserve its accumulation order and fixed search signature.
- `COCO_FORCE_SCALAR` keeps an explicit scalar reference path on ARM for CI parity.

The active NNUE backend is reported in the UCI build identity as
`nnue_backend=arm-neon`.

## Android compatibility

Ravager's aligned allocator uses `posix_memalign` on Android so the binary can
target API 24; the generic `aligned_alloc` path is retained on non-Android POSIX
platforms. The engine uses Android's Bionic libc, Android linker, PIE, and 16 KiB
ELF load-segment alignment. It does not link glibc or musl, and it does not depend
on `libc++_shared.so`.

## Network embedding

The Android workflow retrieves the matching Coco v2.0.0 source release asset,
extracts `networks/coco.nnue`, and verifies its size (89,315,360 bytes) and SHA-256
(`FFAF35D6C38389DCF30FCCE12FF9ABD7B46AB79DC3614FE1FD3EEA8D804317B0`) before
compilation. The existing `INCBIN` object embeds the exact network bytes into
the engine. No external network file is needed at runtime.

## Verification

The workflow includes a native ARM64 Linux validation job that builds both the
scalar reference and NEON backend from the same source and network, checks the
selected backend, and runs fixed-signature and standalone embedded-network
verification. A separate NDK cross-build checks the Android ELF interpreter,
AArch64 PIE type, 16 KiB load alignment, NEON instructions, and runtime library
dependencies. Device execution in DroidFish remains the final confirmation.

## Android ARM64 build variants

The Android workflow now produces two separate engine-only binaries from the same Coco source and unchanged embedded NNUE network:

- `Coco-2.0.0-Android-ARM64-NEON-Bionic`: baseline ARMv8-A + NEON (`android-arm64-neon`), for broad 64-bit ARM compatibility.
- `Coco-2.0.0-Android-ARM64-DotProd-Bionic`: ARMv8.2-A + DotProd (`android-arm64-dotprod`), for CPUs that implement the DotProd extension.

The DotProd artifact uses an explicit UDOT kernel for the active Ravager NNUE L1 layer. Since NNUE activations are unsigned bytes while weights are signed bytes, the implementation maps each signed weight `w` to unsigned `w + 128`, performs UDOT, and subtracts `128 * sum(activations)` per four-input group. This preserves the exact integer dot product. The build reports `nnue_backend=arm-dotprod` and `isa=arm64+neon+dotprod`; CI checks the final binary disassembly for `udot`.

The DotProd binary is not a universal ARM64 build: install it only on a device whose CPU supports ARMv8.2-A DotProd. The baseline NEON artifact remains the compatibility option. CI compilation and disassembly checks do not replace a real DroidFish runtime and tournament-strength test on the target phone.
