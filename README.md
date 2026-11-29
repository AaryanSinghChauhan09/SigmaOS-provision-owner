# SigmaOS-provision-owner

SigmaOS first-boot provisioning utility. Runs on first boot via
`sigmaos-provision-owner.service`: prompts for keyboard layout, user
account, hostname, and timezone; applies system configuration; and
schedules desktop session startup.

- **Category:** System
- **Language:** Bash

## Exit statuses

- `0` — field set, move on
- `1` — Esc: unwind to start of form
- `130` — Ctrl+C: deferred provisioning / reboot

## Build & Test

```sh
bash -n sigmaos-provision-owner
```

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [[SigmaOS-install]] - System installer
- [[SigmaOS-init-systemd]] - systemd init component
- [[SigmaOS-ISO]] - The shipping Arch-based distribution image
- [[SigmaOS-doctor]] - System diagnostics
