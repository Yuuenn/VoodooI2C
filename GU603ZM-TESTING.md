# GU603ZM controller polling test

This branch is an isolated source experiment for the ASUS ROG Zephyrus M16
GU603ZM. It does not modify or deploy an OpenCore EFI.

## Hardware scope

- Intel Alder Lake I2C1 controller: `8086:51E9`
- ACPI controller path: `\_SB.PC00.I2C1`
- Controller interrupt: APIC GSI 52
- Touchpad: `ASUE120D` / ELAN1010 at I2C address `0x15`
- Touchpad ACPI node: `\_SB.PC00.I2C1.ETPD`
- Touchpad interrupt: APIC GSI 100

The device-level `-vi2c-force-polling` option does not replace the controller
interrupt. This branch adds a separate, opt-in controller polling fallback.

## Source and dependency baseline

- VoodooI2C: `927797d4fcf5aaf2f4ccddd3daafd93f53d3adbf`
- MacKernelSDK: `3f750085caa17ec3a7880f11c11bf4f48cd6a164`
- VoodooInput SDK: release `1.1.6`

The source branch is `codex/gu603zm-controller-polling`. MacKernelSDK and
VoodooInput are ignored build dependencies and are not included in commits.

## Build

A complete Xcode installation is required. Command Line Tools alone are not
enough. Build both Debug and Release products with an explicit developer path,
without changing the machine-wide `xcode-select` setting:

```bash
env DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
  xcodebuild -workspace VoodooI2C.xcworkspace \
  -scheme VoodooI2C \
  -derivedDataPath build \
  -jobs 1 \
  -configuration Debug \
  CODE_SIGNING_ALLOWED=NO
env DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
  xcodebuild -workspace VoodooI2C.xcworkspace \
  -scheme VoodooI2C \
  -derivedDataPath build \
  -jobs 1 \
  -configuration Release \
  CODE_SIGNING_ALLOWED=NO
```

Expected archives are written below `build/Build/Products/Debug` and
`build/Build/Products/Release`.

### Verified build

Both configurations were built successfully on 2026-11-22 with Xcode 26.6
(`17F113`) and the macOS 26.5 SDK. The resulting core binaries are x86_64
Mach-O kext bundles. The archives passed `unzip -t`, and both copies of the
core kext contain the embedded VoodooGPIO, VoodooI2CServices, and VoodooInput
plugins.

SHA-256 checksums for this build:

```text
9d5c30c967a9f787e15c60ebf0100c9558bc7b92d4861df8fc1594e79ec5722f  Debug/VoodooI2C.kext/Contents/MacOS/VoodooI2C
74b02107f463b5acd0d0db1f58b51af49d2a081188cd1b267a269ba8919a488e  Debug/VoodooI2C-2.9.1-DEBUG.zip
8465e49521f942f2db147c61e9057e2c970d33f910500f371e5bf7fbf3d7e67c  Release/VoodooI2C.kext/Contents/MacOS/VoodooI2C
caaa97b00d63b7c8177aa8c56908350864aae182e91286d538fe6c103aadda37  Release/VoodooI2C-2.9.1-RELEASE.zip
```

The Release core's undefined-symbol set is identical to a clean build of the
upstream baseline (339 symbols). In particular, this branch introduces no new
unresolved helper or ACPI parser symbols.

Before any deployment, verify the Release core contains the opt-in marker and
record its checksum:

```bash
strings build/Build/Products/Release/VoodooI2C.kext/Contents/MacOS/VoodooI2C \
  | rg 'Controller polling mode enabled'
shasum -a 256 \
  build/Build/Products/Release/VoodooI2C.kext/Contents/MacOS/VoodooI2C
```

## Activation

The default interrupt path is unchanged. Controller polling can be enabled
globally with `-vi2c-controller-polling`, or only on I2C1 by injecting an empty
`controller-polling` property on PCI device `00:15.1`. Per-controller activation
is preferred on the GU603ZM so I2C0 can retain its normal interrupt path.

The touchpad still requires `-vi2c-force-polling` unless a valid GPIO route is
found. These are separate modes:

- `-vi2c-controller-polling`: controller transfer completion
- `-vi2c-force-polling`: touchpad input report polling

## First-boot success criteria

Do not evaluate gestures until all of the following are present:

1. `Controller polling mode enabled` for I2C1.
2. `VoodooI2CControllerDriver` below the I2C1 controller nub.
3. An ETPD `VoodooI2CDeviceNub` with address `0x15`.
4. A successful I2C HID descriptor read.
5. A `VoodooI2CHIDDevice` instance.

On timeout, preserve the register snapshot printed by the driver: controller
enable/status, raw interrupt status, abort source, and TX/RX FIFO levels.

Do not combine the first controller-polling boot with GPU, wireless, ACPI IRQ,
or other EFI experiments.

## Validated result

The per-controller fallback was validated on the GU603ZM on 2026-11-22 with
VoodooI2C 2.9.1 and VoodooInput 1.1.6. Only I2C1 had the
`controller-polling` device property; global controller polling was not used.
The existing `-vi2c-force-polling` device-level fallback remained enabled.
The hardware test used a Release core with SHA-256
`90f0f64ea4253766d21d58137eee6c658d89e77723ab57a3a098833e90491437`.
The branch was subsequently rebased onto upstream `927797d`; `git range-diff`
confirmed that the controller-polling source change was unchanged, and both
configurations were rebuilt with the checksums above.

The complete runtime chain attached successfully:

```text
I2C1 (8086:51E9)
└─ VoodooI2CPCIController
   └─ VoodooI2CControllerNub
      └─ VoodooI2CControllerDriver
         └─ ETPD / VoodooI2CDeviceNub
            └─ VoodooI2CHIDDevice
               └─ VoodooI2CPrecisionTouchpadHIDEventDriver
```

Pointer movement and tested multi-finger gestures worked. The HID report
descriptor exposed the primary button as Report ID 4, Usage Page 9, Usage 1.
Physical click and tap-to-click also worked after disabling macOS **Force
Click and haptic feedback** and enabling **Tap to click**. Before those
preferences were changed, movement and gestures worked but clicks were
suppressed; this was not a controller polling or HID descriptor failure.

The same boot retained working graphics acceleration and produced no new
kernel panic. Long-duration input, sleep/wake, and a controller-interrupt fix
remain outside this validation.
