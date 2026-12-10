# Normative requirements from the pinned VIRTIO specifications

These requirements are drawn from OASIS Virtual I/O Device (VIRTIO) Version 1.4 CS01 (2026-04-08), cross-checked against VIRTIO 1.2 CS01, 1.1 CS01, and 1.0 CS04. Section numbers cite VIRTIO 1.4 unless explicitly noted. Apply every requirement that matches the chosen role (driver or device), transport, and version line.

## 1. Device Status Field (§ 2.1)

Defined bits: `ACKNOWLEDGE` (`1`), `DRIVER` (`2`), `DRIVER_OK` (`4`), `FEATURES_OK` (`8`), `SUSPEND` (`16`, VIRTIO 1.4+ with `VIRTIO_F_SUSPEND`), `DEVICE_NEEDS_RESET` (`64`), `FAILED` (`128`). Starts at `0` and is reinitialized to `0` on reset.

- **Driver (§ 2.1.1):**
  - MUST update device status by setting bits to indicate completed steps of the § 3.1 initialization sequence.
  - MUST NOT clear a device status bit.
  - If the driver sets `FAILED`, it MUST reset the device before attempting to re-initialize.
  - SHOULD NOT rely on completion of operations if `DEVICE_NEEDS_RESET` is set.
- **Device (§ 2.1.2):**
  - MUST NOT consume buffers or send any used buffer notifications to the driver before `DRIVER_OK` is set.
  - SHOULD set `DEVICE_NEEDS_RESET` when entering an unrecoverable error state. If `DRIVER_OK` is set, after setting `DEVICE_NEEDS_RESET` the device MUST send a device configuration change notification.

## 2. Feature Bits (§ 2.2)

Bit allocation in VIRTIO 1.4: `0..23`, `41`, `42`, `50..127` device-type specific; `24..40` and `43` reserved for queue/feature negotiation extensions (§ 6); `44..49` and `128+` reserved for future extensions. (In VIRTIO 1.2: `24..40` reserved; in 1.1: `24..37` reserved; in 1.0: `24..32` reserved.) The only way to renegotiate features is to reset the device.

- **Driver (§ 2.2.1):**
  - MUST NOT accept a feature the device did not offer, and MUST NOT accept a feature whose dependency was not accepted.
  - MUST validate offered feature bits and MUST ignore and MUST NOT accept any bit not described in the specification, marked reserved, unsupported for the specific transport, or undefined for the device type.
  - SHOULD enter backwards-compatibility mode if a known feature is not offered; otherwise MUST set `FAILED` and cease initialization.
  - MUST NOT fail solely because an unknown feature bit was offered.
- **Device (§ 2.2.2):**
  - MUST NOT offer a feature whose required dependency feature is not also offered.
  - SHOULD accept any valid subset of features accepted by the driver; otherwise MUST fail to keep `FEATURES_OK` set when the driver writes it.
  - MUST NOT offer feature bits for features it cannot support if accepted (including reserved or transport-unsupported bits).

## 3. Device Reset (§ 2.4)

- **Device (§ 2.4.1):**
  - MUST reinitialize device status to `0` after receiving a reset.
  - MUST NOT send notifications or interact with virtqueues after indicating reset completion (status `0`) until the driver re-initializes the device.
- **Driver (§ 2.4.2):**
  - SHOULD consider a driver-initiated reset complete when it reads device status as `0`.

## 4. Device Configuration Space (§ 2.5)

Multi-byte fields use little-endian format (legacy interfaces used guest native endian, § 2.5.3). Each transport provides a configuration generation counter.

- **Driver (§ 2.5.1):**
  - MUST NOT assume reads from fields wider than 32 bits or across multiple fields are atomic; SHOULD read configuration fields in a loop checking `config_generation` before and after until equal.
  - MUST check that the corresponding feature bit is offered before accessing optional configuration space fields.
  - MUST NOT reject a device configuration space larger than expected (tail padding or future fields may be present); SHOULD only check that it is large enough for required fields.
- **Device (§ 2.5.2):**
  - MUST allow reading any device-specific configuration field before `FEATURES_OK` is set, including fields conditional on offered feature bits.

## 5. Virtqueues (§ 2.6–§ 2.8, § 2.13)

A device may have up to 65536 virtqueues (indices `0..65535`). Each virtqueue has up to three areas: Descriptor Area, Driver Area, and Device Area.

- **Virtqueue Reset (§ 2.6.1, VIRTIO 1.2+ with `VIRTIO_F_RING_RESET`):**
  - After a queue is reset by the driver, the device MUST NOT execute any requests from that virtqueue or notify the driver for it, and MUST reset virtqueue state to default (§ 2.6.1.1.1).
- **Split Virtqueues (§ 2.7, only format in VIRTIO 1.0):**
  - Queue Size is a power of 2, maximum `32768`.
  - Minimum physical-address alignment (§ 2.7.1): Descriptor Table = 16 bytes (`16 * Queue Size`), Available Ring = 2 bytes (`6 + 2 * Queue Size`), Used Ring = 4 bytes (`6 + 8 * Queue Size`). Driver MUST ensure each part is aligned accordingly.
  - Descriptor flags (§ 2.7.5): `VIRTQ_DESC_F_NEXT` (`1`), `VIRTQ_DESC_F_WRITE` (`2`), `VIRTQ_DESC_F_INDIRECT` (`4`).
  - Device MUST NOT write to a device-readable buffer, SHOULD NOT read a device-writable buffer, and MUST NOT write to any descriptor table entry (§ 2.7.5.1).
  - Driver MUST NOT add a descriptor chain longer than 2^32 bytes in total; loops in descriptor chains are forbidden (§ 2.7.5.2).
- **Packed Virtqueues (§ 2.8, VIRTIO 1.1+ with `VIRTIO_F_RING_PACKED`):**
  - Single read-write Descriptor Ring up to 2^15 entries plus Driver Event Suppression and Device Event Suppression structures.
  - Both driver and device maintain a single-bit ring wrap counter initialized to `1` (§ 2.8.1).
- **Administration Virtqueues (§ 2.13, VIRTIO 1.4+ with `VIRTIO_F_ADMIN_VQ`, PCI only):**
  - Commands use `struct virtio_admin_cmd` with a device-readable part (`opcode` through `command_specific_data`) followed by a device-writable part (`status` through `command_specific_result`).
  - Commands may be consumed out of order; driver is responsible for strict ordering when required.

## 6. Device Initialization, Cleanup, and Suspend (§ 3)

- **Device Initialization (§ 3.1.1):**
  - Driver MUST execute the 8-step sequence in order: (1) reset device, (2) set `ACKNOWLEDGE`, (3) set `DRIVER`, (4) read device features and write accepted subset (MAY read, MUST NOT write, device-specific config fields), (5) set `FEATURES_OK` and MUST NOT accept new feature bits thereafter, (6) re-read device status to verify `FEATURES_OK` is still set, (7) perform device-specific setup including virtqueue discovery/population, (8) set `DRIVER_OK`.
  - If any step fails irrecoverably, driver SHOULD set `FAILED` and MUST NOT continue initialization.
  - Driver MUST NOT send available buffer notifications before setting `DRIVER_OK`.
- **Legacy transitional initialization (§ 3.1.2):**
  - Transitional drivers omit steps 5 and 6; transitional devices MUST tolerate config writes before step 4 and device use before step 8.
- **Device Cleanup (§ 3.3.1):**
  - Driver MUST NOT alter virtqueue entries for exposed (available, not yet used) buffers on a live virtqueue; MUST reset the device before removing exposed buffers.
- **Device Suspend (§ 3.4, VIRTIO 1.4+ with `VIRTIO_F_SUSPEND`):**
  - Driver SHOULD NOT set `SUSPEND` unless `DRIVER_OK` is set and `VIRTIO_F_SUSPEND` is negotiated (§ 3.4.1).
  - After setting `SUSPEND` to `1`, driver MUST re-read status to verify `SUSPEND=1` and `DRIVER_OK=0`, MUST NOT make new buffers available, MUST NOT send notifications, and MUST NOT modify configuration space except device status (§ 3.4.1).
  - On resume (setting `DRIVER_OK` to `1`), driver MUST wait until `SUSPEND=0` and `DRIVER_OK=1` before normal operations (§ 3.4.1).
  - Device MUST ignore `SUSPEND` operations before § 3.1 initialization completes, MUST NOT notify, touch virtqueues, or modify config space while suspended (deferring config change notifications until resume), and MUST set `DEVICE_NEEDS_RESET` if suspend or resume fails (§ 3.4.2).

## 7. Transport Requirements (§ 4)

### 7.1 Virtio Over PCI Bus (§ 4.1)

- **Discovery (§ 4.1.2.1, § 4.1.2.2):**
  - Devices MUST use PCI Vendor ID `0x1AF4` and PCI Device ID `0x1040 + Virtio Device ID` (or a § 4.1.2 Transitional PCI Device ID `0x1000`–`0x103F`). Non-transitional devices SHOULD use PCI Device ID `0x1040`–`0x107F`, Revision ID `>= 1`, and Subsystem Device ID `>= 0x40`.
  - Drivers MUST match Vendor ID `0x1AF4` with Device ID `0x1040 + Virtio Device ID` (and Transitional IDs for listed types) and MUST match any PCI Revision ID.
  - Transitional devices MUST have PCI Revision ID `0` and Subsystem Device ID matching the Virtio Device ID (§ 4.1.2.3).
- **PCI Capabilities (§ 4.1.4.1, § 4.1.4.2):**
  - Vendor-specific capabilities (`cap_vndr = 0x09`) identify `COMMON_CFG` (1), `NOTIFY_CFG` (2), `ISR_CFG` (3), `DEVICE_CFG` (4), `PCI_CFG` (5), `SHARED_MEMORY_CFG` (8, VIRTIO 1.2+), and `VENDOR_CFG` (9, VIRTIO 1.2+).
  - Driver MUST ignore capabilities with reserved `cfg_type` or `bar` values, MUST accept `cap_len` larger than specified, and MUST NOT write capability fields except `VIRTIO_PCI_CAP_PCI_CFG`.
  - Device MUST include all extra data in `cap_len` and SHOULD order multiple capabilities of the same type from optimal to least-optimal.

### 7.2 Virtio Over MMIO (§ 4.2)

All registers are little-endian (§ 4.2.2).

- **Device (§ 4.2.2.1):**
  - MUST return `0x74726976` ("virt") in `MagicValue` (`0x000`) and `0x2` in `Version` (`0x004`) (legacy used `0x1`).
  - MUST clear `InterruptStatus` and all `QueueReady` bits upon reset.
  - MUST NOT access virtqueue contents while `QueueReady` is `0x0`.
  - MUST change `ConfigGeneration` whenever inconsistent configuration reads could occur.
  - Under `VIRTIO_F_RING_RESET`, MUST present `0` in `QueueReset` on reset and after `QueueReady` enables the queue, and present `1` while a queue reset is ongoing.
- **Driver (§ 4.2.2.2, § 4.2.3.1.1):**
  - MUST start initialization by checking `MagicValue` (`0x74726976`) and `Version` (`0x2`); MUST ignore devices with other values.
  - MUST read `DeviceID` (`0x008`) next and abort without error or further register access if `0x0`.
  - MUST use 32-bit aligned reads/writes for control registers (`Table 4.1`) and natural-width aligned accesses (8/16/32-bit) for device-specific configuration space.
  - MUST write `DeviceFeaturesSel` before reading `DeviceFeatures`, and `DriverFeaturesSel` before writing `DriverFeatures`.
  - MUST NOT read write-only registers or write read-only registers.

### 7.3 Virtio Over Channel I/O (§ 4.3)

- Used on IBM Z (s390x) via Channel Command Words (CCWs) for revision negotiation (`CCW_CMD_SET_VIRTIO_REV`, § 4.3.2.1), feature/status/config access, and classic or two-stage adapter I/O interrupt indicators (§ 4.3.2.6, § 4.3.3).

## 8. Reserved Feature Bits (§ 6)

| Bit | Name                         | Introduced | Purpose                                                      |
| --- | ---------------------------- | ---------- | ------------------------------------------------------------ |
| 28  | `VIRTIO_F_INDIRECT_DESC`     | 1.0        | Indirect descriptor tables (`VIRTQ_DESC_F_INDIRECT`)         |
| 29  | `VIRTIO_F_EVENT_IDX`         | 1.0        | `used_event` and `avail_event` notification suppression      |
| 32  | `VIRTIO_F_VERSION_1`         | 1.0        | Modern specification compliance (mandatory for modern peers) |
| 33  | `VIRTIO_F_ACCESS_PLATFORM`   | 1.1        | IOMMU / translated or limited device memory access           |
| 34  | `VIRTIO_F_RING_PACKED`       | 1.1        | Packed virtqueue layout                                      |
| 35  | `VIRTIO_F_IN_ORDER`          | 1.1        | Buffers used in the exact order made available               |
| 36  | `VIRTIO_F_ORDER_PLATFORM`    | 1.1        | Platform memory barriers required (hardware devices)         |
| 37  | `VIRTIO_F_SR_IOV`            | 1.1        | PCI Single Root I/O Virtualization (PCI only)                |
| 38  | `VIRTIO_F_NOTIFICATION_DATA` | 1.1        | Extra data passed in driver notifications                    |
| 39  | `VIRTIO_F_NOTIF_CONFIG_DATA` | 1.2        | Device-provided virtqueue identifier in notifications        |
| 40  | `VIRTIO_F_RING_RESET`        | 1.2        | Individual virtqueue reset                                   |
| 41  | `VIRTIO_F_ADMIN_VQ`          | 1.4        | Administration virtqueues (PCI only)                         |
| 43  | `VIRTIO_F_SUSPEND`           | 1.4        | Driver-initiated device suspend (`SUSPEND` status bit 16)    |

- **Driver (§ 6.1):** MUST accept `VIRTIO_F_VERSION_1` if offered. SHOULD accept `VIRTIO_F_ACCESS_PLATFORM` if offered (and configure or disable IOMMU); if not offered, MUST pass physical addresses only. SHOULD accept `VIRTIO_F_ORDER_PLATFORM` and use hardware memory barriers when negotiated. MUST NOT negotiate `VIRTIO_F_SR_IOV` on non-PCI devices or without a PCI SR-IOV capability, and MUST complete feature negotiation before enabling VFs.
- **Device (§ 6.2):** MUST offer `VIRTIO_F_VERSION_1`. SHOULD offer `VIRTIO_F_ACCESS_PLATFORM` when behind an IOMMU or with restricted memory access. If `VIRTIO_F_IN_ORDER` is negotiated, MUST use buffers in exact available order.

## 9. Conformance (§ 7)

- **Driver (§ 7.1):** MUST conform to four clauses: core Driver Conformance (§ 7.2), one transport clause (§ 7.2.1 PCI, § 7.2.2 MMIO, or § 7.2.3 Channel I/O), one device-type clause (§ 7.2.4–§ 7.2.26), and Legacy Interface Transitional Conformance (§ 7.4) if transitional.
- **Device (§ 7.1):** MUST conform to four clauses: core Device Conformance (§ 7.3), one transport clause (§ 7.3.1 PCI, § 7.3.2 MMIO, or § 7.3.3 Channel I/O), one device-type clause (§ 7.3.4–§ 7.3.26), and Legacy Interface Transitional Conformance (§ 7.4) if transitional.
