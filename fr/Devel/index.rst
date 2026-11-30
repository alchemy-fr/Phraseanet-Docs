Developpeur
===========

.. module:: Developpeur

Bienvenue dans la Documentation Développeur Phraseanet !

Elle rassemble des informations, exemples et ressources complémentaires pour
utiliser l’API Phraseanet.
Des questions peuvent être posées dans le :doc:`forum </Devel/Forums>`.

Phraseanet 4.2 expose les versions suivantes de l'API :

* :doc:`API V1 <API/V1>` (``/api/v1/``) et :doc:`API V2 <API/V2>`
  (``/api/v2/``) : version 2.0.0
* :doc:`API V3 <API/V3>` (``/api/v3/``) : version 3.0.0

La version de l'API est renvoyée dans le champ ``api_version`` de chaque
réponse. Les évolutions sont décrites dans le :doc:`changelog de l'API <API/Changelog>`.

.. note::

    Depuis Phraseanet 4.2, la création d'applications et de clés d'API
    nécessite le droit :ref:`Accès API <Acces-API>` (voir
    :doc:`ApplicationDeveloper`).

Bibliothèques
-------------

Pour le développement en PHP, il est recommandé d'utiliser
`Phraseanet PHP SDK`_.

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
    IntegrationTierce

.. _Phraseanet PHP SDK: https://github.com/alchemy-fr/Phraseanet-PHP-SDK
