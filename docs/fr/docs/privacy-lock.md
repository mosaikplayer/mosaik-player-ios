---
title: Confidentialité et verrouillage de l’app
description: Comment verrouiller un profil, et ce que Mosaik conserve sur l’iPhone.
---

## Verrouiller un profil {#lock-a-profile}

Chaque profil peut être verrouillé dans **Réglages › Confidentialité**. Ces trois réglages sont désactivés par défaut.

| Réglage | Fonction |
| --- | --- |
| Face ID ou Touch ID | Déverrouille le profil avec le capteur de l’iPhone. |
| Code | Déverrouille le profil avec un code à 4 ou 6 chiffres. |
| Flouter l’app en arrière-plan | Masque le contenu de l’app dans le sélecteur d’app. |

- Si Face ID ou Touch ID est activé en plus du code, Mosaik demande les deux, l’un après l’autre.
- Le profil se verrouille de nouveau quand vous quittez l’app.
- Après cinq codes incorrects, Mosaik impose un temps d’attente avant l’essai suivant, de 30 secondes à 15 minutes.

Un code oublié ne peut pas être réinitialisé.
{: .note .warning}

Sans le code, vous ne pouvez plus ouvrir ce profil :

- **Si vous pouvez ouvrir un autre profil :** touchez **Réglages › Gérer les profils › Ajouter un profil** et configurez un nouveau profil pour le même utilisateur. Vos autres profils sont conservés. Au même endroit, **Supprimer les profils de cet appareil** supprime aussi le profil verrouillé.
- **Si Mosaik s’ouvre sur le profil verrouillé :** supprimez l’app, puis réinstallez-la.

Si vous supprimez tous les profils ou l’app, tous les profils et leurs téléchargements sont supprimés de l’iPhone. Votre serveur et ses bibliothèques ne sont pas concernés.

## Ce qui reste sur l’iPhone {#what-stays-on-the-iphone}

- **Connexion :** les informations de connexion de chaque profil sont enregistrées dans le trousseau d’iOS, uniquement sur cet appareil. Elles ne sont pas synchronisées avec d’autres appareils.
- **Code :** Mosaik enregistre une valeur de contrôle protégée, pas le code lui-même.
- **Données des bibliothèques, téléchargements et réglages :** ils sont enregistrés par profil sur l’iPhone. Voir [Synchronisation et stockage](/fr/docs/sync/).

Supprimer un profil supprime tout cela de l’iPhone. Si vous supprimez seulement l’app, iOS peut conserver les informations de connexion dans son trousseau. Mosaik ne les réutilise pas.

## Ce qui quitte l’iPhone {#what-leaves-the-iphone}

Mosaik se connecte à Plex et aux serveurs Plex que vous choisissez ou, pour un profil Jellyfin, uniquement à l’adresse de votre serveur Jellyfin. Avec Plex, certaines bandes-annonces et certaines images proviennent d’autres serveurs vers lesquels Plex renvoie. Quand vous ouvrez une photo géolocalisée, Mosaik envoie à Apple Plans la position approximative de la photo pour afficher le nom du lieu, et les infos de la photo montrent un plan de la zone. Le réglage **Lieux et plans des photos** dans **Réglages › Confidentialité** permet de désactiver les deux.

Mosaik ne contient ni outil d’analyse ni publicité et n’utilise aucun serveur du développeur. La [politique de confidentialité](/fr/privacy/) en dit plus sur vos données.

Les connexions que Mosaik trouve automatiquement sont chiffrées. Une connexion non chiffrée n’est utilisée que si vous saisissez vous-même une adresse de ce type, lors de la configuration ou dans **Réglages › Infos du serveur**, et que vous la confirmez.
