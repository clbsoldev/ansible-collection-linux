# linux_os_updates

Idempotent OS update management with reboot handling

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `linux_os_updates_enabled` | `true` | Enable/disable the role entirely |

## Example Playbook

```yaml
- hosts: all
  roles:
    - role: clbsoldev.linux.linux_os_updates
```
