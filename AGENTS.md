# AGENTS.md — Fluidity: iPhone 16 Pro (iPhone17,1) / iOS 27.0.1 (24A446) port

## What this repository is
- Fluidity is an open-source iOS app that tunes SpringBoard's app open/close
  animation speed on the owner's own device by reusing the open-source Terminus
  kernel read/write technique (https://github.com/Revealer-team/Terminus) through
  Apple Neural Engine (ANE) model carriers.
- This fork (`ATTTQJ/Fluidity-iPhone16Pro-27.0.1`) is a personal port of
  upstream Fluidity (https://github.com/RomashkaTea/Fluidity) to the repo
  owner's own iPhone 16 Pro (machine `iPhone17,1`, D93AP, A18 Pro),
  iOS 27.0.1 build `24A446`, xnu-13432.2.10~2.
- Exact-build gating: the new code path runs only when
  `hw.machine == "iPhone17,1"` and `kern.osversion == "24A446"`.

## Authoritative upstream references (already validated on real hardware)
- Terminus PR #46 (iPhone17,1 / iOS 27.0 24A437, runtime-validated on a real
  iPhone 16 Pro: KASLR, KRW proof, SpringBoard RemoteCall, overlay PASS):
  https://github.com/Revealer-team/Terminus/pull/46
  - 24A437 and 24A446 arm64e kernels are byte-identical in __TEXT_EXEC and
    __DATA; the iPhone17,1 offsets in this repo
    (`Fluidity/remotecall/offsets_24a94425.h`) match PR #46 field-for-field.
  - iPhone17,1 uses the old 39-bit kernel VA layout
    (mask `0x7fffffffff`, sign `0x4000000000`).
  - Known hardware behavior: after a few consecutive runs the ANE answers
    `no ANE resources (transient; retry)` (code 54, underlying 0x5) on model
    load; a device reboot clears it and the next run passes.
- Terminus device-support integration branch: PR #44.
- Fluidity PR #1 (iPhone16,2 / 24A446 adaptation method, PR#1 approach was
  ported here in v8): https://github.com/RomashkaTea/Fluidity/pull/1

## Current state on device (v10, commit 86374ba)
- KASLR: works on device (slide cached after first run; kernelcache bundled).
- KRW init: works (`templates verified (read/write_max/write_exact/zero64)
  hwx_subtype=9`, `KRW_API INIT ready capabilities=0xbff`).
- Blocked at the first kernel read: `write64_max` model load fails with ANE
  code 54 `no ANE resources (transient; retry)` on the 3rd consecutive load in
  READ_SETUP (v8/v9 logs). v10 lowered our own ANE concurrency to 2, extended
  the retry backoff (16 attempts, cap 3 s), drains own unloads before retrying,
  and routes `KRW TRANSPORT LOAD_RETRY / THROTTLE / UNLOAD_BEGIN / UNLOAD_DONE`
  diagnostics into `Documents/Fluidity.log`.
- RemoteCall (RC DUO) has not yet run to success on this device; the v8 39-bit
  VA canonicalization + runtime proc_task/thread_ro_task derivation ported from
  PR #1 is in place but unverified past the first kernel read.
- Details: see `IPHONE16PRO_27.0.1.md` (Chinese) and `git log --oneline -12`.

## Where things live
- `sources/krw/target_profile.m` — `iphone17,1-24A446` KRWTargetProfile row.
- `sources/krw/krw.m` — kernel read/write primitives and READ_SETUP.
- `sources/krw/transport.m` — ANE model load/unload transport, retry/throttle.
- `sources/krw/krw_api.m` — krw_init/kreadbuf API, sealed-read route
  (`KRWSkipsBulkReadSession` on this target), `--krw-diag` diagnostic switch.
- `Fluidity/remotecall/offsets_24a94425.h` — RemoteCall offsets + 39-bit VA
  helpers + TerminusResolved* runtime overrides.
- `Fluidity/remotecall/duo_milestone.m` (+ `duo_worker_io.m`, `duo_milestone.h`)
  — RemoteCall path (PID lookup, exception port, thread hijack, write).
- `Fluidity/FluidityRun.m` — app entry, log file `Documents/Fluidity.log`.

## Build & test loop
- GitHub Actions `.github/workflows/build-ipa.yml` builds an unsigned IPA on
  push to `main` when `Fluidity/**`, `sources/**`, `resources/**`,
  `third_party/**`, `Fluidity.xcodeproj/**` or the workflow change.
  runs-on: macos-26-intel; artifact: `Fluidity-iPhone16Pro-27.0.1-unsigned.ipa`.
- Objective-C only, no new dependencies, keep it compiling with the checked-in
  Xcode project.

## Rules for working here
- Keep diffs minimal and scoped to the task; do not rewrite unrelated code.
- Prefer aligning with Terminus PR #46 / #44 / Fluidity PR #1 over inventing
  new approaches.
- Never change the exact-build gating (iPhone17,1 + 24A446 only).
- Never commit credentials or tokens.
- This project only targets the repo owner's own hardware.
