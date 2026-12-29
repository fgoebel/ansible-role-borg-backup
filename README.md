# ansible-role-borg-backup

**Ansible role for setting up [borg-backup](https://borgbackup.readthedocs.io/).**

**This role does only installation of borgbackup, no configuration at all.**

This Role is able to install borgbackup. It was written because i wanted to use the same and most up to date version of borgbackup on multiple systems with different OS.
As the versions provided differ with each package-manager it is possible to install the binary with the same version.

## Supported Platforms

- Alpine (see the [version requirements](#alpine) for binary mode)
- Archlinux
- CentOS 8
- Debian 9, 10
- Fedora 33
- Ubuntu 18.04, 20.04

## Requirements

Ansible 2.9 or higher is recommended.

You have to provide a ssh key on the host for borg backup to use. You could create one with this task for example:

```
- name: Create SSH-key
  community.crypto.openssh_keypair:
    force: no
    path: /root/.ssh/id_ed25519
    regenerate: partial_idempotence
    type: "ed25519"
    state: present
    owner: root
    group: root
```

## Variables

Variables and defaults for this role:

| variable | default value in defaults/main.yml | description |
| -------- | ---------------------------------- | ----------- |
| borg_backup_role_enabled | False | determine whether role is enabled (True) or not (False) |
| borg_force_binary_installation | False | False: packages from OS-specific manager will be used, may be more or less outdated |
| borg_binary_version | 1.4.1 | Version to install in binary mode |
| borg_binary_install_path | /usr/local/bin | Path to install binary at |
| borg_binary_arch | linux-glibc236 | Build to download from the [Borg releases](https://github.com/borgbackup/borg/releases) |
| borg_binary_download_url | Empty on Alpine, otherwise `https://github.com/borgbackup/borg/releases/download/{{ borg_binary_version }}/borg-{{ borg_binary_arch }}` | URL of the standalone executable |

## Binary Installation

If you want to use borg on a variety of hosts with the exact same version of borg you could use the variable

~~~ yaml
borg_force_binary_installation: True
~~~

### Alpine

Alpine uses musl. Borg's [Linux release binaries](https://github.com/borgbackup/borg/releases/tag/1.4.1)
require glibc, so they can report "No such file or directory" even when the
executable and its symlinks exist.

By default Alpine uses the `borgbackup` package. With
`borg_force_binary_installation: true`, the role instead builds the requested
version from PyPI in a separate virtual environment under
`borg_binary_install_path` and links both `borg` and `borgfs` to it. This
requires the Alpine community repository, a Python package index and enough
space for the build tools, which stay installed.

Choose a Borg version compatible with Alpine's Python. Borg 1.4.1 needs
Python 3.9 or newer. For Alpine 3.11 (Python 3.8), use a compatible release
such as `borg_binary_version: 1.2.9`.

To skip the build, set `borg_binary_download_url` to a standalone executable
built for musl and the target architecture.

## Dependencies

None.

## Example Playbook

This playbook will install the borgbackup package on the system!

```yaml
---
# role: ansible-role-borg-backup
# file: site.yml

- hosts: borg_backup_systems
  become: True
  vars:
    borg_backup_role_enabled: True
  roles:
    - role: ansible-role-borg-backup
```


This playbook installs Borg 1.4.1 even if a package is available.
```yaml
---
# role: ansible-role-borg-backup
# file: site.yml

- hosts: borg_backup_systems
  become: True
  vars:
    borg_backup_role_enabled: True
    borg_force_binary_installation: True
    borg_binary_version: 1.4.1
  roles:
    - role: ansible-role-borg-backup
```
## Ideas to Implement

- implement borg backup server configuration
- create authorized_keys entry
- implement retries
- recovery after failures
- implement logging / notifications of backup success/failures


## License and Author

- Author:: [fgoebel](https://github.com/fgoebel/)
- Copyright:: 2020, [fgoebel](https://github.com/fgoebel/)

Licensed under [MIT License](https://opensource.org/licenses/MIT).
See [LICENSE](https://github.com/fgoebel/ansible-role-borg-backup/blob/master/LICENSE) file in repository.

This role was created with a role-skeleton originally created by [jam82](https://github.com/jam82) and changed to suit my needs.
Thank you very much!

## References

- [ArchWiki](https://wiki.archlinux.org/)
