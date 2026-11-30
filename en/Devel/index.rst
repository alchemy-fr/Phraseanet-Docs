Developer
=========

.. module:: Developpeur

Welcome to the Phraseanet Developer Documentation.

Documentation, examples and resources are available to access Phraseanet APIs.
Question about it can be asked in the :doc:`forum </Devel/Forums>`.

Phraseanet 4.2 provides the following API versions:

* :doc:`API V1 <API/V1>` (``/api/v1/``) and :doc:`API V2 <API/V2>`
  (``/api/v2/``): version 2.0.0
* :doc:`API V3 <API/V3>` (``/api/v3/``): version 3.0.0

The API version is returned in the ``api_version`` field of every response.
Changes are described in the :doc:`API changelog <API/Changelog>`.

.. note::

    Since Phraseanet 4.2, creating API applications and keys requires the
    :ref:`API access <API-Access>` right (see :doc:`ApplicationDeveloper`).

Libraries
---------

For PHP development, it is recommended to use the `Phraseanet PHP SDK`_.

Table of contents
-----------------

.. toctree::
    :maxdepth: 3

    API/V1
    API/V2
    API/V3
    API/Root
    API/Changelog
    Vagrant
    Forums
    ApplicationDeveloper
    ThirdPartyIntegration

.. _Phraseanet PHP SDK: https://github.com/alchemy-fr/Phraseanet-PHP-SDK
