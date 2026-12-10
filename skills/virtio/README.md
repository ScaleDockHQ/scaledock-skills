# virtio

An agent skill for the OASIS Virtual I/O Device (VIRTIO) specification: paravirtualized I/O devices, drivers, virtqueues, and PCI, MMIO, and Channel I/O transports.

## Install

```bash
npx skills add ScaleDockHQ/scaledock-skills --skill virtio
```

Then ask your agent to implement, review, or upgrade a VIRTIO device, guest driver, or transport binding.

## What it covers

- Core VIRTIO device facilities: device status field, feature bit negotiation, device reset, configuration space, split and packed virtqueues, virtqueue reset, shared memory regions, administration virtqueues, and device suspend.
- Device initialization (8-step sequence), operation, cleanup, and conformance clauses.
- PCI Bus, MMIO, and Channel I/O transport discovery, capability/register layouts, and notifications.
- Reserved feature bits (bits 28–43) and standard device types (§ 5).
- Version selection and upgrades across VIRTIO 1.0, 1.1, 1.2, and 1.4.

## Versions

| Line       | Status                |
| ---------- | --------------------- |
| VIRTIO 1.4 | current               |
| VIRTIO 1.2 | supported             |
| VIRTIO 1.1 | supported             |
| VIRTIO 1.0 | legacy (upgrade from) |

`references/versions.md` says which line to use and how to upgrade between them.

## Pinned sources

The skill was written from these sources, pinned in `metadata.json`:

- [Virtual I/O Device (VIRTIO) Version 1.4](https://docs.oasis-open.org/virtio/virtio/v1.4/cs01/virtio-v1.4-cs01.html): Committee Specification 01, 1.4 CS01 (2026-04-08).
- [Virtual I/O Device (VIRTIO) Version 1.2](https://docs.oasis-open.org/virtio/virtio/v1.2/cs01/virtio-v1.2-cs01.html): Committee Specification 01, 1.2 CS01 (2022-07-01).
- [Virtual I/O Device (VIRTIO) Version 1.1](https://docs.oasis-open.org/virtio/virtio/v1.1/cs01/virtio-v1.1-cs01.html): Committee Specification 01, 1.1 CS01 (2019-04-11).
- [Virtual I/O Device (VIRTIO) Version 1.0](https://docs.oasis-open.org/virtio/virtio/v1.0/cs04/virtio-v1.0-cs04.html): Committee Specification 04, 1.0 CS04 (2016-03-03).

## License

MIT
