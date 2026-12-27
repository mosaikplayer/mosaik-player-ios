---
title: Premiers pas
description: Ce qu’il vous faut, comment connecter Mosaik à Plex et comment fonctionnent les profils.
---

## Ce qu’il vous faut {#what-you-need}

- Un iPhone avec iOS 26 ou version ultérieure. Mosaik fonctionne uniquement sur iPhone.
- Un compte Plex.
- Un Plex Media Server auquel ce compte a accès, avec au moins une bibliothèque de films, de séries, de musique, de photos ou de vidéos.

Mosaik est une app indépendante. Elle n’est ni affiliée à Plex ni approuvée par Plex.

## Se connecter à Plex {#connect-to-plex}

1. Ouvrez Mosaik et touchez **Se connecter à Plex**.
2. Connectez-vous sur la page de Plex qui s’ouvre dans l’app. Mosaik ne voit jamais votre mot de passe Plex.
3. Si votre compte comprend des utilisateurs Plex Home, choisissez-en un sous **Choisir un utilisateur**. Si cet utilisateur est protégé, son code PIN à 4 chiffres est demandé.
4. Choisissez un serveur sous **Choisir un serveur**.
5. Sous **Bibliothèques**, toutes les bibliothèques sont sélectionnées. Désélectionnez celles que vous ne voulez pas, puis touchez **Continuer**.
6. Donnez un nom au profil et enregistrez-le.

La première fois que Mosaik contacte un serveur de votre réseau domestique, iOS demande l’autorisation d’utiliser le réseau local. Acceptez pour que Mosaik puisse se connecter directement au serveur.

Après la configuration, Mosaik commence à copier les données des bibliothèques sur l’iPhone. Tant que cette première synchronisation n’est pas terminée, les filtres et la recherche peuvent être incomplets. Voir [Synchronisation et stockage](/fr/docs/sync/).

## Profils {#profiles}

Un profil correspond à un utilisateur Plex sur un serveur, avec les bibliothèques que vous avez sélectionnées. Chaque profil a ses propres réglages, informations de connexion, caches et téléchargements, ainsi que son propre verrouillage et sa propre apparence. Vous pouvez créer plusieurs profils, y compris pour le même utilisateur et le même serveur.

- **Changer de profil ou en ajouter un :** touchez la photo de profil en haut à droite, puis **Changer de profil**. La page qui s’ouvre contient un bouton **Ajouter**.
- **Renommer un profil ou modifier ses bibliothèques :** ouvrez **Réglages**. La carte du haut contient **Modifier le nom du profil** et **Bibliothèques**.
- **Supprimer un profil :** **Réglages › Gérer les profils › Supprimer le profil actuel**. Les informations de connexion, les réglages, les données en cache et les téléchargements du profil sont alors supprimés de l’iPhone. Votre serveur Plex n’est pas modifié.

L’utilisateur Plex et le serveur d’un profil ne peuvent pas être modifiés. Pour un autre utilisateur ou un autre serveur, ajoutez un profil.

Mosaik n’a pas de bouton de déconnexion. Pour que vos informations de connexion disparaissent de l’iPhone, supprimez le profil.

## Vérifier la connexion {#check-the-connection}

**Réglages › Infos du serveur** indique si le serveur est connecté, et de quelle façon :

| Connexion | Signification |
| --- | --- |
| Réseau local | Directement, sur le même réseau que le serveur. |
| À distance | Directement, par internet. |
| Relay | Par l’intermédiaire du service Relay de Plex. Plex limite sa bande passante ; la vidéo peut donc saccader ou ne pas être lue. |

Sur la même page :

- **Adresse personnalisée :** saisissez l’adresse du serveur si Mosaik ne trouve pas de connexion directe par ses propres moyens. Mosaik essaie cette adresse en premier et ne la conserve que si c’est bien ce serveur qui répond.
- **S’identifier à nouveau :** connectez-vous de nouveau quand le serveur refuse les informations de connexion du profil. Toutes les données du profil sont conservées.
- **Rétablir la connexion au serveur :** vérifiez de nouveau la connexion.
