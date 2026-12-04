Role for Base Linux Configuration
================================================

Role Name: linux_base_config

Supported OS
------------
* Debian based Systems

Requirements
------------
* Ansible User with privilege escalation (become)

Role Variables
--------------
| Variable | Default | Description |
|---|---|---|
| `linux_base_config_hostname` | `{{ inventory_hostname }}` | Hostname to set on the target |
| `linux_base_config_timezone` | `Europe/Berlin` | System timezone |
| `linux_base_config_manage_dns` | `false` | Whether this role manages DNS at all |
| `linux_base_config_dns_backend` | `none` | DNS backend: `resolved`, `networkmanager`, or `none` |
| `linux_base_config_name_servers` | `[1.1.1.1, 8.8.8.8]` | Name servers (used by the `resolved` backend) |
| `linux_base_config_domain_search` | `[example.com]` | DNS search domains (used by the `resolved` backend) |
| `linux_base_config_time_backend` | `none` | Time sync backend: `timesyncd`, `chrony`, or `none` |
| `linux_base_config_ntp_server` | `[{server: 0.de.pool.ntp.org, prefer: false}]` | NTP servers (used by both time backends) |
| `linux_base_config_apt_proxy` | `""` | APT proxy host (empty disables the proxy config) |
| `linux_base_config_apt_proxy_port` | `3142` | APT proxy port |

Example Playbook
----------------
```yaml
- hosts: all
  become: true
  roles:
    - role: linux_base_config
      vars:
        linux_base_config_dns_backend: resolved
        linux_base_config_time_backend: timesyncd
```

License
-------
MIT

Author Information
------------------
Florian Strunk
