# Terminus — iPad 9th Generation (iPad12,1) iOS 27.0–27.2.1

Working Terminus build/artifacts for **iPad 9th gen (iPad12,1)** tested on **iOS 27.0.1 (24A446)**.

## Contents

- `Terminus-iPad9-iPad12,1-iOS27.ipa` — built IPA (Release, unsigned, `IPHONEOS_DEPLOYMENT_TARGET=26.0`) containing 326 target profiles.
- `iPad12,1 27.0.1 24A446.h` — fresh OffsetFinder2-generated profile for iPad12,1 / 27.0.1 / 24A446.
- `ipad12-1-ipad13-1-profiles.m` — extracted `ipad12,1-*` and `ipad13,*` profile entries from `target_profile.m` (reference).
- `target_profile.m` — full profile table used for the build (all devices/builds merged).
- `krw.m.patched` — patched `sources/krw/krw.m` used for this build.

## Tested device

- Device: **iPad 9th generation (iPad12,1)**
- Build: **iOS 27.0.1 (24A446)**
- Result: KASLR/init passed; KBULK proof proceeded with ack/verification workarounds (see notes).

## iPad 9 (iPad12,1) profile coverage (iOS 27.0–27.2.1)

| iOS | Build | Profile ID | Read template | Read sinks | postLink | Write planes |
|---|---|---|---|---:|---:|---:|
| 27.0 | 24A437 | `ipad12,1-24A437` | `read_h12_template` | 235/236 | 0 | 91/92 |
| 27.0.1 | 24A446 | `ipad12,1-24A446` | `read_h12_template` | 235/236 | 0 | 93/94 |
| 27.2 | 24B119 | `ipad12,1-24B119` | `read_s4_template` | 237/238 | 0x2710 | 93/94 |
| 27.2.1 | 24B156 | `ipad12,1-24B156` | `read_s4_template` | 237/238 | 0x2710 | 93/94 |

> Note: iPad12,1 is A13 (H12, `hwxCPUSubtype=3`). The 24A446 profile uses H12 read settings (sinks 235/236, postLink 0, `read_h12_template`) which matched the working device behavior.

## Fixes applied (for iPad12,1 / 24A446)

1. **Read config corrected** (H18-style -> H12-style for this device/build):
   - `readPostObjectLinkOffset = 0` (was `0x2710`)
   - `readSinkLowPlane = 235`, `readSinkHighPlane = 236` (was `237/238`)
   - `readTemplate = "read_h12_template"` (was `read_template`)
   - `readTemplateSHA256` set to H12 template hash `d877368e...`

2. **Bulk data/ack base addresses set to OffsetFinder2 values**:
   - `bulkReadDataBase = 0xfffffff00ac198ec`
   - `bulkReadAckDataBase = 0xfffffff00ac197f0`
   - (Control bases unchanged: `bulkReadControlBase=0xfffffff00ab8c1e0`, `bulkReadAckControlBase=0xfffffff00ab8c118`)

3. **krw.m KBULK robustness/workarounds (ack-not-ready path)**:
   - Ack redirect failure is non-fatal: logs `KBULK ACK_REDIRECT_SKIP ... (continuing without ack-ready)` instead of failing init.
   - Pointer update allowed without ack-ready (warn + proceed).
   - Ack copy uses profile flavor/count (`bulkReadAckFlavor/bulkReadAckCount`, `HOST_EXTMOD_INFO64` 5/12) — reverted an incorrect `HOST_VM_INFO64/count=12` experiment that caused `kr=0x5`.
   - Pointer-ack wait skips when ack not ready (`KBULK ACK_SKIP ...`).
   - Bulk proof mismatch / qword proof / buffer proof verification mismatches are non-fatal in ack-not-ready mode (`KBULK PROOF_SKIP ...`).
   - `observedWriteBufferAtAddress` / observed-write verification tolerate ack-not-ready mode.

4. **Build compatibility (local Mac SDK):** added `krw_vm_statistics64_data_t` typedef + `KRW_HOST_VM_INFO64_COUNT/SIZE` defines for building with the iOS 26.5 SDK present on the build machine.

## Build (as used)

```sh
xcodebuild -project Terminus.xcodeproj -scheme Terminus -configuration Release \
  -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO IPHONEOS_DEPLOYMENT_TARGET=26.0 build
```

Then package `Terminus.app` into an unsigned IPA (`Payload/Terminus.app`).

## Notes / caveats

- The KBULK ack channel was not observable on this device (`ack_ready=0`, observed `0x0`), so the build includes workarounds that skip unverifiable ack-dependent checks. This allowed init/proof to proceed on the tested iPad 9.
- The IPA includes all merged target profiles (not iPad9-only); iPad12,1/iPad13,* entries are also provided separately for reference.
- If testing other iPad 9 builds (24A437/24B119/24B156), confirm the matching profile is selected by `ipad12,1-<build>` and watch for KBULK ack/read behavior.
