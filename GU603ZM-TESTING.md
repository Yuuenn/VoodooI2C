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

- VoodooI2C: `6be653a2d2234ac1f7464ebf12716314975c3920`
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
