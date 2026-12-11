========================================
Adfinis Icinga2 Collection Release Notes
========================================

.. contents:: Topics

v0.2.0
======

Minor Changes
-------------

- feat(icinga2_web): icinga for kubernetes support (https://github.com/adfinis/ansible-collection-icinga2/pull/99)

Bugfixes
--------

- fix(deps): update dependency black to v26.10.1 (https://github.com/adfinis/ansible-collection-icinga2/pull/90)
- fix(deps): update dependency filelock to v4 (https://github.com/adfinis/ansible-collection-icinga2/pull/93)
- fix(deps): update dependency wcmatch to v11.2 (https://github.com/adfinis/ansible-collection-icinga2/pull/92)

v0.1.3
======

Bugfixes
--------

- fix(icinga2_agent): don't configure public icinga yum repo on EL >= 8 (https://github.com/adfinis/ansible-collection-icinga2/pull/82)
- fix: don't depend on lsb.id which is often missing (https://github.com/adfinis/ansible-collection-icinga2/pull/63)

v0.1.2
======

Bugfixes
--------

- fix!: Don't apply HTTP proxy settings to delegated ticket API host (https://github.com/adfinis/ansible-collection-icinga2/pull/15)

v0.1.1
======

v0.1.0
======

Release Summary
---------------

Initial release of the ``adfinis.icinga2`` collection, consolidating the standalone roles ``adfinis.icinga2_agent``, ``adfinis.icinga2_client``, ``adfinis.icinga2_master`` and ``adfinis.icinga2_web`` with their full git histories. Role names and variables are unchanged; role dependencies now use collection FQCNs (e.g. ``adfinis.icinga2.icinga2_agent``).

Minor Changes
-------------

- all roles now use the ansible_facts directory instead of the deprecated, injected variables.

Bugfixes
--------

- icinga2_web - fix the ``when`` condition of "Insert icingaweb2 admin password into database", which errored out on fresh installations because the registered result of the password hash task has no ``skipped`` key when the task actually ran.
