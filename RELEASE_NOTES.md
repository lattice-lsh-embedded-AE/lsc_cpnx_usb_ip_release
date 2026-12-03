# Release Notes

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
