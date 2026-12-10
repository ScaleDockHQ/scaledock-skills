---
name: virtio
description: >-
  VIRTIO 1.4: paravirtualized I/O devices, drivers, virtqueues and transports. Covers VIRTIO 1.4 (current), VIRTIO 1.2 and VIRTIO 1.1 (supported), and VIRTIO 1.0 (legacy) across PCI, MMIO and Channel I/O. Use when implementing or reviewing virtio devices, guest drivers, VMM backends, virtqueues or device types. Triggers: VIRTIO, virtqueue, virtio-pci, virtio-mmio, virtio-net, virtio-blk, virtio-fs, vsock, vhost.
license: MIT
metadata:
  author: ScaleDockHQ
  version: "1.0.0"
  kind: standard
---

# Virtual I/O Device (VIRTIO)

The OASIS Virtual I/O Device (VIRTIO) specification defines a standard interface for paravirtualized I/O devices—including device status, feature negotiation, split and packed virtqueues, PCI/MMIO/Channel I/O transports, and standard device types (network, block, console, GPU, socket, file system, and more). It is published by the OASIS Virtual I/O Device (VIRTIO) Technical Committee. With this skill, the agent implements, reviews, validates, or upgrades virtio devices, drivers, and transport bindings against the pinned texts.

**Follow the workflow below step by step.** Every rule here comes from a source in [Sources](#sources), with the section it cites. When a rule and the pinned source disagree, the source wins; when the source has a newer revision than the pin, follow the refresh steps.

## Inputs (fill in, or ask before starting)

- Role: virtio **device** (hypervisor/VMM backend or hardware device) or virtio **driver** (guest OS driver), plus whether a transitional legacy interface is required.
- Target version: VIRTIO 1.4 (default). VIRTIO 1.2 and VIRTIO 1.1 are supported when targeting an existing hypervisor or guest ecosystem that pins them. VIRTIO 1.0 is legacy: read it and upgrade from it, never author new implementations against it. See [`references/versions.md`](references/versions.md).
- Transport: PCI Bus (§ 4.1), MMIO (§ 4.2), or Channel I/O (§ 4.3).
- Device type: one of the defined device types in § 5 (for example Network, Block, Console, Socket, File System, GPU, Entropy, Input, Crypto).
- Revision: the pinned revision in [Sources](#sources), unless the user names another.
- Sources: when refreshing this skill or when a rule looks out of date, re-read every URL in [Sources](#sources) first, check `https://docs.oasis-open.org/virtio/virtio/` for a newer Committee Specification or version line, and update the pins.

## Invariants

Every virtio device or driver must satisfy the following normative requirements from the pinned OASIS specifications (section numbers cite VIRTIO 1.4 unless noted):

1. **8-step device initialization sequence** (§ 3.1.1). A driver MUST initialize a device in order: (1) reset the device, (2) set `ACKNOWLEDGE` (`1`), (3) set `DRIVER` (`2`), (4) read device feature bits and write the accepted subset, (5) set `FEATURES_OK` (`8`) and accept no further feature bits, (6) re-read device status to confirm `FEATURES_OK` remains set, (7) perform device-specific setup and populate virtqueues, and (8) set `DRIVER_OK` (`4`).
2. **Device status monotonicity and `DRIVER_OK` gate** (§ 2.1.1, § 2.1.2, § 3.1.1). The driver MUST NOT clear a device status bit (only reset clears status to `0`) and MUST NOT send available buffer notifications before setting `DRIVER_OK`. The device MUST NOT consume buffers or send used buffer notifications before `DRIVER_OK`.
3. **Mandatory `VIRTIO_F_VERSION_1` and feature validation** (§ 2.2.1, § 2.2.2, § 6.1, § 6.2). A device MUST offer `VIRTIO_F_VERSION_1` (bit 32) and MUST NOT offer features it cannot support or whose dependencies are not offered. A driver MUST accept `VIRTIO_F_VERSION_1` if offered, MUST NOT accept unoffered, reserved, or transport-unsupported features, and MUST NOT fail solely because an unknown feature was offered.
4. **Reset semantics and live virtqueue safety** (§ 2.4.1, § 2.4.2, § 3.3.1). On reset, a device MUST reinitialize device status to `0` and MUST NOT send notifications or touch queues until re-initialized. A driver MUST NOT alter virtqueue entries for exposed buffers on a live virtqueue and MUST reset the device (or reset the queue under `VIRTIO_F_RING_RESET`, § 2.6.1) before reclaiming them.
5. **Configuration space atomicity and extensibility** (§ 2.5.1, § 2.5.2). Multi-byte configuration fields are little-endian. Drivers MUST NOT assume reads wider than 32 bits or across multiple fields are atomic; they SHOULD loop on the transport's configuration generation counter. Drivers MUST check the corresponding feature bit before reading optional fields and MUST NOT reject configuration spaces larger than expected. Devices MUST allow reading configuration fields before `FEATURES_OK`.
6. **Virtqueue alignment, descriptor safety, and ordering** (§ 2.7.1, § 2.7.5.1, § 2.7.5.2, § 6.2). In split virtqueues, the driver MUST align the Descriptor Table to 16 bytes, Available Ring to 2 bytes, and Used Ring to 4 bytes, and MUST NOT create descriptor chains exceeding 2^32 bytes or containing loops. The device MUST NOT write to device-readable buffers or descriptor table entries. If `VIRTIO_F_IN_ORDER` (bit 35) is negotiated, the device MUST use buffers in the exact order they were made available.
7. **Transport discovery and register discipline** (§ 4.1.2, § 4.1.4, § 4.2.2, § 4.2.3). Over PCI, devices MUST use Vendor ID `0x1AF4` and Device ID `0x1040 + Virtio Device ID` (or a § 4.1.2 transitional ID `0x1000`–`0x103F`), and drivers MUST ignore reserved capability `cfg_type`/`bar` values. Over MMIO, devices MUST return `MagicValue` `0x74726976` and `Version` `0x2`, MUST NOT access queues when `QueueReady` is `0`, and drivers MUST abort without error if `DeviceID` is `0x0` and use 32-bit aligned accesses for control registers.
8. **Four-clause conformance** (§ 7.1). Every conforming driver or device MUST satisfy four conformance clauses: core driver/device (§ 7.2 / § 7.3), one transport clause (PCI, MMIO, or Channel I/O), one device-type clause, and legacy/transitional conformance (§ 7.4) where applicable.

## Workflow

1. **Pick the version, transport, and device type.** Default to VIRTIO 1.4. Drop to VIRTIO 1.2 or VIRTIO 1.1 only for a named target ecosystem that does not implement 1.4 features. Never author new VIRTIO 1.0 implementations.
   -> [`references/versions.md`](references/versions.md)
   ✓ Target version, role (device/driver), transport (PCI/MMIO/Channel I/O), and device type are recorded.
2. **Apply normative requirements for the role and transport.** Walk the core, virtqueue, feature-bit, and transport requirements that match the chosen role and version.
   -> [`references/requirements.md`](references/requirements.md)
   ✓ Each applicable requirement is implemented or recorded as out of scope, with its section citation.
3. **Upgrade** (only when asked). Follow the version-to-version upgrade steps from VIRTIO 1.0, 1.1, or 1.2 to the target line.
   -> [`references/versions.md`](references/versions.md)
   ✓ The upgraded device or driver negotiates `VIRTIO_F_VERSION_1`, enforces feature validation, and satisfies the target line's conformance clauses.

## Verify before done

- [ ] Initialization follows all 8 steps of § 3.1.1, including re-reading `FEATURES_OK` before configuring virtqueues and setting `DRIVER_OK`.
- [ ] `VIRTIO_F_VERSION_1` (bit 32) is offered by devices and accepted by drivers; reserved/unknown feature bits are handled per § 2.2.
- [ ] All applicable requirements in [`references/requirements.md`](references/requirements.md) hold for the chosen role, virtqueue layout (split/packed), and transport (PCI/MMIO/Channel I/O).
- [ ] Conformance targets in § 7.1 (core + transport + device type + transitional clause if applicable) are satisfied.

## Reference index

- **`references/versions.md`**: version lines (`virtio-1.4`, `virtio-1.2`, `virtio-1.1`, `virtio-1.0`), VIRTIO 1.3 draft status, what changed in each line, and upgrade steps. Load for steps 1 and 3.
- **`references/requirements.md`**: normative device and driver requirements with exact section numbers covering status, features, reset, configuration space, split/packed/admin virtqueues, suspend, PCI, MMIO, Channel I/O, reserved feature bits, and conformance. Load for step 2.

## Related skills

Install related spec skills by name with `npx skills add ScaleDockHQ/scaledock-skills --skill <name>` (for example `oci`).

## Sources

Status uses the publishing body's own maturity term. Checked is the date the source was last read.

- [Virtual I/O Device (VIRTIO) Version 1.4](https://docs.oasis-open.org/virtio/virtio/v1.4/cs01/virtio-v1.4-cs01.html): Committee Specification 01, 1.4 CS01 (2026-04-08), checked 2026-12-10.
- [Virtual I/O Device (VIRTIO) Version 1.2](https://docs.oasis-open.org/virtio/virtio/v1.2/cs01/virtio-v1.2-cs01.html): Committee Specification 01, 1.2 CS01 (2022-07-01), checked 2026-12-10.
- [Virtual I/O Device (VIRTIO) Version 1.1](https://docs.oasis-open.org/virtio/virtio/v1.1/cs01/virtio-v1.1-cs01.html): Committee Specification 01, 1.1 CS01 (2019-04-11), checked 2026-12-10.
- [Virtual I/O Device (VIRTIO) Version 1.0](https://docs.oasis-open.org/virtio/virtio/v1.0/cs04/virtio-v1.0-cs04.html): Committee Specification 04, 1.0 CS04 (2016-03-03), checked 2026-12-10.
