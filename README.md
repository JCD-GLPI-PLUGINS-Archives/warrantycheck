# Warrantycheck

![Plus maintenu](https://img.shields.io/badge/statut-PLUS%20MAINTENU-d1242f?style=for-the-badge)

> [!CAUTION]
> ## ⚠️ CE PLUGIN N'EST PLUS MAINTENU
>
> **Plus aucune version ni aucun correctif ne sera publié. La version 1.2.1 pour GLPI 12 est la dernière. Le code reste disponible tel quel, sans garantie de fonctionnement.**

![GLPI](https://img.shields.io/badge/GLPI-10%20%7C%2011%20%7C%2012-6e7781) ![Licence](https://img.shields.io/badge/licence-GPL%20v2%2B-6e7781)

Warrantycheck est un plugin pour GLPI qui repère les numéros de série cités dans un ticket et interroge les constructeurs pour afficher l'état de la garantie du matériel.

## Ce que fait le plugin

- **Détection dans le ticket** : description, tâches, suivis, validation et solution sont lus, et les numéros de série trouvés s'affichent dans une fenêtre d'aide au technicien.
- **Garantie constructeur** : HP et Dell (par leur API), Lenovo, Dynabook et Terra (par leur site).
- **Recherche manuelle** : le menu **Outils > Vérification de garantie** cherche un numéro et montre les tickets qui le citent déjà.
- **Références de documents** : bons de livraison, bons de commande, factures et devis cités dans le ticket sont reconnus ; avec le plugin Gestion, un bon Sage peut être rattaché au ticket.
- **Numéros enregistrés** : liste, recherche, export CSV et suppression, depuis la configuration.

## Versions

| GLPI | Branche | Version du plugin | Téléchargement |
|---|---|---|---|
| 12.0.x | [`GLPI_12`](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/warrantycheck/src/branch/GLPI_12) | 1.2.1 | [warrantycheck-GLPI_12-1.2.1](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/warrantycheck/releases/tag/warrantycheck-GLPI_12-1.2.1) |
| 11.0 à 11.2 | [`GLPI_11`](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/warrantycheck/src/branch/GLPI_11) | 1.1.4 | [warrantycheck-GLPI_11-1.1.4](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/warrantycheck/releases/tag/warrantycheck-GLPI_11-1.1.4) |
| 10.0 à 10.2 | [`GLPI_10`](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/warrantycheck/src/branch/GLPI_10) | 1.0.9 | [warrantycheck-1.0.9](https://jcd-forgejo.francecentral.cloudapp.azure.com/GLPI_PLUGIN_ARCHIVES_JORIS/warrantycheck/releases/tag/warrantycheck-1.0.9) |

Prenez la version qui correspond à votre GLPI : une version prévue pour une série de GLPI ne s'installe pas sur une autre.

## Prérequis

- GLPI : la série indiquée dans le tableau des versions, avec la version de PHP qu'elle demande.
- L'extension PHP **curl**, et un accès à Internet vers les sites et les API des constructeurs.
- Facultatif : le plugin **Gestion** (rattachement des bons Sage), l'extension **sodium** (chiffrement des clés d'API enregistrées).

## Installation

1. Téléchargez l'archive de la version qui correspond à votre GLPI (tableau ci-dessus).
2. Décompressez-la dans le dossier `plugins` de GLPI : le dossier doit s'appeler `warrantycheck`.
3. Dans GLPI, ouvrez **Configuration > Plugins**, cliquez sur **Installer**, puis sur **Activer**.

## Réglages

- **Configuration > Plugins > Warrantycheck** : clés d'API HP et Dell, préfixes de numéros de série par marque,
  préfixes des documents (bons de livraison, bons de commande, factures, devis), mots à ignorer, et ce que les
  utilisateurs peuvent modifier dans leurs filtres.
- **Préférences de l'utilisateur > Vérification de la garantie** : fenêtre automatique dans les tickets, statut de
  garantie, nombre de numéros affichés, durée et position de la fenêtre, documents détectés.
- **Administration > Profils > Warrantycheck** : droit sur les données de garantie et droit d'accès à la recherche
  manuelle.

La disponibilité des services des constructeurs ne dépend pas du plugin : un constructeur peut changer son site ou
son API sans prévenir, et ce plugin ne sera plus adapté.

## Documentation

- Aucune documentation en ligne : ce README réunit l'essentiel.

## Licence

Distribué sous licence GNU GPL v2 ou ultérieure, comme l'indiquent les en-têtes des fichiers. © JCD Groupe — Joris Reinert.
