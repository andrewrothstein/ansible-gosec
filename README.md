andrewrothstein.gosec
=========
![Build Status](https://github.com/andrewrothstein/ansible-gosec/actions/workflows/build.yml/badge.svg)

Installs [gosec](https://github.com/securego/gosec)

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.gosec
  src: https://github.com/andrewrothstein/ansible-gosec.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-gosec/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.gosec
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.gosec
```

License
-------

MIT

Author Information
------------------

* Victor Michel <victormichel95@gmail.com>
* Andrew Rothstein <andrew.rothstein@gmail.com>
