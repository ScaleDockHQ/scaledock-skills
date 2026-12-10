# Versions and upgrades

Read this when choosing a target VIRTIO version, reviewing an older device or driver, or upgrading between version lines. Sources: the OASIS VIRTIO specification texts listed in [Sources](../SKILL.md#sources).

## Version lines

| Id           | Line       | Status    | Revision                                | Posture | Summary                                                                                     |
| ------------ | ---------- | --------- | --------------------------------------- | ------- | ------------------------------------------------------------------------------------------- |
| `virtio-1.4` | VIRTIO 1.4 | current   | Committee Specification 01 (2026-04-08) |         | Default target; adds device groups, admin virtqueues, device suspend, and CAN/SPI/Media/RTC |
| `virtio-1.2` | VIRTIO 1.2 | supported | Committee Specification 01 (2022-07-01) |         | Widely deployed; adds virtqueue reset, shared memory, exporting objects, virtio-fs/IOMMU    |
| `virtio-1.1` | VIRTIO 1.1 | supported | Committee Specification 01 (2019-04-11) |         | Widely deployed; adds packed virtqueues, in-order, SR-IOV, GPU/Input/Crypto/Socket          |
| `virtio-1.0` | VIRTIO 1.0 | legacy    | Committee Specification 04 (2016-03-03) |         | First OASIS CS; split virtqueues only, 6 device types; superseded by 1.1, 1.2, and 1.4      |

Note on VIRTIO 1.3: OASIS published VIRTIO 1.3 Committee Specification Draft 01 (`virtio-v1.3-csd01.html`, 2023-10-06), but 1.3 never reached Committee Specification status. VIRTIO 1.4 CS01 (2026-04-08) directly supersedes VIRTIO 1.2 CS01, 1.1 CS01, and 1.0 CS04.

Statuses: **current** is the default target; **supported** is released and still a valid target when a consumer needs it; **legacy** is superseded, read and upgraded from but never authored.

## Which version to use

- Default to `virtio-1.4` (VIRTIO 1.4 CS01). Feature negotiation ensures forward and backward compatibility with older drivers and devices (§ 2.2).
- Drop to `virtio-1.2` or `virtio-1.1` only when targeting a specific hypervisor, VMM, or guest kernel baseline that pins that revision.
- Treat `virtio-1.0` (and pre-1.0 legacy `0.9.5` transitional interfaces) as input to an upgrade; do not author new non-transitional implementations against 1.0.

## What changed

### VIRTIO 1.4 (CS01, 2026-04-08)

- **Device Groups & Administration Virtqueues** (§ 2.12, § 2.13, `VIRTIO_F_ADMIN_VQ` bit 41): owner devices can manage member devices (for example SR-IOV VFs) via administration virtqueues (currently PCI transport only).
- **Device Parts** (§ 2.14): structured device state serialization primitives.
- **Device Suspend** (§ 2.1, § 3.4, `SUSPEND` status bit 16, `VIRTIO_F_SUSPEND` bit 43): driver-initiated suspend and resume with `DRIVER_OK`/`SUSPEND` handshaking.
- **Feature bit allocation** (§ 2.2): device-specific bits expanded to `0..23`, `41`, `42`, and `50..127`; reserved queue/negotiation extension bits `24..40` and `43`.
- **New device types** (§ 5.20–§ 5.23): CAN, SPI Controller, Media, and RTC.

### VIRTIO 1.2 (CS01, 2022-07-01)

- **Device Reset & Virtqueue Reset** (§ 2.4, § 2.6.1, `VIRTIO_F_RING_RESET` bit 40): formal device reset section and per-queue reset without resetting the entire device.
- **Driver Notifications & Notification Config Data** (§ 2.9, `VIRTIO_F_NOTIF_CONFIG_DATA` bit 39): device-provided per-queue notification identifiers over PCI.
- **Shared Memory Regions & Exporting Objects** (§ 2.10, § 2.11): transport capabilities (`VIRTIO_PCI_CAP_SHARED_MEMORY_CFG`) and UUID-based cross-device object sharing.
- **Feature bit naming** (§ 6): `VIRTIO_F_RING_INDIRECT_DESC` and `VIRTIO_F_RING_EVENT_IDX` shortened to `VIRTIO_F_INDIRECT_DESC` (28) and `VIRTIO_F_EVENT_IDX` (29).
- **New device types** (§ 5.11–§ 5.19): File System (virtio-fs), RPMB, IOMMU, Sound, Memory, I2C Adapter, SCMI, GPIO, and PMEM.

### VIRTIO 1.1 (CS01, 2019-04-11)

- **Packed Virtqueues** (§ 2.7 in 1.1; § 2.8 in 1.2/1.4; `VIRTIO_F_RING_PACKED` bit 34): compact single-ring read-write layout with wrap counters.
- **Platform access, ordering, and SR-IOV** (§ 6): added `VIRTIO_F_ACCESS_PLATFORM` (33), `VIRTIO_F_IN_ORDER` (35), `VIRTIO_F_ORDER_PLATFORM` (36), `VIRTIO_F_SR_IOV` (37), and `VIRTIO_F_NOTIFICATION_DATA` (38).
- **New device types** (§ 5.7–§ 5.10): GPU, Input, Crypto, and Socket (vsock).

### VIRTIO 1.0 (CS04, 2016-03-03)

- Standardized the modern VIRTIO interface (`VIRTIO_F_VERSION_1` bit 32), PCI capability-based layout, MMIO Version `0x2`, Channel I/O transport, `FEATURES_OK` handshake, little-endian configuration space, split virtqueues (§ 2.4), and 6 device types (Network, Block, Console, Entropy, Traditional Memory Balloon, SCSI Host).

## Upgrading

### 1.0 to 1.1 / 1.2

1. **Validate feature bits strictly** (§ 2.2.1, § 2.2.2): ensure devices do not offer unsupported/reserved bits and drivers ignore unknown offered bits without failing.
2. **Adopt `VIRTIO_F_ACCESS_PLATFORM` (33) and `VIRTIO_F_ORDER_PLATFORM` (36)** (§ 6.1, § 6.2) when running behind an IOMMU or on hardware PCI devices requiring platform memory barriers.
3. **Optionally add Packed Virtqueues** (`VIRTIO_F_RING_PACKED`, bit 34) and `VIRTIO_F_IN_ORDER` (bit 35) while keeping split virtqueues as fallback for older peers.
4. **Update MMIO register naming and reset** (1.2 § 2.4, § 2.6.1, § 4.2.2): `QueueNumMax`/`QueueNum` were renamed `QueueSizeMax`/`QueueSize` (same offsets `0x034`/`0x038`); add `QueueReset` handling if negotiating `VIRTIO_F_RING_RESET` (bit 40).

### 1.2 to 1.4

1. **Check feature bit allocation tables** (§ 2.2): bits 41–43 are now assigned (`VIRTIO_F_ADMIN_VQ` bit 41 on PCI, `VIRTIO_F_SUSPEND` bit 43); ensure transport-specific feature filtering rejects `VIRTIO_F_ADMIN_VQ` on non-PCI transports.
2. **Support `SUSPEND` status bit (16)** if negotiating `VIRTIO_F_SUSPEND` (§ 2.1, § 3.4): verify `SUSPEND=1` and `DRIVER_OK=0` on suspend and the reverse on resume, and handle `DEVICE_NEEDS_RESET` on suspend/resume failure.
3. **Adopt administration virtqueues** (§ 2.12, § 2.13) if implementing PCI owner/member device groups (for example SR-IOV VF management).
4. **Verify conformance** against VIRTIO 1.4 § 7.1 (four-clause conformance for core, transport, device type, and transitional interface if applicable).

## Preview

No preview line is currently tracked. VIRTIO 1.4 CS01 (2026-04-08) is the latest published specification at `https://docs.oasis-open.org/virtio/virtio/`.
