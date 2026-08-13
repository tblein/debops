.. Copyright (C) 2026 Thomas Blein <tblein@tblein.eu>
.. Copyright (C) 2019 Maciej Delmanowski <drybjed@gmail.com>
.. Copyright (C) 2019 DebOps <https://debops.org/>
.. SPDX-License-Identifier: GPL-3.0-only

Default variable details
========================

Some of the ``debops.incus`` default variables have more extensive configuration
than simple strings or lists, here you can find documentation and examples for
them.

.. only:: html

   .. contents::
      :local:
      :depth: 1


.. _incus__ref_preseed:

incus__preseed
--------------

The ``incus__*_preseed`` variables define a set of Incus "preseed" configuration
entries which are merged into one YAML document and passed to the
:command:`incus admin init --preseed` command via stdin on first installation.
These configuration entries can be used to configure various aspects of the
Incus environment, like network interfaces, storage pools, clustered operation,
profiles, and so on.

You can read the `Non-interactive configuration via preseed YAML`__ Incus
documentation page for more details about the preseeding process.

.. __: https://linuxcontainers.org/incus/docs/main/howto/initialize/

Examples
~~~~~~~~

See the :envvar:`incus__default_preseed` for the default configuration entries
used to initialize the Incus service.

To see the current Incus configuration on a host, you can run the command:

.. code-block:: console

   incus admin init --dump

This will print out the configuration in a YAML format which can then be split
into separate configuration entries and put under the ``seed`` parameters.

To re-apply the preseed configuration via Ansible you can execute the command:

.. code-block:: console

   debops run service/incus -l <host> -t role::incus:init -e 'incus__init_preseed=true'

This will re-run the command and apply the current preseed configuration again.

Syntax
~~~~~~

The preseed is defined using lists of YAML dictionaries, each dictionary
defines a configuration entry using specific parameters:

``name``
  Required. A string that identifies a configuration entry, not used otherwise.
  Multiple configuration entries with the same ``name`` parameter are merged
  together, overriding the ``seed`` parameter each time - this can be used to
  replace specific configuration entry in the Ansible inventory.

``seed``
  Required. YAML dictionary with the contents of the preseed configuration.
  After the final list of configuration entries is generated, contents of the
  ``seed`` parameters are combined recursively using the Ansible ``combine()``
  filter. This can be used to override specific YAML keys in the preseed via
  different configuration entries.

``state``
  Optional. If not specified or ``present``, a given configuration entry will
  be included in the final preseed document. If ``absent``, a given
  configuration entry will not be included in the YAML document. If ``ignore``,
  a given configuration entry will not be evaluated by the role during
  execution.
