# xolog/vlinsert

An Ansible role which installs and configures [vlinsert] on Linux

## Requirements

Ansible 2.8+

## Role Variables

You can see all vars in `defaults/main.yml` vars file.

## Dependencies

None

## Example Playbook

```yaml
- name: VLInsety | Install vlinsert
  hosts: vlinserts
  remote_user: root

  roles:
    - xolog.vlinsert
```

## License

Apache 2.0

## Author Information

This role was created by [Pavel Antsupov].
