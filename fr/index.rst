Bienvenue dans la documentation Phraseanet 4.2
==============================================

Le DAM Open source
------------------

`Phraseanet`_ est une solution de gestion de médias numériques (en anglais :
Digital Asset Management ou en abrégé DAM) destinée aux professionnels,
créée et maintenue par `Alchemy`_.

Elle permet de stocker, de gérer, de partager et de diffuser un large panel de
ressources numériques de type image, vidéo, audio ou bureautique au sein de
groupes de travail de toutes dimensions.

Solution *100% Web*, elle s'exécute dans un navigateur internet.

Construite à partir de composants standards, *Phraseanet* s'installe sur des
serveurs Linux et repose sur les briques logicielles courantes telles
Elasticsearch, MySQL, PHP et Apache.
D'autres bibliothèques ou logiciels tiers concourent au fonctionnement de
*Phraseanet*.
Certaines de ces librairies sont
`développées par Alchemy <https://github.com/alchemy-fr/>`_, d'autres pas.

A propos de cette documentation
-------------------------------

Le présent manuel aborde les questions liées à
:doc:`l'administration<Admin/index>`, à :doc:`l'utilisation<User/index>`
et au :doc:`développement<Devel/index>` reposants sur le logiciel Open source
*Phraseanet*.
Une :doc:`FAQ<FAQ/index>` essaye de répondre aux questions fréquentes.
Un :doc:`glossaire<Glossaire>` regroupe les termes propres au vocabulaire
employé dans l'application.
Envie de contribuer ? Consulter :doc:`cette section<Contrib/index>` avant de
commencer.

.. toctree::
    :maxdepth: 1

    Contrib/index
    Glossaire
    FAQ/index
    Devel/index
    User/index
    Admin/index

Quoi de neuf dans la version 4.2 ?
----------------------------------

La version 4.2 est une mise à niveau majeure de la plateforme :

* Phraseanet fonctionne désormais sous **PHP 8.5** (voir les
  :doc:`pré-requis <Admin/Prerequis>`), avec une pile logicielle à jour :
  Silex 2, Symfony 7, Twig 3, Doctrine DBAL 3
* Images Docker reconstruites sur `alchemyfr/phraseanet-base`_ 2.0.0
  (Debian 13, PHP 8.5, FFmpeg 7.1)
* Nouveau droit :ref:`Accès API <Acces-API>` : seuls les utilisateurs
  disposant de ce droit (et les administrateurs) peuvent créer des
  applications et des clés d'API
* Sécurité : droit de modification exigé par les outils de Prod et par
  l'édition de reportages via l'API V1, corrections de failles (dont une
  exécution de code à distance via la route ``/_fragment``)
* Authentification SAML : conteneur du fournisseur de service mis à jour vers
  SimpleSAMLphp 2.5
* Suppression de l'uploader Flash : l'uploader HTML5 est toujours utilisé

.. warning::

    Les plugins et développements spécifiques écrits pour la 4.1 doivent être
    adaptés (Silex 2 / Pimple 3, Twig 3, Doctrine DBAL 3) avant la mise à
    jour. Voir le :doc:`changelog de la version 4.2 <Admin/Changelog/4.2>`.

Les nouveautés de la version 4.1 (déploiement Docker, Worker,
géolocalisation, outils vidéo, sous-titrage) restent décrites dans cette
documentation.


Besoin d'aide ?
---------------

`Alchemy`_, l'éditeur de Phraseanet commercialise un ensemble de prestations et
de services autour de la solution *Phraseanet*. Consulter
`ces offres <https://www.alchemy.fr/fr/publication/support-maintenance/>`_
sur le site éditeur.

L'équipe de Phraseanet consacre une partie de son temps à l'animation de
forums et de groupes. Consulter
`cette page <http://www.phraseanet.com/support/>`_ pour une présentation de
ces groupes.

.. _Alchemy: https://www.alchemy.fr/
.. _Phraseanet: https://www.phraseanet.com/
.. _Voir les images officielles: https://hub.docker.com/u/alchemyfr
.. _Docker: https://www.docker.com/
.. _alchemyfr/phraseanet-base: https://github.com/alchemy-fr/phraseanet-base-images
