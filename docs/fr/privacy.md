---
title: Politique de confidentialité
---

Seul le [texte allemand](/de/privacy/) fait foi. La version française en est une traduction.

Dernière mise à jour : 2 janvier 2027

La présente politique de confidentialité s’applique à l’app iOS Mosaik, à ce site web et aux moyens de contacter le développeur. Mosaik permet de regarder et d’écouter les contenus de votre propre Plex Media Server ou de votre propre serveur Jellyfin.

## 1. Responsable du traitement

Steffen Klein<br>
Heugasse 2<br>
69117 Heidelberg<br>
Allemagne<br>
E-mail : [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org)

Aucun délégué à la protection des données n’a été désigné, car la loi ne l’exige pas.

## 2. En bref

Mosaik ne contient aucune fonction d’analyse, de suivi ou de publicité et n’utilise aucun serveur du développeur. L’app n’envoie aucune donnée au développeur. Elle se connecte à Plex et aux serveurs Plex que vous choisissez, ou au serveur Jellyfin dont vous saisissez l’adresse. Elle charge certaines images et vidéos depuis d’autres serveurs, vers lesquels Plex ou votre serveur Plex renvoie. Quand vous ouvrez une photo dans laquelle le lieu de prise de vue est enregistré, l’app demande à Apple le nom de ce lieu et un plan ; vous pouvez désactiver cette fonction (section 4). Lorsque votre iPhone est connecté à iCloud, l’app lit la liste des profils que Mosaik a enregistrés dans votre iCloud ; si vous activez la synchronisation iCloud pour un profil, ce profil et ses réglages sont enregistrés dans votre propre iCloud (section 4). Ce site web ne dépose aucun cookie et ne charge aucun contenu de tiers. Il n’enregistre une valeur dans votre navigateur que si vous passez vous-même de l’apparence claire à l’apparence sombre ou inversement, ou si vous choisissez vous-même une langue (section 3).

Le développeur ne reçoit des données à caractère personnel que si vous lui écrivez, si vous signalez un problème sur GitHub ou si vous testez l’app avec TestFlight (sections 5 à 7).

## 3. Ce site web

Ce site web est hébergé par GitHub Pages, un service de GitHub, Inc., 88 Colin P. Kelly Jr. St., San Francisco, CA 94107, États-Unis. Quand vous ouvrez une page, GitHub traite les données techniquement nécessaires, en particulier votre adresse IP, la date et l’heure, la page demandée et des informations sur votre navigateur. GitHub indique enregistrer l’adresse IP pour des raisons de sécurité.

La base juridique est l’article 6, paragraphe 1, point f), du RGPD. L’intérêt légitime est de fournir les pages de manière sûre et fiable. Le développeur n’a pas accès à ces données de journalisation. Le transfert de données vers les États-Unis repose sur la décision d’adéquation de la Commission européenne relative au cadre de protection des données UE - États-Unis, ou « EU-U.S. Data Privacy Framework » (article 45 du RGPD) ; GitHub est certifié au titre de ce cadre. Détails et durée de conservation : [déclaration de confidentialité de GitHub](https://docs.github.com/fr/site-policy/privacy-policies/github-general-privacy-statement).

### Apparence claire et sombre

Sans action de votre part, le site web suit le réglage de votre appareil et n’enregistre rien. Si vous choisissez vous-même l’apparence avec le bouton de l’en-tête, le site web enregistre ce choix dans le stockage local de votre navigateur (`localStorage`), sous la clé `theme` avec la valeur `light` ou `dark`, afin de le conserver sur les pages suivantes et lors de vos prochaines visites. Cette valeur reste dans votre navigateur. Elle n’est transmise ni à GitHub ni au développeur et ne contient aucun identifiant.

Cet enregistrement est autorisé sans consentement en vertu de l’article 25, paragraphe 2, point 2, de la loi allemande sur la protection des données dans les télécommunications et les services numériques (TDDDG), car il est strictement nécessaire pour fournir l’apparence que vous avez expressément demandée. Pour supprimer cette valeur, effacez les données de ce site web dans votre navigateur.

### Langue du site web

Sans action de votre part, la page d’accueil s’ouvre dans la première langue des réglages de votre navigateur dans laquelle le site web existe ou, à défaut, en anglais. Si vous venez d’une autre page de ce site web, la page d’accueil ne change pas de langue ; pour le savoir, elle vérifie de quelle page vous venez. Le site web n’analyse ces informations que dans votre navigateur et n’enregistre rien à cette occasion. Si vous choisissez vous-même une langue dans le menu « Langue » de l’en-tête ou du pied de page, le site web enregistre ce choix dans le stockage local de votre navigateur (`localStorage`), sous la clé `language` avec la valeur `de`, `en`, `es`, `fr` ou `pt-BR`, afin que la page d’accueil s’ouvre aussi dans cette langue lors de vos prochaines visites. La valeur enregistrée reste dans votre navigateur. Elle n’est transmise ni à GitHub ni au développeur et ne contient aucun identifiant.

Cet enregistrement est lui aussi autorisé sans consentement en vertu de l’article 25, paragraphe 2, point 2, de la TDDDG, car il est strictement nécessaire pour fournir la langue que vous avez expressément demandée. Pour supprimer cette valeur, effacez les données de ce site web dans votre navigateur.

## 4. L’app

### Données envoyées par l’app

- **Connexion à votre compte Plex.** Pour vous connecter, l’app contacte Plex (`plex.tv`, `clients.plex.tv`) et ouvre la page de connexion de Plex (`app.plex.tv`). Plex reçoit ce qu’une app cliente de Plex envoie habituellement : un identifiant client généré de manière aléatoire, le nom et la version de l’app, le type d’appareil (iPhone) et le système d’exploitation (iOS). Vous saisissez votre mot de passe Plex uniquement sur la page de Plex ; Mosaik ne le voit jamais. Vous saisissez dans Mosaik le code PIN d’un utilisateur Plex Home protégé ; l’app l’envoie à Plex et ne l’enregistre pas.
- **Échanges avec Plex.** Après la connexion à votre compte, l’app utilise votre jeton d’accès Plex pour demander à Plex la liste des utilisateurs et des serveurs de votre compte. Par la suite, elle redemande les informations sur votre utilisateur Plex et les serveurs, par exemple quand vous ouvrez l’app ou changez de réseau. Elle demande aussi à Plex votre adresse IP, afin de savoir si vous êtes sur le même réseau que votre serveur.
- **Vos serveurs Plex.** L’app envoie des requêtes aux serveurs Plex Media Server que vous choisissez, pour afficher et synchroniser les bibliothèques, lire et télécharger des contenus et enregistrer la position de lecture, l’état de lecture (vu ou non vu), les notes que vous attribuez, les favoris, les playlists, les collections ainsi que le choix de la piste audio et des sous-titres. La synchronisation s’effectue aussi en arrière-plan. Les serveurs reçoivent votre jeton d’accès Plex, l’identifiant client, le nom et la version de l’app, le type d’appareil et la version d’iOS et, pendant la lecture, des informations techniques telles que le temps de chargement et le type de connexion réseau. Ces serveurs sont exploités par vous-même ou par la personne qui les partage avec vous. Si un serveur n’est pas joignable directement, la connexion peut passer par le service Relay de Plex.
- **Votre serveur Jellyfin.** Si vous créez un profil pour un serveur Jellyfin, l’app se connecte uniquement à l’adresse que vous saisissez ; Plex n’intervient pas. Pour vous connecter, elle envoie votre nom d’utilisateur et votre mot de passe à ce serveur et n’enregistre pas le mot de passe. Avec la connexion rapide (Quick Connect), elle envoie, à la place du mot de passe, un identifiant associé au code affiché. Le serveur reçoit aussi le nom et la version de l’app, le type d’appareil (« iPhone »), des indications sur la version d’iOS, un identifiant aléatoire pour chaque profil et, après la connexion, le jeton d’accès qu’il a lui-même émis. L’app lui envoie des requêtes pour afficher et synchroniser les bibliothèques, y compris en arrière-plan, et pour lire et télécharger des contenus. Pendant la lecture, elle lui indique les formats vidéo que votre appareil peut lire, le contenu en cours de lecture, la position, si la lecture est en pause, ainsi que la piste audio et les sous-titres choisis. Quand vous modifiez l’état de lecture (vu ou non vu), les favoris, les playlists ou les collections, elle envoie aussi ces modifications et les noms que vous donnez. Ce serveur est exploité par vous-même ou par la personne qui vous y donne accès. Si son adresse n’est pas chiffrée (`http://`), d’autres personnes sur les réseaux empruntés par la connexion peuvent lire ces données, y compris le mot de passe ; l’app vous demande votre accord avant d’utiliser une telle adresse.
- **Images, bandes-annonces et extras de Plex.** L’app charge les affiches, les autres images et les vidéos depuis votre serveur Plex. Certaines adresses fournies par le serveur renvoient vers d’autres serveurs, par exemple vers les serveurs d’images de Plex ou vers le fournisseur d’une bande-annonce ; l’app charge alors ces images et ces vidéos depuis ces serveurs. L’autre serveur apprend ce qui est demandé, mais ne reçoit ni votre jeton d’accès Plex ni l’identifiant client. Cela vaut aussi pour les photos de profil d’utilisateurs Plex qui ne sont pas stockées chez Plex.
- **Noms de lieux et plans d’Apple.** L’app affiche le nom du lieu où une photo a été prise. Pour cela, elle envoie au service de cartographie d’Apple la position enregistrée dans la photo, arrondie à un kilomètre près environ, dès que vous ouvrez la photo. Rien n’est envoyé pour les photos que vous n’ouvrez pas ou que vous faites seulement défiler rapidement. Quand vous ouvrez les infos de la photo ou le plan en plein écran, l’app récupère auprès d’Apple la partie du plan située autour du lieu exact de prise de vue ; Apple apprend ainsi quelle zone est affichée. Vous pouvez désactiver ces deux fonctions dans **Réglages › Confidentialité › Lieux et plans des photos**. L’app n’envoie à Apple ni la photo elle-même, ni son nom de fichier, ni vos informations de connexion à Plex ou à Jellyfin, ni la position de votre appareil.
- **Synchronisation iCloud.** La synchronisation iCloud est un réglage propre à chaque profil, **Synchroniser ce profil avec iCloud**, dans les **Réglages**. Elle est désactivée jusqu’à ce que vous l’activiez ; un profil que vous configurez depuis iCloud commence avec la synchronisation activée. Lorsque votre iPhone est connecté à iCloud, l’app lit la liste des profils que Mosaik a enregistrés dans votre iCloud, afin de pouvoir vous les proposer ; elle n’y enregistre aucun profil ni aucun réglage avant que la synchronisation iCloud soit activée pour un profil. Tant que la synchronisation iCloud est activée pour un profil, l’app enregistre ce profil et ses réglages dans votre propre iCloud, chez Apple, afin qu’ils apparaissent sur vos autres appareils qui utilisent le même compte Apple. Pour chaque profil, il s’agit de son nom, de votre nom d’utilisateur sur le serveur, des identifiants de l’utilisateur et du serveur, des identifiants des bibliothèques que le profil affiche et, pour un serveur Jellyfin, de ses adresses ; ces données sont enregistrées chiffrées dans votre base de données iCloud privée. Les réglages sont l’apparence de l’app, l’ordre des onglets, les tris, ainsi que les réglages de lecture, du floutage de l’app en arrière-plan, des lieux dans les photos, de la synchronisation de la bibliothèque avec ses limites de cache et des téléchargements. Les mots de passe, les codes PIN, les jetons d’accès, le verrouillage de l’app et les adresses des serveurs Plex n’en font jamais partie ; vous vous connectez une fois sur chaque appareil. Le développeur n’a aucun accès à ces données. **Réglages › Gérer les profils** montre quels profils de cet appareil sont synchronisés et quels profils de votre iCloud ne sont pas sur cet appareil. Si vous désactivez la synchronisation iCloud pour un profil, ce qui est déjà enregistré reste dans votre iCloud. Vous l’y supprimez avec **Supprimer tous les profils iCloud**, qui supprime tout ce que Mosaik a enregistré dans votre iCloud et conserve les profils sur vos appareils, avec **Supprimer de cet appareil et d’iCloud**, que l’app propose lorsque vous supprimez un profil dont la synchronisation iCloud est activée ou que vous choisissez **Supprimer les profils de cet appareil**, avec **Supprimer d’iCloud** pour un profil qui n’est pas sur cet appareil, ou dans les réglages iCloud de votre iPhone.

Ces données circulent entre votre appareil et les services et serveurs mentionnés ; le développeur ne les reçoit pas. Chacun de ces services et serveurs reçoit également votre adresse IP. Leurs exploitants sont responsables du traitement qu’ils effectuent ensuite ; pour Apple, dans l’Espace économique européen, il s’agit d’Apple Distribution International Limited, en Irlande. Plex et Apple peuvent aussi traiter des données aux États-Unis. Leurs déclarations indiquent sur quelle base ils le font et combien de temps ils conservent les données : [politique de confidentialité de Plex](https://www.plex.tv/about/privacy-legal/) (en anglais), [Plans d’Apple et confidentialité](https://www.apple.com/legal/privacy/data/fr/apple-maps/) et [Engagement de confidentialité d’Apple](https://www.apple.com/legal/privacy/fr-ww/).

Pour autant que le développeur soit responsable de ces transmissions, elles reposent sur l’article 6, paragraphe 1, point b), du RGPD, car les fonctions que vous utilisez les nécessitent. Pour la transmission à Apple, c’est l’article 6, paragraphe 1, point f), du RGPD qui s’applique ; l’intérêt légitime est d’afficher le lieu où la photo ouverte a été prise.

### Données conservées sur votre appareil

- Dans le trousseau d’iOS : vos informations de connexion à Plex ou à Jellyfin (les jetons d’accès de chaque profil), l’identifiant client aléatoire, un identifiant aléatoire distinct pour chaque profil Jellyfin et le code de verrouillage de l’app, si vous en définissez un. Le code n’est enregistré que sous une forme protégée.
- Les réglages et les profils, dont le nom de l’utilisateur Plex ou Jellyfin ainsi que le nom et les adresses du serveur.
- Les films, épisodes et autres vidéos que vous téléchargez, avec leurs sous-titres, leurs images et leurs métadonnées.
- La position de lecture, le choix de la piste audio et des sous-titres ainsi que les changements de l’état de lecture qui n’ont pas encore été envoyés à votre serveur.
- Les paroles des morceaux ainsi que les caches des données des bibliothèques, des images et des aperçus vidéo. Les données des bibliothèques comprennent aussi l’état de lecture et les notes ainsi que, pour les photos, la date et l’heure de prise de vue, les données de l’appareil photo et le lieu.

Sur votre appareil, l’app enregistre et lit des informations uniquement pour vous fournir les fonctions que vous utilisez (article 25, paragraphe 2, point 2, de la TDDDG). Le développeur ne reçoit pas ces données. Si vous sauvegardez votre iPhone, la sauvegarde contient les réglages de l’app, dont le nom de l’utilisateur Plex ou Jellyfin et les adresses du serveur, mais aucune vidéo téléchargée.

Vous pouvez effacer les caches dans les réglages de l’app. Quand vous supprimez un profil, l’app supprime de l’appareil les informations de connexion, les réglages, les téléchargements et les caches de ce profil. Pour un profil dont la synchronisation iCloud est activée, vous pouvez aussi supprimer de cet appareil uniquement sa connexion et conserver ses données (**Se déconnecter sur cet appareil**) ; sinon, il n’existe pas de fonction de déconnexion distincte. Pour un profil Jellyfin, l’app se déconnecte aussi du serveur s’il est joignable. Les cookies de la page de connexion de Plex peuvent subsister jusqu’à ce que vous supprimiez l’app.

Quand vous supprimez l’app, iOS supprime les fichiers et les réglages de l’app, mais des éléments peuvent rester dans le trousseau. Si vous réinstallez Mosaik plus tard, l’app supprime les anciennes informations de connexion lors du premier lancement. Pour que vos informations de connexion disparaissent immédiatement de l’appareil, supprimez d’abord tous les profils dans **Réglages › Gérer les profils**, puis l’app ; il reste alors tout au plus l’identifiant client aléatoire. L’accès lui-même reste valable chez Plex jusqu’à ce que vous le révoquiez dans votre compte Plex. Pour un serveur Jellyfin, il prend fin quand vous supprimez le profil ; si le serveur n’était pas joignable à ce moment-là, son administrateur peut supprimer l’accès dans la rubrique « Appareils ».

### Autorisations

- **Face ID** (Touch ID sur certains iPhone) déverrouille un profil si vous activez le verrouillage de l’app pour ce profil. La vérification est effectuée par iOS ; l’app ne reçoit aucune donnée biométrique, seulement le résultat.
- **L’accès au réseau local** permet à l’app de joindre un serveur Plex ou Jellyfin directement sur votre réseau.

L’app n’accède ni à la position, ni à l’appareil photo, ni au micro, ni aux photos de votre iPhone.

## 5. TestFlight

Si vous testez Mosaik avec TestFlight, c’est Apple qui est responsable de ce service ; les conditions et la politique de confidentialité d’Apple s’appliquent. Apple met à la disposition du développeur des rapports de plantage, des informations d’utilisation (par exemple les installations et les sessions) et les commentaires que vous envoyez, y compris les captures d’écran et le nom ou l’adresse e-mail qui vous identifient dans TestFlight.

Le développeur utilise ces données uniquement pour trouver et corriger les erreurs de l’app. La base juridique est l’article 6, paragraphe 1, point f), du RGPD ; l’intérêt légitime est de proposer une app sans erreur. Les données ne sont utilisées que le temps nécessaire à cette fin.

## 6. Contact par e-mail

Si vous écrivez à [mosaikplayer@mailbox.org](mailto:mosaikplayer@mailbox.org), votre adresse et votre message servent uniquement à répondre à votre demande. La base juridique est l’article 6, paragraphe 1, point b), du RGPD si votre demande concerne l’utilisation de l’app, sinon l’article 6, paragraphe 1, point f), du RGPD (intérêt à répondre aux demandes). Les messages sont supprimés une fois la demande traitée, sauf si la loi impose de les conserver.

La boîte e-mail est hébergée par Heinlein Hosting GmbH, Schwedter Straße 8/9A, 10119 Berlin, Allemagne (mailbox.org), en qualité de sous-traitant au sens de l’article 28 du RGPD.

## 7. Signalements sur GitHub

Les signalements de problèmes, les commentaires et les questions sont traités dans un [dépôt GitHub public](https://github.com/mosaikplayer/mosaik-player-ios). Ce que vous y écrivez est public. Votre compte GitHub et le traitement effectué par GitHub relèvent de la [déclaration de confidentialité de GitHub](https://docs.github.com/fr/site-policy/privacy-policies/github-general-privacy-statement). Le développeur lit et modère les contributions et y répond ; la base juridique est l’article 6, paragraphe 1, point f), du RGPD (intérêt à traiter les signalements). N’y publiez ni jetons d’accès, ni adresses de serveur, ni autres données à caractère personnel ; ces informations sont supprimées dès qu’elles sont repérées.

## 8. Vos droits

Vous disposez, à l’égard du responsable du traitement, du droit d’accès (article 15 du RGPD), du droit de rectification (article 16), du droit à l’effacement (article 17), du droit à la limitation du traitement (article 18) et du droit à la portabilité des données (article 20). Pour les exercer, écrivez à l’adresse indiquée ci-dessus. Pour les données détenues par Plex, Apple ou GitHub, adressez-vous à ces entreprises ; pour les données qui se trouvent sur un serveur Plex ou Jellyfin qu’une personne partage avec vous, adressez-vous à cette personne.

**Droit d’opposition (article 21 du RGPD) :** lorsqu’un traitement est fondé sur l’article 6, paragraphe 1, point f), du RGPD, vous pouvez vous y opposer à tout moment, pour des raisons tenant à votre situation particulière. Pour vous opposer à la récupération des noms de lieux et des plans auprès d’Apple, désactivez cette fonction dans les réglages de l’app.

Vous avez également le droit d’introduire une réclamation auprès d’une autorité de contrôle de la protection des données (article 77 du RGPD), en particulier dans l’État membre de votre résidence habituelle. L’autorité compétente pour le responsable du traitement est le [commissaire à la protection des données et à la liberté de l’information du Land de Bade-Wurtemberg](https://www.baden-wuerttemberg.datenschutz.de/) (Landesbeauftragter für den Datenschutz und die Informationsfreiheit Baden-Württemberg, site en allemand).

## 9. Autres informations

- Vous n’avez pas l’obligation de fournir des données à caractère personnel. Si vous ne vous connectez ni à votre compte Plex ni à un serveur Jellyfin, l’app ne peut toutefois pas lire vos contenus.
- Il n’y a ni prise de décision automatisée ni profilage (article 22 du RGPD).
- Mosaik ne s’adresse pas aux enfants et ne collecte pas sciemment de données auprès d’eux.

## 10. Modifications

Les modifications sont publiées sur cette page avec une nouvelle date de mise à jour. Les versions précédentes restent consultables dans l’[historique de la page](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/fr/privacy.md), et les versions plus anciennes, où toutes les langues figuraient sur une seule page, dans l’[historique de cette ancienne page](https://github.com/mosaikplayer/mosaik-player-ios/commits/main/docs/privacy.md).
