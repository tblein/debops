.. Copyright (C) 2026 Thomas Blein <tblein@tblein.eu>
.. Copyright (C) 2019 Maciej Delmanowski <drybjed@gmail.com>
.. Copyright (C) 2019 DebOps <https://debops.org/>
.. SPDX-License-Identifier: GPL-3.0-only

Getting started
===============

.. only:: html

   .. contents::
      :local:


.. _incus__ref_install_details:

Incus installation details
--------------------------

The ``debops.incus`` role can install Incus either from the official Debian
repositories (available since Debian Trixie, and on Ubuntu since the Noble
release) or from the Zabbly APT repository, maintained by Stéphane Graber.

The :envvar:`incus__zabbly` variable controls whether the Zabbly APT repository
is configured on a given host. It is enabled by default on Debian Bookworm,
where Incus is not available in the official Debian repositories. On Debian
Trixie and on Ubuntu hosts Incus is installed from the distribution
repositories.

The role will install the required packages, create the ``incus-admin`` POSIX
system group and grant selected UNIX accounts full access to the Incus service,
as well as apply the initial :envvar:`incus__preseed_data` configuration to the
Incus daemon. The :ref:`debops.logrotate` and :ref:`debops.sysctl` roles will be
configured to manage Incus logging and inotify limits.


Example inventory
-----------------

To enable Incus support on a host, it needs to be added to the
``[debops_service_incus]`` Ansible inventory group:

.. code-block:: none

   [debops_all_hosts:children]
   incus_hosts
   incus_containers

   [debops_service_incus:children]
   incus_hosts

   [incus_hosts]
   incus-host    ansible_host=incus-host.example.org

   [incus_containers]
   webserver   ansible_host=webserver.example.org

By default, containers will use the ``incusbr0`` bridge managed by the Incus
service, with their own internal ``incus`` subdomain. You can use the
:ref:`debops.ifupdown` Ansible role to configure additional network bridges on
the Incus host, if you want to attach the containers to the public network.


Example playbook
----------------

If you are using this role without DebOps, here's an example Ansible playbook
that uses the ``debops.incus`` role:

.. literalinclude:: ../../../../ansible/playbooks/service/incus.yml
   :language: yaml
   :lines: 1,5-


Ansible tags
------------

You can use Ansible ``--tags`` or ``--skip-tags`` parameters to limit what
tasks are performed during Ansible run. This can be used after a host was first
configured to speed up playbook execution, when you are sure that most of the
configuration is already in the desired state.

Available role tags:

``role::incus``
  Main role tag, should be used in the playbook to execute all of the role
  tasks as well as role dependencies.

``role::incus:init``
  Re-apply the Incus preseeding configuration. Requires the
  :envvar:`incus__init_preseed` variable to be set to ``True`` to be effective.


Other resources
---------------

List of other useful resources related to the ``debops.incus`` Ansible role:

- `Incus documentation`__

  .. __: https://linuxcontainers.org/incus/docs/main/

- `Zabbly Incus repository`__, which provides Incus packages for older Debian
  and Ubuntu releases

  .. __: https://github.com/zabbly/incus
