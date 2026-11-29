.. Copyright (C) 2026 Thomas Blein <tblein@tblein.eu>
.. Copyright (C) 2019 Maciej Delmanowski <drybjed@gmail.com>
.. Copyright (C) 2019 DebOps <https://debops.org/>
.. SPDX-License-Identifier: GPL-3.0-only

Description
===========

`Incus`__ is a modern, secure and powerful system container and virtual machine
manager. It provides a unified experience for running and managing full Linux
systems inside containers or virtual machines.

.. __: https://linuxcontainers.org/incus/

The ``debops.incus`` Ansible role can be used to install and configure the Incus
service on a Debian or Ubuntu host. The role can install Incus from the Debian
repositories or from the Zabbly APT repository (required on Debian Bookworm),
and apply an initial YAML "preseed" configuration to set up the Incus daemon,
storage pools, networks and profiles.
