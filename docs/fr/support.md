---
title: Assistance
layout: support
description: Signaler un problème, envoyer des commentaires ou contacter le développeur.
faq_title: Questions fréquentes
faq:
  - q: Le lecteur affiche « Lecture directe indisponible ». Que puis-je faire ?
    a: "Mosaik lit d’abord le fichier original depuis votre serveur. Le message indique pourquoi cela n’a pas fonctionné. Les films répartis sur plusieurs fichiers ne sont pas pris en charge. **Qualité vidéo** n’aide pas dans ce cas, car la qualité ne peut être modifiée qu’une fois la lecture commencée."
  - q: La vidéo saccade ou ne démarre pas quand je ne suis pas chez moi.
    a: "Ouvrez **Réglages › Infos du serveur**. Avec Plex, la bande passante d’une connexion **Relay** est limitée : configurez l’accès à distance sur votre serveur Plex ou saisissez son adresse dans **Adresse personnalisée**. Avec les deux types de serveur, une **Qualité vidéo** inférieure dans le lecteur est utile quand la connexion est lente."
  - q: La recherche ou les filtres ne trouvent pas tout.
    a: "Tous deux utilisent les données de la bibliothèque enregistrées sur l’iPhone. Ouvrez **Réglages › Synchronisation › Métadonnées** et vérifiez qu’une synchronisation est terminée, ou touchez **Lancer**."
  - q: Mosaik ne trouve pas mon serveur à la maison.
    a: "Vérifiez que Mosaik peut utiliser le réseau local dans les réglages d’iOS : **Confidentialité et sécurité › Réseau local**. Si le serveur reste introuvable et que vous avez déjà un profil, saisissez son adresse dans **Réglages › Infos du serveur** : **Adresse personnalisée** pour Plex, **Adresse** pour Jellyfin."
  - q: J’ai oublié le code d’un profil.
    a: "Un code ne peut pas être réinitialisé. Si vous pouvez ouvrir un autre profil, créez un nouveau profil pour le même utilisateur dans **Réglages › Gérer les profils › Ajouter un profil**. Si Mosaik s’ouvre sur le profil verrouillé, supprimez l’app, puis réinstallez-la. Tous les profils et leurs téléchargements sont alors supprimés de l’iPhone. Voir [Confidentialité et verrouillage de l’app](/fr/docs/privacy-lock/)."
  - q: Comment me déconnecter ?
    a: "Supprimez le profil dans **Réglages › Gérer les profils**. Ses informations de connexion, ses réglages, ses données enregistrées et ses téléchargements sont alors supprimés de l’iPhone."
---

## Signaler un problème ou envoyer des commentaires

Utilisez les formulaires du [suivi des problèmes](https://github.com/mosaikplayer/mosaik-player-ios/issues/new/choose). Un compte GitHub gratuit est nécessaire. Pour les questions et les idées, utilisez les [Discussions](https://github.com/mosaikplayer/mosaik-player-ios/discussions). Vous pouvez écrire en français, en anglais ou en allemand.

Un bon signalement indique :

- ce que vous avez fait, ce qui s’est passé et ce que vous attendiez ;
- la version de l’app et le build (dans Mosaik, sous **Réglages › À propos**), votre version d’iOS et votre modèle d’iPhone ;
- pour les problèmes de lecture : le type de fichier (conteneur, format vidéo et audio, résolution) et si le problème concerne tous les fichiers ou seulement certains.

## Ce qu’il ne faut jamais publier

Les signalements et les discussions sont publics. Ne publiez ni jetons d’accès, ni mots de passe, ni adresses de serveur, ni adresses e-mail de comptes, ni captures d’écran où ces informations sont visibles.

## Autre contact

Si vous ne pouvez pas utiliser GitHub, écrivez à [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org). Pour les problèmes de sécurité, consultez la [politique de sécurité](https://github.com/mosaikplayer/mosaik-player-ios/security/policy).

Mosaik est une app indépendante, sans lien avec Plex ni avec le projet Jellyfin. Pour les problèmes liés à votre serveur ou à votre compte, consultez l’[assistance de Plex](https://support.plex.tv/) ou la [page d’aide de Jellyfin](https://jellyfin.org/contact/).
