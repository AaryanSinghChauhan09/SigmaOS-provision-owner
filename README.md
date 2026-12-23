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

## What's next

- Declared next milestone: cloud-init style datasource support
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-install](https://github.com/AaryanSinghChauhan09/SigmaOS-install) - System installer
- [SigmaOS-init-systemd](https://github.com/AaryanSinghChauhan09/SigmaOS-init-systemd) - systemd init component
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) - The shipping distribution images (Arch + Debian trixie tracks)
- [SigmaOS-doctor](https://github.com/AaryanSinghChauhan09/SigmaOS-doctor) - System diagnostics
