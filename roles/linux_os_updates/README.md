Role for OS Updates
================================================

Role Name: linux_os_updates

Supported OS
------------
* Debian based Systems

Requirements
------------
* Ansible User with OS Update priviledge

Role Variables
--------------
| Variable | Default | Description |
| --- | --- | --- |
| `linux_os_updates_enabled` | `true` | Whether this role runs its own `apt dist-upgrade` (+ autoclean/autoremove) for the host. |
| `linux_os_updates_unattended_upgrades_enabled` | `true` | Whether the distro's own nightly `unattended-upgrades` timer stays active (`APT::Periodic::Unattended-Upgrade` in `/etc/apt/apt.conf.d/20auto-upgrades`). Set to `false` in group_vars/host_vars for hosts where patching must stay fully controlled by this role's own run (e.g. public-facing systems), so unattended-upgrades can't race with it. This is a soft toggle - the `unattended-upgrades` package itself is left installed either way, only the periodic timer behaviour is switched. |

Example Playbook
----------------
```yaml
- hosts: all
  become: true
  roles:
    - linux_os_updates
```

Example: disable the nightly unattended-upgrades timer on public hosts
------------------------------------------------------------------------
```yaml
# group_vars/public.yml
linux_os_updates_unattended_upgrades_enabled: false
```

License
-------
tbd

Author Information
------------------
Florian Strunk
