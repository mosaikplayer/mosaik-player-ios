---
title: Synchronisation et stockage
description: Ce que Mosaik copie sur l’iPhone, comment télécharger des vidéos, et comment limiter ou libérer l’espace utilisé.
---

Mosaik conserve sur l’iPhone une copie des données de vos bibliothèques. Les grilles, les filtres et la recherche sont ainsi rapides, et vous pouvez parcourir vos bibliothèques même quand le serveur est injoignable. La synchronisation ne copie ni les vidéos, ni la musique, ni les photos. Pour regarder des vidéos sans le serveur, [téléchargez-les](#downloads).

## Ce qui est synchronisé {#what-is-synced}

| Processus | Fonction |
| --- | --- |
| Métadonnées | Copie les titres, les descriptions, la distribution et d’autres données des bibliothèques. Les filtres, la recherche et le mode Personnes en ont besoin. |
| Images | Charge à l’avance les affiches et d’autres images pour Films, Séries et Vidéos. |
| Bandes noires | Recherche dans les vidéos les bandes noires intégrées à l’image, pour que le lecteur puisse les masquer. |

## Quand la synchronisation a lieu {#when-it-runs}

- **Après la configuration :** la synchronisation des métadonnées commence aussitôt.
- **Automatiquement :** une fois par jour, au moment choisi par iOS, quand l’iPhone est en charge et connecté à internet. La synchronisation des métadonnées passe en premier, puis viennent celle des images et la détection des bandes noires. Dans **Réglages › Synchronisation**, les trois réglages sous **Synchronisation planifiée** activent ou désactivent chaque processus. Ils sont tous activés par défaut.
- **Manuellement :** ouvrez un processus sous **Suivi** et touchez **Lancer**. La page montre la progression et les dernières exécutions. **Annuler** arrête le processus en cours.
- **Pour les bibliothèques affichées :** tirez la page vers le bas dans la bibliothèque. Seules les métadonnées sont alors synchronisées. Dans Photos, cela concerne toutes les bibliothèques de photos.

## Téléchargements {#downloads}

Vous pouvez télécharger des films, des épisodes, des saisons entières et les vidéos de l’onglet Vidéos, et les lire sans le serveur. La musique et les photos ne peuvent pas être téléchargées.

1. Touchez un film, un épisode ou une vidéo pour ouvrir sa fiche, puis, dans le menu **…**, touchez **Télécharger**. Pour une saison, l’option s’appelle **Télécharger la saison**. Le menu **…** du lecteur contient aussi **Télécharger**.
2. Choisissez une qualité. La liste indique la taille de chacune.

| Qualité | Ce que vous obtenez |
| --- | --- |
| **Qualité d’origine** | Le fichier inchangé, avec toutes ses pistes audio et tous ses sous-titres. |
| Qualités inférieures, de 1080p à 480p | Plex uniquement. Un fichier plus petit, que votre serveur convertit d’abord. Il a une seule piste audio, et les sous-titres que vous avez sélectionnés pour la vidéo font partie de l’image. La conversion nécessite un Plex Pass. |

- Le propriétaire du serveur doit autoriser les téléchargements pour votre compte utilisateur.
- Les téléchargements continuent quand vous quittez Mosaik, mais pas si vous fermez l’app dans le sélecteur d’app. Il arrive aussi qu’un fichier converti doive attendre que vous ouvriez de nouveau Mosaik.
- Dans l’affichage en vignettes, une flèche sur l’image signale un téléchargement terminé. Le filtre **Sur cet appareil** affiche uniquement les téléchargements terminés. Dans Séries, un seul épisode téléchargé suffit dans les deux cas.
- Si vous regardez une vidéo sans connexion, Mosaik indique plus tard à votre serveur où vous avez arrêté la lecture et si vous avez vu la vidéo jusqu’au bout.
- Pour supprimer un téléchargement, ouvrez le menu **…** et touchez **Supprimer le téléchargement**.

**Réglages › Téléchargements** contient ces options :

| Réglage | Fonction |
| --- | --- |
| Wi-Fi uniquement | Télécharge uniquement en Wi-Fi. Activé par défaut. |
| Téléchargements simultanés | Un, deux ou trois en même temps. Un seul par défaut. |
| Stockage maximal | Met les téléchargements en pause avant que l’espace qu’ils occupent ne dépasse la valeur choisie ici. Aucune limite par défaut. |
| Espace libre minimal | Met les téléchargements en pause avant que l’espace libre de l’iPhone ne descende sous la valeur choisie ici. Aucune limite par défaut. |
| Supprimer après lecture | Supprime un téléchargement une fois que vous avez vu la vidéo. Désactivé par défaut. |

Sur la même page, **File de téléchargement** montre ce qui est encore en cours de téléchargement. Vous pouvez y mettre un téléchargement en pause, le reprendre ou l’annuler. **Gérer les téléchargements** présente la liste des téléchargements terminés et l’espace qu’ils occupent. Vous pouvez y supprimer un téléchargement, ou tous à la fois.

## Stockage {#storage}

Dans **Réglages › Synchronisation › Limites du cache**, vous définissez l’espace que chaque cache peut occuper : 1 Go, 2 Go, 5 Go, 10 Go ou Sans limite. Par défaut, la limite de chaque cache est de 5 Go.

| Cache | Contenu |
| --- | --- |
| Aperçus | Images d’aperçu pour la barre de progression du lecteur |
| Images | Affiches, pochettes et autres images |
| Métadonnées | Données des bibliothèques |

La page **Infos sur le cache** indique l’espace occupé par chaque cache. Vous pouvez y effacer les caches, un par un ou tous à la fois. Les paroles enregistrées y figurent aussi ; leur taille n’est pas limitée. Effacer tous les caches supprime aussi les positions de lecture enregistrées sur l’iPhone. Les positions déjà transmises à votre serveur y sont conservées.

Les téléchargements ne sont pas des caches : les limites du cache ne les concernent pas, et effacer les caches ne les supprime pas. Les téléchargements ne font pas partie des sauvegardes de l’iPhone.

Chaque profil a ses propres caches et téléchargements. Quand vous supprimez un profil, ils sont supprimés aussi.
