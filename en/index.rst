Welcome to Phraseanet 4.2's documentation
=========================================

Open source DAM system
----------------------

`Phraseanet`_ is a Digital Asset Management system (DAM for short) targeting the
professionals needs. It's created and maintained by the French company
`Alchemy`_.

Phraseanet can store, manage and share a wide range of digital resources such as
images, videos, audio or office documents within working groups of any size.

As a *100% Web* application, it runs in a modern web browser.

Built upon standard components, *Phraseanet* settles on Linux, OS X or Windows
servers and is based on common software components such as Elasticsearch, MySQL,
PHP or Apache.
Other third-party software libraries participate to *Phraseanet*.
Some of these are `developed by Alchemy <http://phraseanet.github.com/>`_,
while some others not.

About this documentation
------------------------

This manual discusses about the :doc:`administration<Admin/index>`, the
:doc:`use<User/index>` and the :doc:`advanced developments<Devel/index>`
settings on *Phraseanet*.
A :doc:`glossary<Glossary>` introduces specific terms and concepts used in the
application.
Want to contribute? Great! Please see :doc:`this section<Contrib/index>` before
beginning.

.. toctree::
    :maxdepth: 1

    Contrib/index
    Glossary
    FAQ/index
    Devel/index
    User/index
    Admin/index

What's new in version 4.2?
--------------------------

Version 4.2 is a major platform upgrade:

* Phraseanet now runs on **PHP 8.5** (see the
  :doc:`prerequisites <Admin/Prerequisite>`), with an up-to-date stack:
  Silex 2, Symfony 7, Twig 3, Doctrine DBAL 3
* Docker images rebuilt on `alchemyfr/phraseanet-base`_ 2.0.0
  (Debian 13, PHP 8.5, FFmpeg 7.1)
* New :ref:`API access <API-Access>` right: only users holding it (and
  administrators) can create API applications and keys
* Security: the modify right is required by Prod tools and by story edition
  through API V1, vulnerability fixes (including a remote code execution
  through the ``/_fragment`` route)
* SAML authentication: the service provider container is upgraded to
  SimpleSAMLphp 2.5
* Flash uploader removed: the HTML5 uploader is always used

.. warning::

    Plugins and custom code written for 4.1 must be updated (Silex 2 /
    Pimple 3, Twig 3, Doctrine DBAL 3) before upgrading. See the
    :doc:`4.2 changelog <Admin/Changelog/4.2>`.

Version 4.1 features (Docker deployment, Worker, geolocation, video tools,
subtitling) are still described in this documentation.

Need help?
----------

`Alchemy`_, editor of Phraseanet sells
`a range of services <https://www.alchemy.fr/en/rubrique/services/>`_ around the
application.

The Phraseanet team spends part of his time in dedicate forums and groups.
Please consult `this page <http://www.phraseanet.com/en/support/>`_ for a
presentation of these groups.

.. _Alchemy: https://www.alchemy.fr/en
.. _Phraseanet: https://www.phraseanet.com/
.. _developed by Alchemy: https://github.com/alchemy-fr/Phraseanet
.. _See official images: https://hub.docker.com/u/alchemyfr
.. _Docker: https://www.docker.com/
.. _alchemyfr/phraseanet-base: https://github.com/alchemy-fr/phraseanet-base-images
