# Politique de confidentialité — Compte en ligne AMDTVMATE / Privacy policy — AMDTVMATE online account


Dernière mise à jour / Last updated: 16 décembre 2026 / 16 December 2026

[Français](#français) · [English](#english)

---

## Français

### 1. Qui sommes-nous

Le responsable du traitement est **AMDTVMATE**, éditeur de l'application AMDTVMATE. Contact : **amdtvmate@gmail.com**.

### 2. En bref

AMDTVMATE propose un compte en ligne pour retrouver vos profils, réglages, favoris, historique et reprises de lecture sur tous vos appareils (TV, Fire TV, tablette, téléphone, ordinateur). Il sert aussi à compter les lectures en cours sur un même abonnement. Ces données servent uniquement à cela. AMDTVMATE ne les vend pas, ne les analyse pas et ne les utilise pas pour de la publicité. Certaines fonctions (affiches, sous-titres, météo…) envoient à des services extérieurs les informations dont elles ont besoin : la liste est en partie 4.

### 3. Données conservées

- **Compte** : adresse e-mail et mot de passe. Le mot de passe est géré par Google Firebase Authentication ; AMDTVMATE ne le voit jamais et ne le conserve pas.
- **Contenu du compte** :
  - profils : nom, avatar, mode enfant, empreinte du code PIN ;
  - réglages de l'application et thème de chaque profil ;
  - lieu saisi pour la météo (ville ou coordonnées), si vous en indiquez un ;
  - recherches récentes : à partir de la version 1.3.0, l'application ne les envoie plus. Une ancienne liste, envoyée par une version précédente, peut rester dans le compte tant qu'un appareil à jour n'a pas renvoyé ses réglages ;
  - modèle du dernier appareil qui a envoyé les réglages, et une empreinte qui sert à le reconnaître. Elle est calculée à partir de l'identifiant Android de l'appareil ou, sur PC, d'un identifiant aléatoire créé par l'app ;
  - personnalisation : catégories masquées, ordres, listes ;
  - favoris, historique de visionnage, positions de reprise de lecture ;
  - playlists : adresse du serveur, identifiant et mot de passe (adresse MAC et identifiants pour les portails Stalker) ;
  - mot de passe du proxy, clés API personnelles (TMDB, OpenSubtitles, TheIntroDB) et connexions OpenSubtitles ;
  - dates : création des profils et des playlists, ajout des favoris, visionnages, dernières modifications et derniers envois ;
  - suppressions, avec leur date : nom du profil supprimé, adresse et identifiant de la playlist supprimée, favori ou élément d'historique retiré. Elles évitent qu'un autre appareil remette ce que vous avez supprimé.
- **Lecture en cours** (TV, téléphone, tablette et ordinateur, à partir de la version 1.3.0) : pendant que vous regardez un contenu d'un abonnement avec identifiant, l'appareil enregistre dans votre compte :
  - son nom (celui choisi dans ses réglages, le nom du PC sous Windows, ou son modèle) et un identifiant aléatoire ;
  - le titre du contenu regardé (chaîne, film ou épisode) ;
  - une empreinte de l'abonnement, calculée à partir de l'adresse du serveur et de l'identifiant, sans les contenir en clair ;
  - l'heure du dernier signal, et la demande d'arrêt envoyée par un autre de vos appareils, s'il y en a une.

  Cela sert à limiter le nombre de lectures simultanées sur l'abonnement, à afficher vos appareils en cours de lecture et à arrêter l'un d'eux depuis un autre.
- **Ce qui n'est pas conservé** :
  - fond d'écran personnel ;
  - position géographique détectée automatiquement ;
  - identifiant publicitaire.
- **Identifiants techniques** : chaque appareil reçoit aussi des identifiants aléatoires, nécessaires à la connexion et à la synchronisation.

### 4. Services extérieurs

Pour certaines fonctions, l'app contacte directement d'autres services, sans passer par votre compte AMDTVMATE. Comme tout service Internet, ils voient votre adresse Internet (adresse IP) et appliquent leurs propres règles de confidentialité. L'app ne leur envoie ni l'e-mail ni le mot de passe de votre compte AMDTVMATE.

| Service | À quoi il sert | Ce que l'app lui envoie | Comment l'éviter |
|---|---|---|---|
| **TMDB** | Affiches, résumés, acteurs, tendances | Titre, année ou numéro du film ou de la série, nom recherché, langue | Pas de réglage pour l'arrêter |
| **YouTube** (Google) | Bandes-annonces | Numéro de la vidéo, langue | Désactiver « Bande-annonce dans le bandeau » et ne pas lancer de bande-annonce |
| **OpenSubtitles** | Sous-titres en ligne | Titre ou numéro du film ou de l'épisode, langues voulues, empreinte du fichier pour un téléchargement ; votre identifiant et votre mot de passe OpenSubtitles si vous vous y connectez | Ne pas chercher de sous-titres en ligne, et désactiver « Sous-titres en ligne automatiques » |
| **TheIntroDB** | Passer l'intro et le générique | Numéro TMDB du film ou de la série, saison, épisode, durée | Désactiver toutes les parties dans « Passer l'intro et le générique » |
| **ESPN** | Matchs, scores et classements | Sport, ligue, équipe, match et dates consultés | Ne suivre aucune ligue ni équipe, et ne pas ouvrir la rubrique Sports. Les ligues suivies sont mises à jour automatiquement |
| **XMLTV FR** | Guide AMDTVMATE, ajouté au départ | Rien sur vos chaînes : l'app télécharge le guide entier | Supprimer ce guide dans les réglages du guide |
| **ipapi.co** | Trouver votre ville et votre fuseau horaire pour la météo | Rien de plus que votre adresse IP, dont il déduit une position approximative. Pas de GPS | Saisir un lieu pour la météo, ou désactiver « Afficher la météo » |
| **Open-Meteo** | Météo et heure locale | Position approximative, ou lieu que vous avez saisi | Désactiver « Afficher la météo » |
| **GitHub** | Mises à jour de l'app | Rien sur vous : l'app lit la liste des versions | Désactiver « Rechercher des mises à jour au démarrage » et ne pas lancer de recherche |

- **Clés personnelles** : si vous saisissez votre propre clé TMDB, OpenSubtitles ou TheIntroDB, elle est envoyée au service concerné.
- **Vos playlists** : pour lire vos chaînes et vos films, l'app se connecte au serveur de votre fournisseur, avec l'identifiant et le mot de passe de la playlist. Les logos et les images peuvent venir d'autres serveurs, choisis par ce fournisseur.
- **Recherche vocale** : votre voix est traitée par le service vocal de votre appareil (celui d'Android ou de Windows). L'app reçoit seulement le texte.
- **Diffusion vers un téléviseur** (Google Cast, sur téléphone et tablette) : l'adresse et le titre de la vidéo sont envoyés au téléviseur choisi.
- **Réglages facultatifs** : si vous choisissez un DNS sécurisé (Google, Cloudflare, Quad9 ou le vôtre), il voit les noms des serveurs contactés. Si vous utilisez un proxy, il fait passer les connexions de l'app. Le test du proxy contacte un serveur de Google.

### 5. Où et combien de temps

- **Hébergement** : Google Firebase (Cloud Firestore et Authentication), centre de données de l'Union européenne (Belgique). Google agit comme sous-traitant.
- **Durée** : les données sont gardées tant que le compte existe. Les suppressions faites dans l'app (favori retiré, profil supprimé) sont propagées à vos appareils.
- **Profil supprimé** : ses favoris, son historique et ses reprises peuvent rester dans le compte en ligne jusqu'à la suppression du compte.
- **Lecture en cours** : ces informations sont effacées quand la lecture s'arrête, ou après environ une minute et demie de pause. Si l'appareil s'éteint ou perd Internet à ce moment-là, elles ne comptent plus après environ 25 minutes, mais peuvent rester enregistrées jusqu'à la prochaine lecture sur cet appareil.

### 6. Qui y a accès

- Seul votre compte peut lire et écrire ses données depuis l'application : les règles de sécurité de la base refusent l'accès aux autres comptes.
- Les données du compte ne sont pas chiffrées de bout en bout : l'administrateur du service pourrait techniquement les lire. La copie des réglages, des playlists et de leurs mots de passe est seulement masquée.
- AMDTVMATE ne consulte pas le contenu des comptes.

### 7. Vos droits (RGPD)

- **Suppression** : dans l'app, Paramètres › Mon compte › **Supprimer mon compte** (sur téléphone et tablette : photo de profil › Mon compte). Le compte, vos profils, réglages, playlists, favoris, historique, reprises et lectures en cours enregistrés en ligne sont effacés définitivement. Les données déjà présentes sur un appareil y restent. **Avant de supprimer votre compte, arrêtez la lecture sur cet appareil et fermez complètement AMDTVMATE sur tous les autres** (revenir à l'accueil de la TV ne suffit pas). Sinon, un appareil encore ouvert pourrait renvoyer des données en ligne après la suppression, pendant une heure au plus.
- **Accès, rectification, portabilité** : vos données sont visibles et modifiables dans l'app. Une copie complète peut être exportée par Paramètres › Sauvegarde et restauration (sur téléphone et tablette : photo de profil › Sauvegarde et restauration).
- **Contact** : **amdtvmate@gmail.com**, pour toute question ou demande.
- **Réclamation** : vous pouvez saisir la CNIL (www.cnil.fr).

### 8. Pourquoi un compte est nécessaire

Le compte est requis pour utiliser AMDTVMATE : c'est lui qui transporte vos profils et vos playlists d'un appareil à l'autre, et qui permet de compter les lectures en cours sur un abonnement. Base légale : l'exécution du service que vous demandez (article 6.1.b du RGPD).

### 9. Modifications

Toute modification de cette politique sera publiée à cette même adresse, avec sa date.

---

## English

### 1. Who we are

The data controller is **AMDTVMATE**, publisher of the AMDTVMATE app. Contact: **amdtvmate@gmail.com**.

### 2. In short

AMDTVMATE offers an online account so you find your profiles, settings, favorites, history and resume points again on all your devices (TV, Fire TV, tablet, phone, computer). It is also used to count the streams playing on the same subscription. This data is used for those purposes only. AMDTVMATE does not sell it, analyse it or use it for advertising. Some features (posters, subtitles, weather…) send external services the information they need: the list is in section 4.

### 3. Data we keep

- **Account**: e-mail address and password. The password is handled by Google Firebase Authentication; AMDTVMATE never sees it and never stores it.
- **Account content**:
  - profiles: name, avatar, kids mode, PIN code hash;
  - app settings and each profile's theme;
  - the place entered for the weather (city or coordinates), if you give one;
  - recent searches: from version 1.3.0, the app no longer sends them. An old list sent by an earlier version may remain in the account until an up-to-date device sends its settings again;
  - the model of the last device that sent the settings, and a fingerprint used to recognize it. It is computed from the device's Android ID or, on a PC, from a random identifier created by the app;
  - customization: hidden categories, orders, lists;
  - favorites, watch history, resume positions;
  - playlists: server address, username and password (MAC address and identifiers for Stalker portals);
  - proxy password, personal API keys (TMDB, OpenSubtitles, TheIntroDB) and OpenSubtitles sign-ins;
  - dates: creation of profiles and playlists, favorites added, viewings, latest changes and latest uploads;
  - deletions, with their date: name of the deleted profile, address and username of the deleted playlist, favorite or history item removed. They keep another device from putting back what you deleted.
- **Current playback** (TV, phone, tablet and computer, from version 1.3.0): while you watch something from a subscription with a username, the device saves in your account:
  - its name (the one set in its settings, the PC name on Windows, or its model) and a random identifier;
  - the title being watched (channel, movie or episode);
  - a fingerprint of the subscription, computed from the server address and the username, without containing them in clear;
  - the time of the last signal, and the stop request sent by another of your devices, if any.

  This is used to limit the number of simultaneous streams on the subscription, to show your devices that are playing, and to stop one of them from another.
- **What we do not keep**:
  - personal wallpaper;
  - automatically detected location;
  - advertising identifier.
- **Technical identifiers**: each device also gets random identifiers, needed to sign in and to sync.

### 4. External services

For some features, the app contacts other services directly, without going through your AMDTVMATE account. Like any Internet service, they see your Internet address (IP address) and apply their own privacy rules. The app does not send them the e-mail or password of your AMDTVMATE account.

| Service | What it is for | What the app sends | How to avoid it |
|---|---|---|---|
| **TMDB** | Posters, summaries, cast, trends | Title, year or number of the movie or series, name searched for, language | No setting to turn it off |
| **YouTube** (Google) | Trailers | Video number, language | Turn off "Trailer in the backdrop" and do not start a trailer |
| **OpenSubtitles** | Online subtitles | Title or number of the movie or episode, languages wanted, fingerprint of the file for a download; your OpenSubtitles username and password if you sign in to it | Do not search for online subtitles, and turn off "Automatic online subtitles" |
| **TheIntroDB** | Skipping intros and credits | TMDB number of the movie or series, season, episode, duration | Turn off every part in "Skip intro & credits" |
| **ESPN** | Matches, scores and standings | Sport, league, team, match and dates viewed | Follow no league or team, and do not open the Sports section. Followed leagues are updated automatically |
| **XMLTV FR** | AMDTVMATE guide, added at the start | Nothing about your channels: the app downloads the whole guide | Delete this guide in the guide settings |
| **ipapi.co** | Finding your city and time zone for the weather | Nothing more than your IP address, from which it works out an approximate location. No GPS | Enter a place for the weather, or turn off "Show weather" |
| **Open-Meteo** | Weather and local time | Approximate location, or the place you entered | Turn off "Show weather" |
| **GitHub** | App updates | Nothing about you: the app reads the list of versions | Turn off "Check updates on startup" and do not start a check |

- **Personal keys**: if you enter your own TMDB, OpenSubtitles or TheIntroDB key, it is sent to the service concerned.
- **Your playlists**: to play your channels and movies, the app connects to your provider's server with the playlist's username and password. Logos and pictures may come from other servers, chosen by that provider.
- **Voice search**: your voice is handled by your device's speech service (Android's or Windows'). The app receives only the text.
- **Casting to a television** (Google Cast, on phone and tablet): the address and title of the video are sent to the television you choose.
- **Optional settings**: if you choose a secure DNS (Google, Cloudflare, Quad9 or your own), it sees the names of the servers contacted. If you use a proxy, the app's connections go through it. The proxy test contacts a Google server.

### 5. Where and for how long

- **Hosting**: Google Firebase (Cloud Firestore and Authentication), data center in the European Union (Belgium). Google acts as a processor.
- **Retention**: data is kept as long as the account exists. Deletions made in the app (a favorite removed, a profile deleted) are propagated to your devices.
- **Deleted profile**: its favorites, history and resume points may stay in the online account until the account is deleted.
- **Current playback**: this information is erased when playback stops, or after about a minute and a half of pause. If the device is switched off or loses the Internet at that moment, it no longer counts after about 25 minutes, but may stay stored until the next playback on that device.

### 6. Who can access it

- Only your account can read and write its data from the app: the database security rules refuse access to other accounts.
- The account's data is not end-to-end encrypted: the service administrator could technically read it. The copy of settings, playlists and their passwords is only masked.
- AMDTVMATE does not look at the content of accounts.

### 7. Your rights (GDPR)

- **Deletion**: in the app, Settings › My account › **Delete my account** (on phone and tablet: profile picture › My account). The account and your online profiles, settings, playlists, favorites, history, resume points and current playback information are erased for good. Data already on a device stays there. **Before deleting your account, stop playback on this device and fully close AMDTVMATE on all the others** (going back to the TV's home screen is not enough). Otherwise, a device still open could send data online again after the deletion, for up to one hour.
- **Access, rectification, portability**: your data is visible and editable in the app. A full copy can be exported from Settings › Backup & Restore (on phone and tablet: profile picture › Backup & Restore).
- **Contact**: **amdtvmate@gmail.com**, for any question or request.
- **Complaint**: you may contact your data protection authority (in France: CNIL, www.cnil.fr).

### 8. Why an account is required

The account is required to use AMDTVMATE: it carries your profiles and playlists from one device to another, and makes it possible to count the streams playing on a subscription. Legal basis: performance of the service you ask for (GDPR Article 6(1)(b)).

### 9. Changes

Any change to this policy will be published at this same address, with its date.
