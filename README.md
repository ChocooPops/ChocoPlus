# 🍫 ChocoPlus

[![Electron](https://img.shields.io/badge/Electron-45.8.2-blue.svg)](https://www.electronjs.org/)
[![Angular](https://img.shields.io/badge/Angular-18.2.0-red.svg)](https://angular.io/)
[![.NET](https://img.shields.io/badge/.NET-9.0-purple.svg)](https://dotnet.microsoft.com/)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-6.1+-green.svg)](https://ffmpeg.org/)
[![License](https://img.shields.io/badge/License-Open_Source-yellow.svg)]()

**ChocoPlus** est une application desktop multimédia sophistiquée pour cinéphiles, développée avec Electron, Angular et C#. Elle offre une expérience de navigation et de visionnage de films et séries, avec deux lecteurs vidéo au choix : un lecteur intégré directement à l'application (MKV, H.265, pistes audio et sous-titres, grâce à ffmpeg) et **ChocoPlayer**, un lecteur natif externe basé sur VLC.

## 📋 Table des matières

- [Vue d'ensemble](#-vue-densemble)
- [Fonctionnalités principales](#-fonctionnalités-principales)
- [Téléchargements et mode hors ligne](#-téléchargements-et-mode-hors-ligne)
- [Lecteur vidéo intégré](#-lecteur-vidéo-intégré)
- [Architecture](#-architecture)
- [Modèle de données](#-modèle-de-données)
- [Internationalisation](#-internationalisation-i18n)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Développement](#-développement)
- [Build et déploiement](#-build-et-déploiement)
- [Structure du projet](#-structure-du-projet)
- [Technologies utilisées](#-technologies-utilisées)

## 🎬 Vue d'ensemble

ChocoPlus est une plateforme complète de gestion et de visionnage de contenu multimédia qui combine :
- Une interface moderne développée avec **Angular 18**
- Un système de backend sécurisé avec authentification par tokens JWT
- Un lecteur vidéo intégré à l'interface : **ffmpeg** convertit les vidéos à la volée pour **Media Source Extensions** (Chromium)
- Un lecteur vidéo natif haute performance développé en **C# .NET 9** utilisant **LibVLC** (ChocoPlayer)
- Une base de données relationnelle avec système de licences, sélections et categories

### Caractéristiques distinctives

- **Architecture hybride** : Interface Electron/Angular avec son lecteur intégré + Lecteur natif C#/WinForms, au choix dans les paramètres
- **Lecture des MKV H.265** dans l'application : vidéo décodée par le GPU, pistes audio AC3/EAC3/DTS converties, sous-titres texte et PGS
- **Sélections dynamiques** : Création de sélections thématiques de films/séries par type de page
- **Streaming HLS** : Support du streaming adaptatif avec hls.js (Fonctionnalité obsolète)
- **Téléchargement et mode hors ligne** : Films et épisodes téléchargés sur le disque, consultables et lisibles sans connexion
- **Authentification sécurisée** : Stockage sécurisé des tokens avec Keytar
- **Graphiques interactifs** : Visualisation d'un graphe avec D3.js et de plusieurs statistiques personnelles
- **Multilingue** : Interface disponible en français, anglais et japonais

## ✨ Fonctionnalités principales

### Gestion des utilisateurs
- **Inscription avec validation admin** : Les nouveaux comptes doivent être approuvés
- **Authentification JWT** : Connexion sécurisée avec refresh tokens
- **Profils personnalisés** : Photo de profil, informations personnelles
- **Gestion des rôles** : ADMIN, USER, FAMILY, NOT_ACTIVATE, SUSPENDED (seuls ADMIN et FAMILY peuvent télécharger des médias)

### Navigation et catalogue
- **Page Accueil** : Actualités avec News en vedette et sélections de films ou séries à la une = catalogue de film par réalisateur
- **Page Films** : Catalogue aléatoire avec vidéo tournante (NewsVideoRunning)
- **Page Séries** : Catalogue de série aléatoire, avec organisation par saisons et épisodes avec vidéo tournante
- **Page Recherche** : Moteur de recherche avancé par titre + affichage des plus grandes licenses de studio ou de saga
- **Page du Catalogue** : Visualisation du catalogue complet, avec la possibilité de trier et de filtrer le contenu selon la catégorie, la date, le type de média ...
- **Page Édition** (Admin uniquement) : Gestion complète des médias, licences, sélections, news, librarie ...

### Système de contenu
- **Licences** : Regroupement de contenu par licence (ex: MCU, Star Wars, Quentin Tarantino)
  - Chaque licence contient des **sélections** ordonnées
  - Peut avoir son propre logo, icône et fond d'écran
- **Sélections** : Collections thématiques de films/séries
  - Affichées sur les pages Accueil, Films et Séries
  - Ordre personnalisable via `orderIndex`
- **News** : Actualité en vedette sur la page d'accueil avec média associé
- **NewsVideoRunning** : Vidéo tournante sur les pages Films et Séries

### Lecteurs vidéo

Le lecteur se choisit dans **Paramètres → Autres options → Lecteur vidéo**, ou directement avec le mini interrupteur placé sous les boutons de la fenêtre : **Dans l'application** (par défaut) ou **ChocoPlayer**. Une seule vidéo est lue à la fois, quel que soit le lecteur.

**Lecteur intégré** (voir [Lecteur vidéo intégré](#-lecteur-vidéo-intégré)) :
- **MKV, H.265, AV1, VP9, H.264** lus directement dans la fenêtre de ChocoPlus
- **Pistes audio** : changement en cours de lecture, AC3/EAC3/DTS/TrueHD convertis en AAC
- **Sous-titres** : texte (SRT, ASS, WebVTT) et images Blu-ray (PGS)
- **Séries** : menu des épisodes par saison et épisode suivant automatique
- **Mini-lecteur** : la vidéo continue dans un petit lecteur, déplaçable et redimensionnable, pendant la navigation
- **Reprise de lecture** et choix des pistes mémorisé d'un média à l'autre

**ChocoPlayer** :
- **Lecteur natif C#** : Performance optimale avec LibVLCSharp
- **Sous-titres** : Support multi-langues synchronisé
- **Contrôles personnalisés** : Interface overlay avec gestion plein écran
- **Communication IPC** : Coordination avec l'interface Electron

**Communs aux deux** :
- **Reprises de lecture** : Système de statistiques pour continuer où vous vous êtes arrêté
- **Lecture locale prioritaire** : Un film ou un épisode téléchargé est lu depuis le disque plutôt qu'en streaming
- **Rien ne joue en fond** : pendant une vidéo, la bande-annonce des pages Films et Séries et la musique du jeu se mettent en pause

### Statistiques et graphiques
- **Graphiques dynamiques** : Visualisation avec D3.js
  - Répartition des films/séries
  - Statistiques par licence
  - Distribution par catégorie
  - Évolution de la bibliothèque
  - Diagramme fromage des catégories les plus visionnées
  - Statistique de nombre d'heure de visionnage par date
- **Suivi de visionnage** : État NOT_WATCHED, IN_PROGRESS ou FINISHED par média/épisode

## 📥 Téléchargements et mode hors ligne

Les films et les épisodes peuvent être téléchargés sur le disque pour être regardés sans connexion.

> **Accès** : les téléchargements sont réservés aux rôles **ADMIN** et **FAMILY**. Pour les autres rôles, les boutons de téléchargement et l'accès à la page Téléchargements ne sont pas affichés.

Tout le travail sur les fichiers (téléchargement, annulation, suppression, lecture des métadonnées) est fait par le **Main Process** (`app.js`). L'interface Angular le pilote par IPC.

### Pages

- **Page Téléchargements** (`/downloads`) : liste des médias téléchargés, progression en cours, historique, répartition de l'espace disque et suppression
- **Mode hors ligne** (`/offline-app`) : version de l'application utilisable sans connexion, limitée aux contenus téléchargés

### Stockage sur le disque

Les téléchargements sont rangés dans le dossier `userData` d'Electron (`%APPDATA%/ChocoPlus/downloads` sous Windows) :

```
downloads/
├── <movieId>/                    # Film
│   ├── metadata.json             # { media, info, videoPath }
│   ├── images/                   # Posters, fond, logo
│   └── <fichier vidéo>
│
└── <seriesId>/                   # Série
    ├── metadata.json             # { media, info } (sans vidéo)
    ├── images/                   # Posters de la série et des saisons
    └── <seasonId>/
        └── <episodeId>/
            ├── metadata.json     # { episode, videoPath }
            ├── images/           # Poster de l'épisode
            └── <fichier vidéo>
```

- Le nom du fichier vidéo vient de l'en-tête `Content-Disposition` de l'API. À défaut, il est déduit du `Content-Type` (`.mkv` par défaut).
- La vidéo est d'abord écrite dans un fichier `.part`, renommé une fois le téléchargement complet.
- Les images sont téléchargées localement et référencées en `file:///` dans les métadonnées.
- Les champs propres à l'affichage en ligne (crédits, catégories, progression…) sont retirés avant l'écriture du `metadata.json`.

### Déroulement d'un téléchargement

1. L'interface récupère les métadonnées du média auprès de l'API, puis appelle `download-media`.
2. Le Main Process télécharge les images, puis la vidéo depuis `download/download-movie/<id>` ou `download/download-episode/<id>` (avec le token JWT et la clé secrète de l'API).
3. La progression est envoyée à l'interface avec l'événement `download-progress` : au plus une fois toutes les 500 ms ou à chaque point de pourcentage, puis `percent: 100` à la fin. L'interface en déduit la vitesse et le temps restant.
4. Pour un épisode, les métadonnées de la série ne sont téléchargées que si elles ne sont pas déjà sur le disque.

### Annulation

- `cancel-download` interrompt le téléchargement en cours (`AbortController`). Il attend que les fichiers partiels soient supprimés, puis renvoie `{ key, fileName }`.
- `fileName` est le nom du fichier vidéo s'il était connu, sinon le titre du film ou le nom de l'épisode.
- Si l'annulation arrive pendant que l'interface récupère encore les métadonnées, elle est mise en attente. Le `download-media` qui suit est alors ignoré, et l'annulation renvoie le nom tiré de ses métadonnées. Sans `download-media` au bout de 30 secondes, elle renvoie `fileName: null`.
- Après un échec ou une annulation, seul le dossier de l'épisode est supprimé. Les dossiers de la saison et de la série ne sont supprimés que s'ils sont vides et qu'aucun autre épisode de la même série n'est en cours de téléchargement.

### Suppression

`delete-download` supprime un film, une série, une saison ou un épisode. Une saison sans épisode et une série sans saison sont supprimées automatiquement. Le résultat contient :
- `entries` : la liste des éléments supprimés (`{ key, fileName, episode }`)
- `media` : les métadonnées du média concerné
- `hasNoEpisode` : pour un épisode, `true` si sa saison n'a plus aucun épisode (sinon `null`)

Les suppressions ne sont jamais interrompues, pour ne pas laisser un dossier à moitié supprimé.

### Saisons d'une série téléchargée

`list-downloads` et `download-media` renvoient les séries avec leurs saisons formatées :
- `hasNoEpisodes` : la saison n'a aucun épisode téléchargé
- `isClicked` : la saison sélectionnée à l'ouverture, celle de l'épisode créé ou mis à jour le plus récemment

### Progression hors ligne

Quand un lecteur signale une progression (`UPDATE_PROGRESS` pour ChocoPlayer, `player:save-progress` pour le lecteur intégré), elle est aussi écrite dans le `metadata.json` du film ou de l'épisode téléchargé (`watchProgress`, `stateProgress`, `updatedAt`). Un média est considéré comme terminé à partir de 93 % de visionnage. `get-last-watched-episode` utilise ces dates pour retrouver le dernier épisode regardé d'une série.

### Fermeture et rechargement

À la fermeture de l'application ou lors d'un `reload-app` :
- si une vidéo est lue dans le lecteur intégré, sa progression est d'abord enregistrée (sur le disque et sur le serveur, voir [Progression de lecture](#progression-de-lecture)) ;
- les téléchargements en cours sont annulés (fichiers partiels supprimés) et les suppressions en cours sont attendues avant de continuer.

### IPC disponibles

| Canal | Rôle |
|-------|------|
| `download-media` | Télécharge un film ou un épisode (et les métadonnées de la série si besoin) |
| `cancel-download` | Annule un téléchargement et renvoie `{ key, fileName }` |
| `download-progress` | Événement de progression envoyé à l'interface |
| `delete-download` | Supprime un film, une série, une saison ou un épisode |
| `list-downloads` | Liste les médias téléchargés, du plus ancien au plus récent |
| `download-is-empty` | Indique si aucun média n'est téléchargé |
| `is-media-downloaded` | Indique si un film ou une série est téléchargé |
| `is-episode-downloaded` | Indique si un épisode est téléchargé |
| `get-media-info` | Renvoie les informations (`info`) d'un média téléchargé |
| `get-all-episodes` | Renvoie les épisodes téléchargés d'une saison, triés par numéro |
| `get-last-watched-episode` | Renvoie le dernier épisode regardé d'une série téléchargée |
| `get-storage-info` | Renvoie l'espace disque total et libre, la taille des téléchargements et celle du cache |

## 📺 Lecteur vidéo intégré

Le lecteur intégré lit les films et les épisodes directement dans la fenêtre de ChocoPlus, sans lancer ChocoPlayer, en ligne comme hors ligne.

Ce n'est pas une page : le composant `VideoPlayingComponent` est affiché **par-dessus** les pages par les deux cadres de l'application (`MainAppliComponent` et `OfflineAppliComponent`) tant que `PlayerSessionService` a un média ouvert. Ouvrir une vidéo ne change donc pas de page, et la page d'origine est toujours là en dessous.

### Choix du lecteur

Dans **Paramètres → Autres options → Lecteur vidéo** :

| Option | Effet |
|--------|-------|
| **Dans l'application** (par défaut) | La vidéo se lit dans ChocoPlus avec le lecteur intégré |
| **ChocoPlayer** | La vidéo s'ouvre dans le lecteur externe C# |

Le même choix se fait avec un **mini interrupteur placé sous les boutons de la fenêtre** (réduire, agrandir, fermer), dans la barre de titre (`VideoPlayerSwitchComponent`, dans `src/app/common-module/components`). Il a deux positions : **▶** à gauche (dans l'application) et **↗** à droite (ChocoPlayer). Un clic change de lecteur, et l'infobulle indique le lecteur en cours. Il n'apparaît que dans l'application (en ligne et hors ligne), pas sur les écrans de connexion. Il est aussi masqué quand le lecteur intégré couvre la fenêtre, pour ne pas se superposer à la vidéo ; il reste visible avec le mini-lecteur. En plein écran (F11), il reste à la même place : seuls les boutons de la fenêtre disparaissent. L'interrupteur et la page Paramètres restent synchronisés, même quand la page est ouverte. Le changement vaut pour les prochaines lectures : une vidéo déjà en cours n'est pas touchée.

Le choix est enregistré dans le `localStorage` (clé `VIDEO_PLAYER`, `VideoPlayerService`, qui le diffuse via `videoPlayer$`). Tous les boutons de lecture passent par `StreamService.launchPlayer`, qui lance le lecteur choisi. L'option **Forcer l'arrêt du lecteur vidéo** ne concerne que ChocoPlayer.

### Pourquoi ffmpeg

Chromium (le moteur d'Electron) décode le **H.265** en matériel, mais il ne sait pas lire l'audio **AC3 / EAC3 / DTS**, très courant dans les MKV, et n'expose jamais les sous-titres intégrés à un MKV. Le lecteur intégré passe donc par **ffmpeg**, dans le Main Process (`media-player.js`) :

```
Fichier téléchargé ou flux du serveur (MKV...)
        │
        ▼
ffprobe : liste des pistes (vidéo, audio, sous-titres) et durée
        │
        ▼
ffmpeg : remux à la volée en MP4 fragmenté ──► protocole chocostream:// ──► Media Source Extensions (<video>)
   ├── vidéo copiée telle quelle (aucun réencodage)
   ├── audio copié s'il est en AAC, sinon converti en AAC (jusqu'en 5.1)
   ├── sous-titres texte convertis en WebVTT ──► IPC player:subtitle-cues
   └── sous-titres PGS copiés (SUP) ──────────► IPC player:pgs-display-sets
```

- **Vidéo** : copiée quand Chromium sait la décoder (H.265 avec un décodeur matériel, H.264, AV1, VP9). Sinon (pas de décodeur H.265, H.264 10 bits, MPEG-2…), elle est convertie en H.264 1080p, ce qui sollicite le processeur.
- **Timestamps absolus** (`-copyts`, `frag_discont`) : le flux garde la timeline du film. Après un saut, le flux démarre à l'image clé précédente et le navigateur place la lecture exactement au temps demandé ; les sous-titres n'ont besoin d'aucun décalage.
- **Flux du serveur** : ChocoServ répond aux requêtes `Range` par morceaux de 10 Mo. ffmpeg est lancé avec `-reconnect` pour enchaîner ces réponses.

### Lecture

- **Sauts précis** : dans les données déjà reçues, le saut est immédiat ; plus loin, ffmpeg est relancé à la nouvelle position (quelques centaines de millisecondes).
- **Raccourcis clavier** (lecteur en grand) : **Espace** lecture / pause, **← / →** recul / avance de 15 s, **↑ / ↓** volume, **M** couper / rétablir le son. Le son revient au niveau qu'il avait ; le bouton volume fait la même chose.
- **Time code sur la barre de progression** : au survol, le temps sous la souris s'affiche au-dessus de la barre. Pendant un glisser, il suit la position visée, même hors de la barre, et reste bloqué aux extrémités. Lâcher la barre au-dessus de la vidéo ne la met pas en pause.
- **Tampon limité** : le flux n'est lu que s'il reste moins de ~2 min d'avance (moins pour les vidéos à fort débit, pour rester sous le quota MSE de Chromium). En pause, ffmpeg et le serveur attendent.
- **Coupure réseau** : un flux qui s'arrête en erreur reprend à la position courante ; après deux échecs sans progrès, une erreur s'affiche.
- **Reprise** : la lecture reprend où le média a été laissé, sauf s'il restait moins de 10 secondes.
- **Indicateur de chargement** : affiché seulement quand la vidéo manque de données (lecture, saut ou démarrage).
- **Image de fond au chargement** : dès l'ouverture du lecteur, l'image de fond du média s'affiche (la même version que sur la page du média, donc déjà en cache ; hors ligne, le fichier téléchargé). Elle s'efface en fondu au démarrage de la lecture, y compris quand la vidéo reprend en cours de route. L'attribut `poster` de la balise vidéo disparaissait dès le positionnement au point de reprise et laissait un écran noir.
- **Icônes préchargées** : au lancement de la première vidéo, toutes les icônes du lecteur sont chargées et décodées d'un coup (`VideoPlayingComponent` → `ImagePreloaderService.preloadPlayerIcons`). Ça inclut les contrôles, les retours clavier, les menus, le mini-lecteur et l'erreur. Elles restent ensuite en mémoire pour la session : les icônes qui apparaissent plus tard s'affichent tout de suite. Rien n'est chargé tant qu'aucune vidéo n'est lancée. La liste est dans `video-playing-module/models/player-icons.ts` : une nouvelle icône du lecteur doit y être ajoutée.

### Pistes audio et sous-titres

- Le menu des pistes affiche la langue de chaque piste et ce qui la distingue (titre, codec, canaux, « Forcés », « SDH », « PGS »).
- **Ouverture des menus** (pistes et épisodes, `components/player-panel`) :
  - un menu s'ouvre après un court survol du bouton (150 ms), ou tout de suite au clic ;
  - il se ferme 350 ms après que la souris a quitté le bouton et le menu, et revenir pendant ce délai le garde ouvert ;
  - un seul menu est ouvert à la fois : passer d'un bouton à l'autre bascule directement ;
  - un menu fermé ne réagit plus à la souris.
- Changer de piste audio ou de piste PGS relance le flux à la position courante, sans interruption visible.
- **Sous-titres texte** (SRT, ASS, SSA, WebVTT) : toutes les pistes sont extraites pendant la lecture et affichées par-dessus la vidéo, jusqu'à 40 pistes ; au-delà, les suivantes apparaissent comme non supportées. Les styles ASS sont simplifiés (italique, gras, souligné).
- **Sous-titres PGS** (Blu-ray) : seule la piste affichée est extraite. Ses images sont décodées (`pgs-subtitles.ts`) et dessinées sur un canvas aligné sur l'image.
- **VobSub (DVD) et DVB** : listés mais non supportés.
- Le dernier choix (langue, titre de la piste, sous-titres désactivés) est mémorisé dans le `localStorage` (`chocoplus.player.tracks`) et réappliqué au média suivant.

### Mini-lecteur

Le bouton **mini-lecteur** (dans les contrôles, à côté du plein écran) détache la vidéo : elle continue dans un petit lecteur (en bas à droite la première fois), et l'application reste utilisable.

- La vidéo n'est ni rechargée ni interrompue : c'est le même lecteur (flux, sous-titres texte et PGS, piste choisie) qui change de taille.
- Au survol : titre, **agrandir**, **fermer**, lecture/pause et barre de progression (cliquable). Un clic sur la vidéo (sans la déplacer) la remet en grand.
- **Déplacer** : glisser la vidéo. **Redimensionner** : tirer un coin ou le bord haut, gauche ou droit (le bord bas porte la barre de progression). Le format 16:9 est conservé, avec 280 px de large au minimum. Le mini-lecteur reste toujours dans la fenêtre, sous la barre de titre.
- Sa place et sa taille sont mémorisées (`chocoplus.player.mini` dans le `localStorage`) par rapport au coin de la fenêtre le plus proche : il garde sa place d'une vidéo à l'autre, d'une session à l'autre et quand la fenêtre change de taille (`mini-player-geometry.ts`).
- Les sous-titres texte suivent la taille du mini-lecteur.
- Naviguer vers une autre page pendant la lecture en grand (menu, Alt+←) passe automatiquement en mini-lecteur.
- Les raccourcis clavier du lecteur ne sont actifs qu'en grand, pour ne pas gêner la page.
- L'épisode suivant s'enchaîne aussi dans le mini-lecteur (compte à rebours compact avec « Lire » / « Annuler »).
- Lancer un autre média depuis une page le rouvre en grand. En cas d'erreur, le lecteur repasse en grand pour afficher le message.
- Le bouton **retour** du lecteur ferme la vidéo et laisse revenir la page d'origine.

### Séries

- **Menu des épisodes** : épisodes de chaque saison avec miniature, progression, titre et durée ; l'épisode en cours est mis en évidence. En ligne, les épisodes viennent du serveur ; hors ligne, ce sont les épisodes téléchargés (les saisons sans épisode téléchargé sont grisées).
- **Épisode suivant** : une carte apparaît pendant les 30 dernières secondes ; à la fin de l'épisode, un compte à rebours de 10 secondes lance le suivant (« Lire » / « Annuler »). Après le dernier épisode d'une saison, la lecture passe à la saison suivante. Un épisode déjà vu en entier repart du début.

### Progression de lecture

La progression est enregistrée toutes les 60 secondes, à la pause, en quittant le lecteur, à la fin du média et **à la fermeture de l'application** :
- dans le `metadata.json` si le média est téléchargé ;
- dans l'historique local et sur le serveur (`stat-user/save-watching-progress-movie|episode`). Une valeur déjà acceptée par le serveur n'est pas renvoyée.

À la fermeture de la fenêtre (ou au rechargement, ou à l'arrêt de l'application), le Main Process retient la fermeture et envoie `player:flush-progress` à l'interface. `StreamService` enregistre la position de la vidéo en cours, puis répond `player:progress-flushed`. Sans réponse au bout de 4 secondes, la fenêtre se ferme quand même.

### Une seule vidéo à la fois

- Démarrer le lecteur intégré arrête d'abord ChocoPlayer s'il est ouvert (même règle que lorsque ChocoPlayer change de média : sa progression est sauvegardée, sauf si « Forcer l'arrêt » est activé).
- Lancer ChocoPlayer pendant une lecture dans le lecteur intégré (en grand ou en mini-lecteur) enregistre sa progression, l'arrête et ferme le lecteur intégré.
- Les deux démarrages passent par la même file d'attente (`launchQueue`), pour que deux clics rapprochés ne se croisent pas.

### Médias en arrière-plan

Tant qu'une vidéo est ouverte (lecteur intégré en grand ou en mini-lecteur, ou ChocoPlayer), rien d'autre ne se fait entendre :
- **Bande-annonce des pages Films et Séries** : elle se met en pause dès le lancement du lecteur et reprend quand il se ferme. Ouverte pendant une lecture, la page ne lance pas la bande-annonce ; elle démarre à la fermeture du lecteur.
- Le bouton **relancer** de la bande-annonce reste utilisable : la vidéo du lecteur se met alors en pause. Remettre la vidéo en lecture (ou en lancer une autre) **coupe** la bande-annonce (`stopStreamingVideo()`) : la page revient à l'image et au bouton relancer.
- **Jeu hors ligne** : la musique se tait pendant la vidéo et reprend après. Quand le lecteur repasse en grand par-dessus le jeu, la partie se met en pause (Entrée pour reprendre) et le clavier revient au lecteur.

`MediaFocusService` (`src/app/common-module/services/media-focus/`) décide quel média peut jouer. Le lecteur intégré prend la main à l'ouverture et à chaque lecture, ChocoPlayer tant que son statut n'est pas `CLOSED`, une bande-annonce quand l'utilisateur la relance. Les autres médias attendent que la main leur revienne.

### Lecture locale prioritaire

Comme pour ChocoPlayer, `resolvePlayerSource` (`app.js`) lit d'abord le fichier téléchargé (`videoPath` du `metadata.json`). Si le média n'est pas téléchargé, ou si son fichier a été supprimé, le flux du serveur est utilisé. Seules les URL de flux du serveur configuré sont acceptées.

### IPC et protocole

| Canal | Rôle |
|-------|------|
| `player:prepare` | Arrête ChocoPlayer s'il tourne, choisit la source (fichier téléchargé ou serveur), lance `ffprobe` et renvoie les pistes et la durée avec un `sourceId` |
| `player:release` | Arrête les ffmpeg d'une source quand le lecteur est quitté |
| `player:save-progress` | Écrit la progression dans le `metadata.json` d'un média téléchargé |
| `player:subtitle-cues` | Événement : sous-titres texte extraits pendant la lecture |
| `player:pgs-display-sets` | Événement : sous-titres PGS extraits pendant la lecture |
| `player:stream-error` | Événement : un flux ffmpeg s'est arrêté en erreur |
| `player:flush-progress` / `player:progress-flushed` | Enregistrement de la progression avant la fermeture |
| `player:closed-by-choco-player` | Événement : ChocoPlayer a été lancé, le lecteur intégré a été arrêté |

Le flux vidéo est servi par le protocole `chocostream://media/<sourceId>?start=<s>&audio=<piste>&video=copy|h264&subs=<pistes texte>&pgs=<piste PGS>&session=<n>`. Chaque requête lance un ffmpeg, arrêté dès que l'interface cesse de lire (saut, changement de piste, lecteur quitté).

### Limites connues

- Sous-titres VobSub et DVB non supportés ; le positionnement et les couleurs des sous-titres ASS ne sont pas conservés.
- Dolby Vision profil 5 : couleurs incorrectes (Chromium ne gère pas ce format).
- Conversion H.264 de secours : gourmande en processeur, sans conversion des couleurs HDR.
- Le token de l'URL de flux n'est pas rafraîchi pendant la lecture (même comportement que ChocoPlayer).

## 🏗️ Architecture

ChocoPlus utilise une architecture hybride particulière :

```
┌──────────────────────────────────────────────┐
│              Electron Container              │
│  ┌────────────────────────────────────────┐  │
│  │       Angular 18 Application           │  │
│  │   (Interface utilisateur principale)   │───────────────────┐
│  │                                        │  │                │
│  │  - Routing & Navigation                │  │                │
│  │  - Services & Module Management        │  │                │
│  │  - API Communication (HTTP/JWT)        │  │                │
│  │  - Lecteur intégré (Media Source Ext.) │  │                │
│  └────────────────────────────────────────┘  │                │
│        │ IPC              ▲ chocostream://   │                │
│        ▼                  │ (MP4 fragmenté)  │                │
│  ┌────────────────────────────────────────┐  │                │
│  │         Main Process (Node.js)         │  │                │
│  │  - Window Management                   │  │                │
│  │  - Secure Token Storage (Keytar)       │  │                │
│  │  - File System Operations              │  │                │
│  │  - Downloads & Offline Storage         │  │                │
│  │  - Lecteur intégré (media-player.js)   │  │                │
│  │  - Process Spawning                    │  │                │
│  └────────────────────────────────────────┘  │                │
└──────────────────────────────────────────────┘                │
             │ Spawns              │ Spawns                     │
             ▼                     ▼                            │
┌──────────────────────────┐ ┌──────────────────────────┐       │
│  ChocoPlayer (C#/.NET)   │ │     ffmpeg / ffprobe     │       │
│                          │ │                          │       │
│  - LibVLCSharp           │ │  - Remux MKV → MP4 frag. │       │
│  - WinForms UI           │ │  - Audio → AAC           │       │
│  - Video Playback        │ │  - Sous-titres WebVTT    │       │
│  - Subtitle Rendering    │ │    et PGS                │       │
│  - Controls Overlay      │ │                          │       │
└──────────────────────────┘ └──────────────────────────┘       │
             │                     │                            │
             └──────────┬──────────┴────────────────────────────┘
                        ▼
                 ┌────────────┐
                 │  API REST  │
                 │  (Backend) │
                 └────────────┘
                        │
                        ▼
              ┌───────────────────┐
              │      MariaDB      │
              └───────────────────┘
```

Selon le réglage **Lecteur vidéo**, le Main Process lance soit ChocoPlayer, soit ffmpeg pour le lecteur intégré (voir [Lecteur vidéo intégré](#-lecteur-vidéo-intégré)).

## 📊 Modèle de données

### Relations principales

```
User (Utilisateurs)
  └── User_Media_List (Listes personnelles)
  └── Stat_User (Statistiques de visionnage)

Library (Bibliothèque contenant le chemin d'un répertoire)
  └── Media_Library (Médiathèque contenant le chemin des fichiers des médias et leurs metadonnées)
      └── Media (Films et Séries)
          ├── Translation_Title (Titres traduits)
          ├── Media_Category (Catégories/Genres)
          ├── Media_Credit (Acteurs/Réalisateurs et autres)
          ├── Media_Poster (Posters multiples)
          ├── Keyword (Mots-clés)
          ├── Similar_Title (Suggestions)
  
  Pour les séries :
  └── Season (Saisons)
      └── Episode (Épisodes)
          └── Stream_Series (Flux vidéo et sous-titres)

License (Licences thématiques - MCU, Disney, etc.)
  ├── License_Media (Médias associés)
  └── License_Selection (Sélections associées)
      └── Selection (Collections thématiques)
          ├── Selection_Media (Médias de la sélection)
          └── Selection_Page (Configuration d'affichage)

News (Actualités page d'accueil)
  └── Media (Média associé)

News_Video_Running (Vidéos tournantes Films/Séries)
  └── Media (Média associé)
```

### Entités clés

- **Media** : Entité centrale (Films et Séries) avec `mediaType` ENUM
- **License** : Regroupe du contenu thématique (ex: Marvel Cinematic Universe)
- **Selection** : Collection ordonnée de médias affichée dans les différentes pages
- **Poster** : Entité réutilisable pour tous les visuels (logos, fonds, affiches)
- **Episode/Season** : Organisation hiérarchique des séries
- **ChocoPlayerModel** : Url vers les flux vidéo et sous-titres + token d'accès (construit par les boutons de lecture, pour les deux lecteurs)
- **PlayerLaunchRequest** : Média à lire dans le lecteur intégré (film ou épisode, URL du flux, progression, série pour le menu des épisodes)
- **PlayerMediaInfo** : Pistes du média (vidéo, audio, sous-titres) et durée, renvoyées par `ffprobe`

### Flux de données pour l'affichage

1. **Page Accueil** :
   - Récupère les `License` actives
   - Pour chaque licence, récupère les `Selection` via `License_Selection` (ordonnées par `orderIndex`)
   - Pour chaque sélection, récupère les `Media` via `Selection_Media`
   - Affiche une `News` en vedette en haut

2. **Page Films** :
   - Même système de sélections que l'accueil
   - Affiche une `News_Video_Running` en haut

3. **Page Séries** :
   - Même système de sélections
   - Affiche une `News_Video_Running` en haut

4. **Page Utilisateur** (Interface multi-onglets) :

   **Onglet Statistiques** :
   - Récupère les `Stat_User` pour l'utilisateur connecté
   - Affiche l'historique de visionnage (films et épisodes)
   - Filtrage par plage de dates personnalisable
   - Affiche l'état de progression : IN PROGRESS ou FINISHED
   - Liaison avec les tables `Media` (pour les films) et `Episode` (pour les séries)

   **Onglet Rapport de Bug** :
   - Formulaire de signalement avec 3 champs requis :
     - **Sujet** : Titre du problème rencontré
     - **Page concernée** : Localisation du bug (Accueil, Films, Séries, etc.)
     - **Description** : Détails du problème
   - Envoi par API REST au backend pour traitement par les admins

   **Onglet Graphiques** :
   - Visualisation interactive avec D3.js de toutes les données de la plateforme :
     - Nombre total de films et séries (`Media` avec `mediaType`)
     - Distribution par catégories (`Category` via `Media_Category`)
     - Répartition par licences (`License` via `License_Media`)
     - Nombre de sélections disponibles (`Selection`)
   - Graphiques en temps réel basés sur les données complètes de la base

   **Onglet Informations Personnelles** :
   - Modification des données utilisateur depuis la table `User` :
     - **Pseudo** : Changement du nom d'utilisateur (avec validation unicité)
     - **Mot de passe** : Mise à jour sécurisée (hashage bcrypt)
     - **Photo de profil** : Sélection depuis `Profil_Photo` ou upload
     - **Date de naissance** : Modification du champ `dateBorn`
     - **Langue** : Modification de la langue du système (français, anglais, japonais)
   - Validation et mise à jour via API REST

   **Onglet Documentation** :
   - Visualisation de la documentation/notice d'utilisation principale de ChocoPlus en format PDF

   **Onglet Administration** (Visible uniquement pour `role = 'ADMIN'`) :
   - Liste complète de tous les utilisateurs de la table `User`
   - Affichage : pseudo, email, rôle actuel, date de création
   - Actions disponibles par utilisateur :
     - **Changer le rôle** : Sélection parmi ADMIN, USER, FAMILY, NOT_ACTIVATE, SUSPENDED
     - **Activer un compte** : Passage de NOT_ACTIVATE à USER/FAMILY
       - Déclenche l'envoi automatique d'un email de confirmation
     - **Suspendre** : Passage en SUSPENDED (blocage de l'accès)
   - Mise à jour en temps réel via API REST avec notification email

## 🌍 Internationalisation (i18n)

ChocoPlus supporte plusieurs langues via **@ngx-translate/core**. La langue peut être changée à tout moment depuis les paramètres du profil utilisateur.

### Langues disponibles

| Drapeau | Langue | Code |
|---------|--------|------|
| 🇫🇷 | Français | `fr` |
| 🇬🇧 | English | `en` |
| 🇯🇵 | 日本語 | `ja` |

### Gestion des traductions

Les fichiers de traduction sont organisés par langue dans le répertoire `public/i18n/` :

```
public/
└── i18n/
    ├── fr.json      # Français
    ├── en.json      # Anglais (langue par défaut)
    └── ja.json      # Japonais
```

Chaque fichier contient l'ensemble des clés de traduction organisées par domaine fonctionnel (`LAUNCH`, `MENU`, `EDITION`, `BUTTON`, etc.). Le fichier `en.json` sert de référence — toute nouvelle clé doit y être ajoutée en premier.

### Fonctionnement

La langue est chargée au démarrage depuis les préférences de l'utilisateur et appliquée globalement via `TranslateService`. En l'absence de préférence enregistrée, l'application utilise l'anglais par défaut.

```typescript
readonly availableLangs: LangOption[] = [
  { code: SupportedLang.fr, label: 'Français', flag: '🇫🇷' },
  { code: SupportedLang.en, label: 'English',  flag: '🇬🇧' },
  { code: SupportedLang.ja, label: '日本語',   flag: '🇯🇵' },
];
```

### Ajouter une nouvelle langue

1. Créer le fichier de traduction `public/i18n/<code>.json` en se basant sur `en.json`
2. Ajouter une entrée dans `availableLangs` avec le code ISO 639-1 correspondant
3. Vérifier que toutes les clés sont bien traduites avant de déployer

> **Note** : Utiliser le code **langue** ISO 639-1 (ex: `ja` pour japonais) et non le code **pays** ISO 3166-1 (ex: `jp`).

## 🔧 Prérequis

### Logiciels requis

- **Node.js** : 22.12 ou supérieur
- **npm** : 9.x ou supérieur
- **.NET SDK** : 9.0 ou supérieur (uniquement pour compiler ChocoPlayer : l'application publiée n'a pas besoin de .NET)
- **ffmpeg et ffprobe** : 6.1 ou supérieur, avec le support https (pour le lecteur intégré, voir [4. Ajouter ffmpeg](#4-ajouter-ffmpeg-lecteur-intégré))
- **Angular** : 18.0 ou supérieur
- **Visual Studio 2022** ou **VS Code** avec extension C#

### Système d'exploitation

- **Windows 10/11** (requis pour ChocoPlayer en .NET Windows Forms)
- Pour lire le H.265 sans conversion, le lecteur intégré a besoin d'un GPU avec décodage H.265 matériel (la plupart des GPU depuis 2016). Sinon, la vidéo est convertie en H.264 par le processeur.

## 📥 Installation

### 1. Cloner le repository

```bash
git clone <repository-url>
cd ChocoPlus
```

### 2. Installer les dépendances Angular/Electron

```bash
npm install
```

### 3. Publier le projet ChocoPlayer (C#)

ChocoPlayer est publié en mode **self-contained** : le runtime .NET 9 est embarqué à côté de l'exécutable, donc la machine qui lance ChocoPlus n'a pas besoin d'installer .NET.

```bash
cd ChocoPlayer
rm -rf ../resources/ChocoPlayer
dotnet publish ChocoPlayer.csproj --configuration Release --runtime win-x64 --self-contained true --output ../resources/ChocoPlayer
cd ..
```

Cela créera l'exécutable (avec le runtime .NET, les DLL et le dossier `libvlc/`) dans : `resources/ChocoPlayer/ChocoPlayer.exe`

Ce dossier est embarqué tel quel dans ChocoPlus : `ChocoPlayer.csproj` ne publie donc que ce qui sert au lecteur.
- `libvlc/win-x64` uniquement (pas de `win-x86`), sans les bibliothèques d'import `.lib`, les scripts Lua ni les plugins VLC inutilisés (sortie de streaming/transcodage, visualisations, murs vidéo, découverte réseau, incrustations OSD)
- les traductions de .NET en français seulement (l'anglais est intégré), et pas de `.pdb`
- `libvlc/win-x64/plugins/plugins.dat` est généré à la fin de la publication : avec ce cache, VLC ne charge que les plugins nécessaires au lieu de toutes ses DLL à chaque lancement (premier démarrage beaucoup plus rapide). S'il manque, ChocoPlayer le recrée à son premier lancement.
- VLC valide ce cache avec la date de modification de chaque plugin, que l'installateur ne conserve pas : l'installateur NSIS le régénère donc sur les fichiers installés (`assets/installer.nsh`, macro `customInstall`). Sans cela, la version installée chargerait toutes les DLL de VLC à chaque lancement.

> Le dossier est vidé avant la publication pour ne pas garder d'anciens fichiers d'un build précédent.
>
> Ne pas activer `PublishTrimmed` (non supporté par WinForms) ni `PublishSingleFile` (LibVLC charge ses plugins depuis le dossier `libvlc/` sur le disque).

Cette commande est à relancer après chaque modification du code C#, car Electron lance l'exécutable de `resources/ChocoPlayer`, en développement comme en production.

### 4. Ajouter ffmpeg (lecteur intégré)

Le lecteur intégré utilise `ffmpeg.exe` et `ffprobe.exe`. Copier ces deux exécutables (Windows x64, ffmpeg 6.1 ou supérieur, avec le support https) dans `resources/ffmpeg/`, par exemple depuis la build « essentials » de [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) (`bin/ffmpeg.exe` et `bin/ffprobe.exe`).

```
resources/ffmpeg/
├── ffmpeg.exe
├── ffprobe.exe
└── README.md
```

- En développement, si le dossier ne contient pas les exécutables, ce sont `ffmpeg` et `ffprobe` installés sur le `PATH` qui sont utilisés.
- Les exécutables ne sont pas versionnés (`.gitignore`), seul `resources/ffmpeg/README.md` l'est.

## ⚙️ Configuration

### Paramètres du serveur

ChocoPlus n'utilise plus de fichier `.env`. Les informations de connexion au serveur se renseignent directement dans l'application et sont stockées de manière sécurisée avec **Keytar**, dans le gestionnaire d'identifiants du système (Gestionnaire d'identifiants Windows, Trousseau macOS, libsecret sous Linux).

#### Renseigner les paramètres

1. Lancez l'application.
2. Sur la page de lancement, cliquez sur l'icône des paramètres serveur (en haut à droite, à côté du bouton de rechargement).
3. Remplissez les trois champs :

| Champ | Clé Keytar | Description | Exemple |
|-------|------------|-------------|---------|
| Url principale du serveur | `MAIN_URL` | URL de base de l'API REST backend | `http://localhost:3000` |
| Nom de domaine sécurisé | `SECURE_DOMAIN` | Nom du header HTTP contenant la clé secrète | `X-API-Secret-Key-Choco-Plus` |
| Clé de dashboard sécurité | `DASHBOARD_KEY` | Clé secrète envoyée dans ce header | Chaîne aléatoire sécurisée |

4. Cliquez sur **Tester** pour vérifier que le serveur répond avec ces valeurs, avant de les enregistrer.
5. Cliquez sur **Enregistrer** : les valeurs sont écrites dans Keytar et l'application se recharge pour les prendre en compte.

> Au premier lancement, aucune valeur n'est enregistrée : l'application ne peut pas joindre l'API tant que ces paramètres ne sont pas renseignés.

#### Fonctionnement

Les valeurs sont enregistrées dans Keytar sous le service `my-app-server`, une entrée par clé (`MAIN_URL`, `SECURE_DOMAIN`, `DASHBOARD_KEY`).

1. **Main Process** (app.js) : au démarrage, lit les trois valeurs dans Keytar avant de créer la fenêtre et les garde en mémoire. Elles sont mises à jour à chaque enregistrement (`secureStore:setKeyTarServer`). Enregistrer un champ vide supprime l'entrée correspondante dans Keytar.
2. **Preload Script** (preload.js) : récupère les valeurs de manière synchrone (`secureStore:getServerSettingsSync`) et les expose via `contextBridge`. Le preload est réexécuté à chaque rechargement de la page, ce qui permet d'appliquer de nouvelles valeurs sans redémarrer Electron.
3. **Angular** (environment.ts) : accède aux valeurs via `window.electron`.

```typescript
// environment.ts
const apiUrl: string = window.electron?.apiUrl || '';
const headerSecret: string = window.electron?.headerSecret || '';
const headerName: string = window.electron?.headerName || '';
```

Les mêmes valeurs sont utilisées par le processus principal pour les téléchargements et transmises à **ChocoPlayer** (`BaseUrl`, `HEADER_NAME`, `HEADER_SECRET`). Le lecteur intégré n'accepte que les URL de flux commençant par `MAIN_URL/stream/`.

#### Sécurité

⚠️ **Important** :
- Les valeurs sont chiffrées par le système d'exploitation et ne sont stockées dans aucun fichier du projet ni de l'application packagée
- Chaque utilisateur renseigne ses propres paramètres pour pointer vers son instance d'API
- Les clés secrètes doivent être différentes pour chaque environnement (dev, staging, production)

### Variables d'environnement

```typescript
export const environment = {
    apiUrl: apiUrl,
    apiUrlAuth: apiUrl + '/auth',
    apiUrlMedia: apiUrl + '/media',
    apiUrlMovie: apiUrl + '/movie',
    apiUrlSeries: apiUrl + '/series',
    apiUrlSelection: apiUrl + '/selection',
    apirUrlLicense: apiUrl + '/license',
    apiUrlStream: apiUrl + '/stream',
    apiUrlUser: apiUrl + '/user',
    apiUrlCategory: apiUrl + '/category',
    apiUrlTmdb: apiUrl + '/tmdb',
    apiUrlSimilarTitle: apiUrl + '/similar-title',
    apiProfilPicture: apiUrl + '/profil-photo',
    apiSupport: apiUrl + '/support',
    apiNews: apiUrl + '/news',
    apiUrlNewsVideoRunning: apiUrl + '/news-video-running',
    apiUrlStatUser: apiUrl + '/stat-user',
    apiUrlDocumentation: apiUrl + '/documentation',
    apiUrlCredit: apiUrl + '/credit',
    apiUrlVersion: apiUrl + '/version',
    apiUrlLibrary: apiUrl + '/library',
    access_token: 'access_token',
    HEADER_SECRET_API: headerSecret,
    HEADER_NAME_FIELD_SECRET_API: headerName
}
```

### Configuration de l'API

L'application nécessite une API REST pour :
- Authentification JWT (login/register/refresh)
- CRUD des médias, licences, sélections ...
- Gestion des utilisateurs
- Récupération des statistiques

## 🚀 Développement

### Lancer l'application en mode développement

```bash
npm run watch

npm run electron:dev
```

Ou en une seule commande :

```bash
npm start
```

### Scripts disponibles

```bash
npm run ng           # CLI Angular
npm start            # Build Angular + Lancer Electron
npm run build        # Build production Angular
npm run watch        # Build Angular en mode watch
npm test             # Tests unitaires
npm run electron:dev # Lancer Electron uniquement
npm run dist         # Créer l'exécutable distributable
```

### Développement du ChocoPlayer

```bash
cd ChocoPlayer
dotnet run
```

Pour que ChocoPlus utilise les modifications, republier ChocoPlayer avec la commande de l'étape [3. Publier le projet ChocoPlayer](#3-publier-le-projet-chocoplayer-c).

## 📦 Build et déploiement

### Préparer le build de production

#### 1. Publier ChocoPlayer

Publier ChocoPlayer avec la commande de l'étape [3. Publier le projet ChocoPlayer](#3-publier-le-projet-chocoplayer-c). Electron Builder inclura automatiquement le dossier `resources/ChocoPlayer` dans l'application packagée via la configuration `extraResources` du `package.json`.

#### 2. Ajouter ffmpeg

Vérifier que `resources/ffmpeg/` contient `ffmpeg.exe` et `ffprobe.exe` (étape [4. Ajouter ffmpeg](#4-ajouter-ffmpeg-lecteur-intégré)). Ils sont copiés dans l'application packagée par `extraResources`. Sans eux, le lecteur intégré ne peut rien lire sur une machine où ffmpeg n'est pas installé.

#### 3. Créer l'exécutable Electron

```bash
npx electron-builder --win
```

L'installateur NSIS sera créé dans `dist/`.

### Configuration electron-builder

Le fichier `package.json` contient la configuration complète :

```json
"build": {
  "appId": "com.choco.plus",
  "productName": "ChocoPlus",
  "files": [
    "dist/choco-plus/**/*",
    "app.js",
    "media-player.js",
    "preload.js",
    "package.json"
  ],
  "extraResources": [
    {
      "from": "resources/ChocoPlayer",
      "to": "ChocoPlayer",
      "filter": ["**/*"]
    },
    {
      "from": "resources/ffmpeg",
      "to": "ffmpeg",
      "filter": ["ffmpeg.exe", "ffprobe.exe"]
    }
  ],
  "win": {
    "icon": "icon.ico",
    "target": "nsis"
  }
}
```

### Chemins d'exécution

| | ChocoPlayer | ffmpeg / ffprobe (lecteur intégré) |
|---|---|---|
| **Développement** | `__dirname/resources/ChocoPlayer/ChocoPlayer.exe` | `__dirname/resources/ffmpeg/ffmpeg.exe`, sinon celui du `PATH` |
| **Production** | `process.resourcesPath/ChocoPlayer/ChocoPlayer.exe` | `process.resourcesPath/ffmpeg/ffmpeg.exe`, sinon celui du `PATH` |

## 📁 Structure du projet

```
ChocoPlus/
├── src/                          # Application Angular
│   ├── app/
│   │   ├── components/          # Composants UI
│   │   ├── services/            # Services (API, Auth, State)
│   │   ├── guards/              # Route Guards
│   │   ├── models/              # Interfaces TypeScript
│   │   └── pages/               # Pages principales
│   │       ├── home/            # Page d'accueil
│   │       ├── movies/          # Page films
│   │       ├── series/          # Page séries
│   │       ├── search/          # Page recherche
│   │       └── edit/            # Page édition (admin)
│   ├── app/main-appli-module/video-playing-module/   # Lecteur intégré
│   │   ├── components/          # Lecteur, menus pistes/épisodes, épisode suivant
│   │   ├── services/
│   │   │   ├── player-engine/   # Moteur MSE, sous-titres (texte, PGS), choix des pistes
│   │   │   ├── next-episode/    # Recherche de l'épisode suivant
│   │   │   ├── player-session/  # Lecteur ouvert, en grand ou en mini-lecteur (place et taille)
│   │   │   └── stream/          # StreamService : lancement, progression
│   │   └── styles/              # Style commun des menus du lecteur
│   └── environments/            # Configuration environnement
│
├── public/                      # Ressources publiques
│   └── i18n/                    # Fichiers de traduction
│       ├── fr.json              # Français (langue par défaut)
│       ├── en.json              # Anglais
│       └── ja.json              # Japonais
│
├── ChocoPlayer/                 # Projet C# .NET 9
│   ├── Forms/                   # WinForms UI
│   ├── Models/                  # Modèles de données
│   ├── Services/                # Logique métier
│   ├── Controls/                # Contrôles personnalisés
│   ├── icons/                   # Icônes du lecteur
│   ├── ChocoPlayer.csproj
│   └── Program.cs
│
├── resources/                   # Ressources pour le build
│   ├── ChocoPlayer/             # ⚠️ Généré par dotnet publish (self-contained)
│   └── ffmpeg/                  # ⚠️ ffmpeg.exe et ffprobe.exe à ajouter (non versionnés)
│
├── dist/                        # Build Angular (généré)
├── node_modules/                # Dépendances Node.js
│
├── app.js                       # Main process Electron
├── media-player.js              # Main process : ffmpeg et protocole chocostream:// du lecteur intégré
├── preload.js                   # Preload script
├── package.json                 # Configuration npm/Electron
├── tsconfig.json                # Configuration TypeScript
├── angular.json                 # Configuration Angular CLI
├── icon.ico                     # Icône de l'application
└── README.md                    # Ce fichier
```

## 🛠️ Technologies utilisées

### Frontend (Electron/Angular)

| Technologie | Version | Usage |
|------------|---------|-------|
| Electron | 45.8.2 | Container desktop multiplateforme |
| Angular | 18.2.0 | Framework frontend |
| Angular CDK | 17.0.0 | Component Dev Kit |
| TypeScript | 5.5.2 | Langage de programmation |
| RxJS | 7.8.0 | Programmation réactive |
| D3.js | 7.9.0 | Visualisation de données |
| @ngx-translate/core | — | Internationalisation (i18n) |

### Backend Integration

| Technologie | Version | Usage |
|------------|---------|-------|
| @auth0/angular-jwt | 5.2.0 | Gestion JWT tokens |
| keytar | 7.9.0 | Stockage sécurisé des credentials |

### Lecteur vidéo intégré

| Technologie | Version | Usage |
|------------|---------|-------|
| ffmpeg / ffprobe | 6.1+ | Analyse des pistes, remux en MP4 fragmenté, conversion audio, extraction des sous-titres |
| Media Source Extensions | Chromium (Electron 45) | Lecture du flux dans la balise `<video>`, décodage H.265 matériel |
| Protocole `chocostream://` | — | Flux ffmpeg servi à l'interface par le Main Process (`protocol.handle`) |

### Lecteur vidéo ChocoPlayer (C#/.NET)

| Technologie | Version | Usage |
|------------|---------|-------|
| .NET | 9.0 | Framework applicatif |
| WinForms | 9.0 | Interface utilisateur native |
| LibVLCSharp | 3.9.5 | Wrapper VLC pour .NET |
| LibVLCSharp.WinForms | 3.9.5 | Intégration WinForms |
| VideoLAN.LibVLC.Windows | 3.0.23 | Bibliothèque VLC native |
| SkiaSharp | 3.119.1 | Graphiques 2D |
| Svg | 3.4.7 | Rendu SVG |

### Build & Dev Tools

| Outil | Usage |
|-------|-------|
| Angular CLI | 18.2.2 | Outils de développement Angular |
| electron-builder | 26.0.12 | Packaging et distribution |
| Jasmine/Karma | 5.x | Tests unitaires |

## 🔐 Sécurité

- **Tokens JWT** : Authentification stateless avec refresh tokens
- **Keytar** : Stockage sécurisé des tokens dans le gestionnaire de credentials du système
- **Context Isolation** : Isolation du contexte Electron pour la sécurité
- **Validation côté serveur** : Toutes les opérations critiques sont validées par l'API

## 📝 Notes importantes

### Communication Electron ↔ ChocoPlayer

Lors du lancement de ChocoPlayer, Electron transmet :
- Position et état de la fenêtre (x, y, maximized, fullscreen)
- Token d'authentification (récupéré via Keytar)
- Informations du média à lire
- Configuration du streaming
- Le chemin du fichier vidéo local (`Url`) si le film ou l'épisode est téléchargé : il est alors lu en priorité
- Pour une série, la liste des épisodes téléchargés (`EpisodesStorage`)

En retour, ChocoPlayer écrit des messages sur sa sortie standard, lus ligne par ligne par Electron :

| Message | Rôle |
|---------|------|
| `LAUNCHING`, `NETWORK_SLOWDOWN`, `STREAMING`, `CLOSED` | État du lecteur, relayé à l'interface (`choco-player-status`) |
| `NEW_EPISODE_ID : <id>` | Passage à un autre épisode dans le lecteur |
| `UPDATE_PROGRESS : MOVIE : <mediaId> : <progress>` | Progression d'un film |
| `UPDATE_PROGRESS : EPISODE : <seriesId> : <seasonId> : <episodeId> : <progress>` | Progression d'un épisode |

La progression est relayée à l'interface (`WatchProgress`, `StateProgress`) et enregistrée dans les métadonnées si le média est téléchargé.

### Gestion des processus

- Une seule instance de ChocoPlus peut être ouverte : une deuxième tentative de lancement remet la fenêtre existante au premier plan
- ChocoPlayer est un processus enfant spawné par Electron, et un seul lecteur tourne à la fois
- Les lancements sont mis en file d'attente : relancer le même média ne fait rien, lancer un autre média ferme d'abord le lecteur en cours
- ChocoPlayer est d'abord fermé proprement (`taskkill` sans `/F`), puis de force après 3 secondes s'il ne s'est pas arrêté
- Le lecteur intégré et ChocoPlayer ne lisent jamais en même temps : démarrer l'un arrête l'autre (voir [Une seule vidéo à la fois](#une-seule-vidéo-à-la-fois))
- Le lecteur intégré lance un `ffprobe` à l'ouverture d'un média, puis un `ffmpeg` par flux (un nouveau à chaque saut hors des données reçues ou changement de piste) ; l'ancien est arrêté dès que l'interface cesse de le lire, et tous le sont en quittant le lecteur
- À la fermeture de la fenêtre, Electron enregistre la progression du lecteur intégré et attend la fin de ChocoPlayer ; à la fermeture de l'app ou lors d'un rechargement, il attend aussi l'annulation des téléchargements et la fin des suppressions en cours

### Streaming vidéo

Les vidéos sont servies via :
- **Chemins locaux** pour les médias téléchargés, lus en priorité par les deux lecteurs
- **Flux du serveur** (`stream/stream-movie/<id>`, `stream/stream-episode/<seasonId>/<episodeId>`, requêtes `Range` par morceaux de 10 Mo), lu par VLC dans ChocoPlayer ou par ffmpeg dans le lecteur intégré
- Support des sous-titres multi-langues : SRT, VTT, ASS et PGS dans le lecteur intégré
- La langue de l'audio et des sous-titres choisis sont sauvegardés pour une meilleure expérience utilisateur

## 🤝 Contribution

Ce projet est Open source.

## 📄 License

Projet Open source - Aucun droit réservé

---

**Développé avec ❤️ et 🍫 par l'équipe ChocoPlus**

*Version 4.0.0 - Novembre 2026*
