# Surface Laptop 1 on Omarchy: hardware that does not work

Scanned 1 December 2026 on the machine this repo was written from. Two devices are present and do not work. A third, bidirectional PROCHOT holding the CPU at 400 MHz, was found in the same scan and is already fixed: [mohuddle/surface-laptop-bd-prochot](https://github.com/mohuddle/surface-laptop-bd-prochot).

## Machine

| | |
|---|---|
| Vendor / product | Microsoft Corporation, `Surface Laptop` |
| SKU | `Surface_Laptop` (Surface Laptop 1, 2017) |
| BIOS | `138.3732.768`, dated 2021-04-20 |
| CPU | Intel Core i5-7200U (Kaby Lake-U), 2 cores / 4 threads, base 2.5 GHz, turbo 3.1 GHz |
| GPU | Intel HD Graphics 620 (`8086:5916`), driver `i915` |
| RAM | 8 GB |
| SSD | Toshiba KBG30ZPZ256G, 256 GB DRAM-less NVMe (`1179:0113`) |
| Wi-Fi / Bluetooth | Marvell Avastar 88W8897 (`11ab:2b38`), driver `mwifiex_pcie` |
| OS | Omarchy, kernel `7.2.15-4-omarchy` |
| Embedded controller | Surface Aggregator Module firmware `145.603.139` |

## Open problems

### 1. Front camera

The user-facing camera is an OmniVision OV9734 on the Intel IPU3 image processor (`8086:1919` IMGU and `8086:9d32` CIO2). It is not a USB webcam. Monologue and PipeWire have no camera source.

Boot error:

```
ov9734 i2c-OVTI9734:00: failed to check HW configuration: -6
ipu3-cio2 0000:00:14.3: Found supported sensor INT347E:00
ipu3-cio2 0000:00:14.3: Connected 1 cameras
```

The ACPI device `OVTI9734` is present (status 15). The sensor driver rejects the machine's wiring, so the bridge never connects it. The one sensor that does connect is `INT347E` / OV7251, the infrared Windows Hello camera, at I2C address `0x60`. Its supplies are missing (`using dummy regulator`). It is not a normal webcam, and PipeWire never creates a `Video/Source` or `Camera` node.

The linux-surface wiki still lists this laptop's cameras as unsupported (OV9734 and OV7251). A kernel series and a matching libcamera series from 5 November 2026 make the OV9734 stream at 1280×704. They were not merged when this was written, and they are not in the Omarchy kernel. The patch author tested them on a Surface Laptop 1 running a linux-surface kernel, not on `linux-omarchy`.

- Kernel: [media: ov9734: Support the Microsoft Surface Laptop 1 front camera](https://patchwork.kernel.org/series/1203606/)
- libcamera: [Support the OV9734 on the IPU3](https://patchwork.libcamera.org/comment/41337/)

Installing `libcamera` alone does not create a camera. A later Omarchy kernel or libcamera update replaces a local build of these patches unless the packages carry them.

### 2. Touchscreen and pen

The touch controller is on the PCI bus:

```
00:16.4 Communication controller: Intel Corporation iTouch Controller [8086:9d3e]
        Kernel driver in use: mei_me
```

`mei_me` only turns the device on. This kernel has no `ipts` or `ithc` module, and `/proc/bus/input/devices` has no touchscreen. The touchpad is a different device (`MSHW0092:00 045E:0933`) and does work.

The Surface Pen on this model uses the same touch controller, so it is absent for the same reason. The linux-surface project documents the touchscreen and pen as working only with its kernel plus the `iptsd` daemon. Omarchy's kernel has the in-tree Surface Aggregator drivers (keyboard and touchpad) and does not have the out-of-tree IPTS driver.

## Checked, and working

These came up in the same boot and are not on the list above.

| Device | Evidence |
|---|---|
| Keyboard | `Microsoft Surface 045E:091C Keyboard` through `surface_hid` / `surface_kbd` |
| Touchpad | `MSHW0092:00 045E:0933 Touchpad` |
| Display and backlight | `i915` on the internal panel, `intel_backlight` |
| Speakers, headphone jack, internal mic | ALC298: speaker pin `0x1a`, headphone `0x21`, internal mic `0x12`. PipeWire has an analog stereo sink and source. Playback was not exercised. |
| Wi-Fi | `mwifiex_pcie` associated on 5 GHz, about -52 dBm, receive rate about 867 Mbit/s |
| Bluetooth | Controller powered on |
| Battery | Present, charging, 522 cycles, full-charge capacity about 37.1 Wh of a 45.2 Wh design |
| Lid switch | `Lid Switch` input device |

## Not failures

The boot log also has lines that look worse than they are.

- `mwifiex_pcie: Bad HW revision detected, disabling deep sleep` — the link still comes up. This chip is a known power and stability nuisance. It is not a missing device.
- `i915: Reducing the compressed framebuffer size` — the BIOS stole little graphics memory. The panel works. Surface firmware usually has no setting for this.
- `ACPI: [Firmware Bug]: Unexpected lid state` — the lid switch still exists.
- `dptf_power INT3407:00: Unsupported event [0x82]` — one thermal event the driver does not handle.
- `surface_serial_hub: invalid start of frame` — two skipped bytes. The keyboard still enumerates.
- Sleep is `s2idle` only. This firmware does not offer classic S3 suspend.
- The SSD is DRAM-less. That is the drive, not a driver failure.
