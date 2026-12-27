---
title: Lecture
description: Comment Mosaik lit les vidéos et la musique, et à quoi servent les commandes du lecteur.
---

## Le fichier original d’abord {#original-files-first}

Quand vous lancez une vidéo, Mosaik lit le fichier original depuis votre serveur et le décode sur l’iPhone. Une [vidéo téléchargée](/fr/docs/sync/#downloads), elle, est lue depuis l’iPhone.

- Si le serveur refuse la lecture du fichier original, le lecteur affiche **Lecture directe indisponible**.
- Un film réparti sur plusieurs fichiers n’est pas pris en charge.

### Qualité vidéo {#video-quality}

Si votre connexion est trop lente pour la qualité d’origine, ouvrez le menu **…** du lecteur, touchez **Qualité vidéo** et choisissez une qualité inférieure. Votre serveur convertit alors la vidéo en 1080p, 720p ou 480p pendant que vous la regardez.

- Dans la liste, **Lecture directe** correspond à la qualité d’origine. Les autres qualités n’apparaissent que si elles nécessitent moins de données.
- Votre choix est conservé pour les vidéos suivantes de la file d’attente. La prochaine vidéo que vous lancez vous-même démarre de nouveau en qualité d’origine.
- Le serveur incruste les sous-titres sélectionnés dans l’image. Le bouton « Image entière/Écran rempli » est alors grisé jusqu’à ce que vous désactiviez les sous-titres ou reveniez à **Lecture directe**.
- Si le serveur refuse, un message l’indique et la vidéo continue dans la qualité précédente.

## Lecteur vidéo {#video-player}

**Touchez** l’image pour afficher ou masquer les commandes.

| Commande | Fonction |
| --- | --- |
| Barre de progression | Faites glisser le doigt dessus pour vous déplacer dans la vidéo. Éloignez le doigt de la barre, vers le haut, pour un déplacement plus précis. Un aperçu apparaît si le serveur dispose de miniatures d’aperçu, mais pas pour une vidéo téléchargée. |
| Boutons Reculer et Avancer | Reculent ou avancent de 15 secondes. |
| Boutons Précédent et Suivant | Visibles pendant la lecture d’une file d’attente. Passent à la vidéo précédente ou suivante. |
| **Passer l’intro**, **Passer le générique** | Voir [Passer l’intro et le générique](#skip-intros-and-credits). |
| Titre | Ouvre la fiche du film ou de l’épisode. |
| Bouton de verrouillage | Conserve l’orientation actuelle. |
| Bouton Image entière/Écran rempli | « Image entière » montre toute l’image. Avec « Écran rempli », l’image occupe tout l’écran. |
| Menu **…** | **Piste audio**, **Sous-titres**, **Qualité vidéo**, **Noter** ou, pour Jellyfin, **Ajouter aux favoris**, **Télécharger**, **Afficher les infos du fichier**, et **Ouvrir la fiche du film** ou **Ouvrir la fiche de l’épisode**. |
| Bouton de la file d’attente | Visible pendant la lecture d’une file d’attente, par exemple un épisode et ceux qui le suivent. Ouvre la liste ; touchez une vidéo pour y passer. |

Gestes sur l’image :

- **Pincez** pour zoomer, puis **faites glisser** pour déplacer l’image.
- **Balayez vers le bas** pour réduire le lecteur à un mini-lecteur au-dessus de la barre d’onglets.

Le lecteur n’a ni réglage de la vitesse ni minuterie de veille.

### Passer l’intro et le générique {#skip-intros-and-credits}

**Passer l’intro** apparaît pendant l’intro d’un épisode, et **Passer le générique** pendant le générique de n’importe quelle vidéo. Votre serveur doit avoir repéré ces passages. Avec Plex, cela nécessite un Plex Pass sur le serveur ; avec Jellyfin, un plugin qui les détecte.

- Le bouton s’affiche pendant 5 secondes, puis chaque fois que les commandes sont visibles.
- Si une scène suit le générique, **Passer le générique** y mène directement.
- Si rien ne suit le générique, **Passer le générique** marque la vidéo comme vue et lance la vidéo suivante de la file d’attente. S’il n’y a pas de vidéo suivante, le bouton n’apparaît pas.
- Pour désactiver ces boutons, utilisez **Afficher « Passer l’intro » et « Passer le générique »** dans **Réglages › Lecture**.

### Audio et sous-titres {#audio-and-subtitles}

- Mosaik enregistre votre choix de piste audio et de sous-titres. Dans une série, le choix de la langue s’applique aussi aux épisodes suivants. Pendant la lecture d’une vidéo téléchargée, votre choix n’est pas enregistré et ne vaut que jusqu’à l’arrêt de la lecture.
- Les sous-titres peuvent être du texte, comme SRT ou ASS, ou des images, comme PGS ou VobSub. Ils peuvent se trouver dans le fichier ou dans des fichiers séparés.

### Bandes noires {#black-bars}

Certaines vidéos ont, en haut et en bas, des bandes noires qui font partie de l’image. Mosaik les détecte. « Image entière » et « Écran rempli » tiennent alors compte de l’image réelle : avec « Écran rempli », l’image occupe tout l’écran, sans ces bandes.

- Les bandes détectées pendant la lecture sont prises en compte la prochaine fois que vous touchez le bouton « Image entière/Écran rempli ».
- Mosaik peut aussi analyser vos bibliothèques à l’avance. Voir [Synchronisation et stockage](/fr/docs/sync/).

### Épisodes et file d’attente {#episodes-and-the-queue}

Quand vous lancez un épisode, les épisodes suivants sont placés dans la file d’attente, et le lecteur passe de lui-même au suivant. Pendant la lecture d’une vidéo, vous pouvez en ajouter d’autres : ouvrez leur fiche et, dans le menu **…**, touchez **Lire ensuite** ou **Ajouter à la file d’attente**.

## Reprendre la lecture {#resume}

Pendant que vous regardez une vidéo, Mosaik transmet votre position de lecture à votre serveur, pour que d’autres apps puissent reprendre au même endroit. Pour une vidéo téléchargée, Mosaik envoie la position après l’arrêt de la lecture, ou plus tard s’il n’y a pas de connexion.

Un titre propose de reprendre la lecture si vous l’avez arrêtée au moins 15 secondes après le début et plus de 20 secondes avant la fin. Pour une série, le bouton indique l’épisode qui sera repris, par exemple **Reprendre (S01E02)**.

## Quand vous quittez l’app {#leaving-the-app}

Trois réglages dans **Réglages › Lecture** déterminent ce qui se passe quand vous quittez Mosaik pendant la lecture. Ils sont tous activés par défaut.

| Réglage | Quand il est activé |
| --- | --- |
| Commandes de lecture d’iOS | Les vidéos et la musique apparaissent sur l’écran verrouillé et dans le centre de contrôle, avec leurs commandes. |
| Continuer la lecture en arrière-plan | Le son continue quand vous quittez l’app ou verrouillez l’iPhone. |
| Image dans l’image automatique | Une vidéo en cours de lecture continue dans une petite fenêtre quand vous quittez l’app. |

Chaque réglage dépend de celui qui se trouve au-dessus. Si vous en désactivez un, ceux du dessous sont désactivés aussi.

Image dans l’image démarre automatiquement ; le lecteur n’a pas de bouton pour cela. La vidéo s’y affiche sans sous-titres, sauf si le serveur l’a convertie et les a incrustés dans l’image.

Sur la même page, **Mémoire tampon** définit la durée de vidéo que Mosaik charge à l’avance : 1, 2, 5 ou 10 minutes.

## Musique {#music}

- Touchez un morceau pour le lire. Sur la page d’un album, **Lire l’album** lance la lecture dans l’ordre et **Aléatoire** dans un ordre aléatoire. Si vous y touchez un morceau, l’album est lu à partir de celui-ci.
- **Créer une station** lit des morceaux assortis à un morceau, un album, un artiste, un genre, une collection ou une playlist. L’option est grisée dans les bibliothèques qui mémorisent la progression de chaque morceau, comme celles de livres audio.
- Le mini-lecteur au-dessus de la barre d’onglets affiche le morceau en cours. Touchez-le pour ouvrir le lecteur complet.
- Le lecteur complet contient les **Paroles**, le choix de la sortie audio pour AirPlay et Bluetooth, et la **File d’attente**.
- Le menu **…** du lecteur complet contient **Créer une station**, **Noter le morceau**, **Noter l’album**, **Noter l’artiste**, **Voir l’album**, **Voir l’artiste** et **Afficher les infos**, et pour les livres audio **Afficher les chapitres**.

Les paroles proviennent de votre serveur ou du fichier. Les paroles synchronisées suivent le morceau ; touchez une ligne pour aller à ce passage.

Quand vous lancez un album, un morceau ou une lecture aléatoire, la file d’attente actuelle est remplacée. Le lecteur n’a pas de bouton de répétition.

La musique est lue à partir du fichier original par le lecteur audio d’iOS. Si iOS ne peut pas lire le format d’un fichier, un message s’affiche à la place.

## En cas de problème de lecture {#when-playback-fails}

- Si la connexion est perdue, un indicateur de chargement s’affiche pendant que Mosaik se reconnecte. En cas d’échec, un message avec **Réessayer** apparaît.
- Si la lecture d’une vidéo échoue pour une autre raison, un message avec **Réessayer** apparaît. **Réessayer** charge de nouveau la même vidéo.
- Si la lecture d’un morceau échoue, touchez **Réessayer** sur la page, ou la flèche circulaire dans le lecteur complet.
- Si la vidéo saccade quand vous n’êtes pas chez vous, choisissez une [qualité vidéo](#video-quality) inférieure et vérifiez **Réglages › Infos du serveur**. Avec Plex, les connexions **Relay** sont limitées.
