# Release Notes

## v0.4.0 (2026-12-07) - draft

### Components

| Part | Version |
|------|---------|
| IPK `lsh_cpnx_usb3_dev_controller` | 0.4.0 (controller 0x0302, driver 0x0102, register ABI 0x0101) |
| Evaluation projects | design 0003, USB PID 0xFD81, bcdDevice 0x6495 |
| USB Tools | 0.5.12 |
| IP User Guide | v0.1 rev B |

### IPK 0.4.0

- IPK renamed to `lsh_cpnx_usb3_dev_controller`.
- Controller 0x0302:
  - New `REG_DEVICE_ID` identity register; register ABI 0x0101.
  - Accesses to reserved AHB-Lite addresses are guarded.
  - AHB-Lite slave takes a 32-bit `HADDR` plus `HBURST`, `HPROT` and
    `HMASTLOCK`.
- Driver v1.2:
  - Reads the controller identity registers.
  - Files renamed to `lsc_usb_core_*`, `lsc_usb_class_*`, `lsc_usb_app_*`.
  - Example application builds in Propel and Radiant.
- Packaging: flat driver layout for Propel SGE, default USB PID 0xFD80,
  10G lane check.

### Evaluation Projects (design 0003)

- Updated to IPK 0.4.0 and driver v1.2 (flat layout).
- Serial number console command.
- USB product ID 0xFD81.

### USB Tools 0.5.12

- Default product ID 0xFD80; 0xFD81, 0xFD82, 0xFD83 and 0xFD01 are built
  in. 0xF800 is no longer built in (can be set in `config.json`).
- Tests C1 / C4 identify the controller through its identity registers
  (`reg id`); the report names the FPGA family. C1 no longer warns about the
  link speed when the link is in U1 / U2.
- Video page: one pane per camera for devices with several UVC functions;
  the device's cameras are selected when they appear.

### Known Issues

- None. The Gen1x1 C1 WARN of v0.3.2 is resolved.

### Test Status

Evaluation design 0003 (see `test-report/`):

- UVC + CDC-ACM + DFU (USB Tools 0.5.12): PASS at Gen2x2, Gen2x1 and Gen1x1.
  Resolution switching skipped: one resolution per link speed.
- USB-IF Chapter 9 (USB3CV): PASS at Gen2x1, Gen1x1 and USB 2.0 HS. Gen2x2
  not tested (no test unit with USB 2.0 and Gen2x2 ports on the same host
  controller).

## v0.3.2 (2026-12-02) - draft

First bundled release of the IPK, evaluation projects, USB Tools and
documents.

### Components

| Part | Version |
|------|---------|
| IPK `usb3_dev_controller` | 0.3.2 (controller 0x0301, driver 0x0101, register ABI 0x0100) |
| Evaluation projects | design 0002, USB PID 0xF800, bcdDevice 0x6493 |
| USB Tools | 0.5.5 |
| IP User Guide | v0.1 |

### IPK 0.3.2

- Controller unchanged from 0.3.1 (0x0301).
- Driver v1.1:
  - Per-board USB serial number read from SPI flash (offset 0xD00000).
  - HID interrupt OUT endpoint with an echo test report.
  - BOS declares SuperSpeed as the lowest full-function speed.
  - CDC ends a bulk IN transfer after a full-size packet.
  - UVC `dwMaxPayloadTransferSize` follows the payload split.
- Independent controller / driver / IPK version numbers; the controller and
  driver commits are reported by the device.

### Evaluation Projects (design 0002)

- Updated to IPK 0.3.2 and driver v1.1.
- Own USB product ID 0xF800.

### USB Tools 0.5.5

- Device with PID 0xF800 is found without a `config.json`.
- Test page follows the connected device: cases for functions the device
  does not have are switched off.
- Audio page keeps looking for the speaker and microphone after connect.
- Tests and report accept the version reply of designs built on the USB
  driver; link name (for example "Gen2x1") is re-read after a reconnect.

### Known Issues

- Gen1x1: USB Tools test C1 (firmware and controller version) reports WARN;
  not functional.

### Test Status

Evaluation design 0002, x2 bitstream (see `test-report/`):

- UVC + CDC-ACM + DFU (USB Tools 0.5.5): PASS at Gen2x2, Gen2x1 and Gen1x1
  (Gen1x1 with the WARN above). Resolution switching skipped: one resolution
  per link speed.
- USB-IF Chapter 9 (USB3CV): PASS at Gen2x1, Gen1x1 and USB 2.0 HS. Gen2x2
  not tested (no test unit with USB 2.0 and Gen2x2 ports on the same host
  controller).
