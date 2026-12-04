Role for OS Updates
================================================

Role Name: os_update

Supported OS
------------
* Debian based Systems

Requirements
------------
* Ansible User with OS Update priviledge

Role Variables
--------------
no Role Variables available

Example Playbook
----------------
```yaml
- hosts: all
  become: true
  roles:
    - linux_os_update
```

License
-------
tbd

Author Information
------------------
Florian Strunk