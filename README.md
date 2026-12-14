manage_services
=========

![molecule workflow](https://github.com/straysheep-dev/ansible-role-manage_services/actions/workflows/molecule.yml/badge.svg) ![ansible-lint workflow](https://github.com/straysheep-dev/ansible-role-manage_services/actions/workflows/ansible-lint.yml/badge.svg)

Sets systemd units to the states listed in your inventory, to reduce service attack surface and keep a baseline (time sync, logging, audit) running. Never installs or removes packages.

| Operating System | Supported |
| --- | --- |
| Linux (systemd) | YES |
| Windows | TODO |
| macOS | TODO |
| BSD | TODO |

**Nothing is applied by default.** Pick a profile per group or host, or fill the state lists yourself. See the [examples](#example-inventory).

This role is intended to be defined and applied by an **inventory**.

A profile is a pair of lists in [defaults/main.yml](./defaults/main.yml), selected with `services_profile`:

| List | Effect |
| --- | --- |
| `services_<profile>_blocked` | Stopped, disabled and masked |
| `services_<profile>_allowed` | Unmasked, enabled and started |

Shipped profiles: `ubuntu_server`, `ubuntu_desktop`, `fedora_server`, `fedora_desktop`. They are starting points; check them against your image.

- **Extend**: `services_blocked_extra` and `services_allowed_extra` are added to the profile.
- **Adjust**: set the profile's list (e.g. `services_ubuntu_desktop_blocked`) in your inventory.
- **Replace**: define `services_<name>_blocked` and `services_<name>_allowed`, then set `services_profile: <name>`.
- **Per state**: `services_unmasked`, `_enabled`, `_started`, `_restarted`, `_reloaded`, `_stopped`, `_disabled`, `_masked` work directly, with or without a profile.

Notes:

- Hosts without `systemd` are skipped.
- Plays fail if a unit is missing. This catches typos or stale entries.
- Units that don't exist (yet) can be masked.
- Blocking a unit wins over allowing a unit.
- Allowed units are unmasked.
- Host variables win over group variables.
- If defining state lists directly (without profiles), masking alone does not stop a running unit; remember to list it in `services_stopped`.
- Always list the `.socket` or `.path` units when they exist for a service.
- If you use unit aliases (e.g. sshd for ssh on Ubuntu) Ansible will always report it as "changed". Use real unit names.
- Removing a unit from a list does not undo it. To unmask, move it to `services_unmasked`.

This role was built from the OpenSCAP guides on system hardening, for easier maintenance and reuse across fleets. The concise approach in `linux-system-roles/systemd` was adapted for unit management (requiring precise unit names per endpoint). The original idea was to maintain a single list of allowed and blocked services and apply that to every endpoint.

- [ssg-rhel9-guide-stig_gui](https://static.open-scap.org/ssg-guides/ssg-rhel9-guide-stig_gui.html#!)
- [ssg-rhel9-guide-cis_workstation_l2](https://static.open-scap.org/ssg-guides/ssg-rhel9-guide-cis_workstation_l2.html)
- [ssg-ubuntu2204-guide-cis_level2_workstation](https://static.open-scap.org/ssg-guides/ssg-ubuntu2204-guide-cis_level2_workstation.html#!)
- [linux-system-roles/systemd](https://github.com/linux-system-roles/systemd/tree/0ca71ebd1da2f46b35118aef550e856b64a094f3)

Role Variables
--------------

See [defaults/main.yml](./defaults/main.yml), which is self-documenting. Entries are full unit names with the suffix (e.g. `.service` in `cups.service`). Use the suffix everywhere: `cups` and `cups.service` count as separate units. Additionally, `blocked` beats `allowed` when a unit is set in both.

Requirements
------------

- `systemd`
- Built-in modules only, no collections.

Verification
------------

`prepare.yml` installs cups and cron, and masks cron so the role has to unmask it. `converge.yml` uses a small test profile with an `_extra` addition (the shipped profiles are not used here since we're in containers), and `verify.yml` asserts `cups.service`, `cups.socket` and `cups.path` are masked and inactive.

On reboot, `systemctl is-enabled cups.socket avahi-daemon.socket` should print `masked` and `sudo ss -anp -A inet | grep -P "(cups|avahi)"` should show nothing. This isn't verifiable in a container workflow, but should be checked in a VM.

Candidates
----------

Proposed for the role, pending review:

- block `whoopsie.service` / `whoopsie.path` (Ubuntu): uploads crash reports to Canonical, same case as apport.
- block `ModemManager.service`, `smbd.service`: only where present and unused.
- allow `apparmor.service`, this should be on when the system uses apparmor.
- block `systemd-journal-remote.socket`.
- allow `pcscd.socket` (hardware tokens).
- allow `usbguard.service`.
- `windows.yml`: TODO, support configuring Windows services.
- Generic system service support, for Linux systems not running `systemd`.

Dependencies
------------

None.

Example Inventory
-----------------

A group using a shipped profile (`group_vars/desktops.yml`):

```yaml
services_profile: ubuntu_desktop
```

One host adding to it (`host_vars/laptop01.yml`):

```yaml
services_blocked_extra:
  - bluetooth.service
services_allowed_extra:
  - ssh.service
```

A custom Rocky Linux profile (`group_vars/rocky.yml`):

```yaml
services_profile: rocky_server

services_rocky_server_blocked:
  - kdump.service
  - rpcbind.socket
  - rpcbind.service
  - debug-shell.service
  - ctrl-alt-del.target

services_rocky_server_allowed:
  - chronyd.service
  - firewalld.service
  - rsyslog.service
  - crond.service
  - auditd.service
```

Example Playbook
----------------

```yaml
- name: "Default Playbook"
  hosts: all
  roles:
    - role: straysheep_dev.manage_services
```

> [!NOTE]
> 1. To initialize submodules in this template, do: `git submodule update --init --recursive`
> 2. Replace all instances of `role_name` with the actual `role_name`, **EXCEPT FOR `role_name_check: 1` in `molecule.yml`**
> 3. Replace all instances of `ansible-role-template` with `ansible-role-<role_name>`
> 4. To update submodules, do: `git submodule update --remote --recursive`, see [straysheep.dev/resources/#git](https://straysheep.dev/resources/#git)

> [!IMPORTANT]
> **Git Submodules & CI**: The dockerfiles for molecule tests are maintained in a [monorepo](https://github.com/straysheep-dev/docker-configs) as submodules for maintainability / repeatability across all roles. Because of this, the CI workflow requires `actions/checkout` to have `submodules: 'recursive'`.

> [!TIP]
> For local development, don't forget to symlink your `<namespace>.<role_name>` to one of the paths Ansible expects roles to exist under. This is the alternative to using a relative file path in `molecule/converge.yml`.
>
> ```bash
> ln -s ~/src/ansible-role-role_name ~/.ansible/roles/<namespace>.role_name
> ```

License
-------

[MIT](./LICENSE)

The state lists and unit management tasks are adapted from [linux-system-roles/systemd](https://github.com/linux-system-roles/systemd) (MIT, Copyright 2023 Michal Sekletar). See [NOTICE](./NOTICE).

Author Information
------------------

[straysheep-dev/ansible-configs](https://github.com/straysheep-dev/ansible-configs)

> [!NOTE]
> **AI-assisted Authorship**
>
> This project adheres to the [Linux Kernel developer guidance on using AI coding assistants](https://docs.kernel.org/process/coding-assistants.html).
>
> Assisted-by: Claude:claude-sonnet-5-5
>
> Drafts, examples, and research generated using [Claude](https://claude.com/product/overview) via [Claude Code](https://code.claude.com/docs/en/overview) after ingesting the existing [ansible-configs](https://github.com/straysheep-dev/ansible-configs) codebase and reviewing the direction in a [CLAUDE.md](https://github.com/straysheep-dev/agent-configs) file.
