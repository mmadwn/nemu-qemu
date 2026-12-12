# Nemu engine fork

Fork of AOSP `platform/external/qemu` used by [nemu-mac](https://github.com/mmadwn/nemu-mac).

- Base: upstream `emu-36-1-release`, commit `9f0811e72acfc46edc39d3d0baedd796f7d03309`.
- Tree: `git archive` of the working fork (build outputs excluded).
- This commit is a snapshot plus the six local commits; the same six are in
  `nemu-patches/` as `git format-patch` files.

## Local changes

1. `build: allow building with Command Line Tools (no full Xcode)`
2. `crashreport: do not spawn crashpad when built with OPTION_CRASHUPLOAD=NONE`
3. `fix(grpc): keep display aspect for screenshot sizing`
4. `feat(grpc): report display-oriented frames when asked`
5. `build: raise vendored cmake_minimum_required to 3.5`
6. `fix(quickboot): keep the last snapshot when a save is skipped`

## Building

Not standalone. The emulator engine is built from a full AOSP checkout
(`nemu-engine`), with this tree at `aosp/external/qemu`; see
[`scripts/build-engine.sh`](https://github.com/mmadwn/nemu-mac/blob/main/scripts/build-engine.sh)
in nemu-mac. Outputs land in `objs/qemu/darwin-aarch64/`.

License and notices are those of the upstream project (GPLv2 and the
component licenses in this tree).
