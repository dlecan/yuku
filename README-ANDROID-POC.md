# PoC: android-arm64 bindings for yuku (Termux / bionic)

**Status: working.** `yuku-parser.node` and `yuku-codegen.node` built natively on
an Android phone (Termux, aarch64), loaded by Termux's node 24 (bionic), and
verified end to end through the published JS wrappers of `yuku-parser@0.6.5` /
`yuku-codegen@0.6.5`: `parse` → `strip`/`minify` produce correct output.

## Why

Node on Android reports `process.platform === "android"`, so the binding loader
looks for `@yuku-codegen/binding-android-arm64` — a package that does not exist.
Everything else in the tsdown toolchain already ships android-arm64 bindings
(`@rolldown/binding-android-arm64`, `@oxc-parser/binding-android-arm64`,
`@swc/core-android-arm64`); yuku is the only missing link, which breaks
`tsdown` on Termux with:

```
Error: Failed to load native binding for android-arm64.
  - Cannot find module '@yuku-codegen/binding-android-arm64/yuku-codegen.node'
```

## What this branch contains

- `build.zig.zon` pinned to [`dlecan/napi-zig#android-arm64-poc`](https://github.com/dlecan/napi-zig/tree/android-arm64-poc), which adds:
  - an `android_arm64` platform (Zig triple `aarch64-linux-android`: `os_tag = .linux`,
    `abi = .android`, npm `os: ["android"], cpu: ["arm64"]`, suffix `android-arm64`);
  - an android-ABI check in `Platform.fromTarget` so a bionic host is not
    misclassified as linux-gnu;
  - a `-Dlibc-file` build option forwarded to android addon compiles (see below).
- `termux-libc.txt`: the libc paths file used on the device.
- This README.

The JS loader needs **no change**: it already computes the `android-arm64`
suffix at runtime.

## Building on the device (Termux)

```sh
pkg install zig   # 0.16.0

# bionic link inputs: crt objects come from the Termux toolchain, but
# libc/libm/libdl live in /system/lib64. Merge them into one dir because the
# zig libc file has a single crt_dir:
mkdir -p .libc-sysroot && cd .libc-sysroot
ln -sf /system/lib64/libc.so /system/lib64/libm.so /system/lib64/libdl.so .
ln -sf $PREFIX/lib/crtbegin_so.o $PREFIX/lib/crtend_so.o .
cd ..

zig build -Doptimize=ReleaseFast -Dlibc-file=termux-libc.txt
# → zig-out/lib/{yuku-parser,yuku-codegen,yuku-analyzer}.node

# npm scaffold (validates fromTarget host resolution → android-arm64):
zig build -Dnpm -Dnpm-host -Dnpm-only=yuku-codegen,yuku-parser \
  -Dlibc-file=termux-libc.txt -Doptimize=ReleaseFast
# → zig-out/npm/yuku-codegen/@yuku-codegen/binding-android-arm64/{package.json,yuku-codegen.node}
```

Known Termux quirk (device-side only, not needed in CI): Android forbids hard
links in app storage, and the `std.Build.Step.Options` cache write uses
`File.Atomic.link()`. Building on-device currently requires patching that call
to the rename-based `replace()` in the installed Zig std
(`$PREFIX/lib/zig/lib/std/Build/Step/Options.zig`).

## Notes for upstream CI (cross-compiling from Linux)

Zig bundles no bionic libc/crt, so the release job needs the Android NDK
(preinstalled on GitHub `ubuntu-latest` runners): point a `zig libc` file at the
NDK sysroot (`crt_dir` = `.../sysroot/usr/lib/aarch64-linux-android/<api>`,
includes = `.../sysroot/usr/include`) and pass it via `-Dlibc-file`. Publishing
does not require running the binaries; rolldown/oxc/swc publish android-arm64
the same way (build-only).

## Verified output

```js
const { parse } = await import(".../yuku-parser/index.js");
const { strip, minify } = await import(".../yuku-codegen/index.js");
const src = "const greet = (name: string): string => `salut ${name}`;\ninterface Foo { bar: number }\nexport { greet };";
const { program } = parse(src, { lang: "ts" });
strip(program).code
// → const greet = (name) => `salut ${name}`;
//   export { greet };
```

Device: Android/Termux, aarch64, node v24.18.0 (Termux `nodejs-lts`), zig 0.16.0.

Side note found while testing: calling `binding.strip()` with a plain (non
`encode()`d) object segfaults the addon instead of throwing — the native entry
points could validate their input; potential separate issue.
