# Journal des versions - morfSystem

Le format s'inspire de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/)
et du [versionnage sémantique](https://semver.org/lang/fr/).

morfSystem est un dépôt de **documentation** : ses versions décrivent l'évolution
de la doc de référence, pas d'un logiciel.

## [1.10.0] - 2026-12-24

### Added

- morfIoT (service) and morfDesktop (application) in `docs/ECOSYSTEM.md`; the `morfiot/1`
  contract and the preferred-port rule in `docs/CONTRACTS.md`; in `docs/NON-GOALS.md`, morfIoT
  communicates with devices and automates nothing.

## [1.9.8] - 2026-12-18

### Removed

- GatewayLab (archived, replaced by LanAtlas) removed from the docs and examples.

## [1.9.7] - 2026-11-29

### Changed

- `docs/TESTER-MISE-A-JOUR-LOCALE.md`: mentions the `clone_targets` list of morfUpdate 0.11.0 (update of morfTools and morfPackages from morfMonitor).

## [1.9.6] - 2026-11-27

### Changed

- `docs/CONTRAT-BIBLIOTHEQUE-PHOTO.md`: `rejected` joins `edited` as an exception to the per-field priority ("one provider is enough"), and Lightcraft's `reject` flag is read (morfPhoto 0.24.0).

## [1.9.5] - 2026-11-27

### Changed

- `docs/CONTRAT-BIBLIOTHEQUE-PHOTO.md`: the `picked` field and filter (Lightcraft's "pick" flag, compatible addition) and the `lightcraft` provider, delivered by morfPhoto 0.23.0, with what it reads (`lc:flag` `pick` and `none`) and what it leaves unknown (other values, `lc:settings`).

## [1.9.4] - 2026-11-27

### Changed

- `docs/CONTRAT-BIBLIOTHEQUE-PHOTO.md`: the `dxo` provider is marked as delivered by morfPhoto 0.22.0, with what it reads (rating, keywords, position, copyright) and what it leaves unknown (edited, virtual copies).

## [1.9.3] - 2026-11-27

### Changed

- `docs/CONTRAT-BIBLIOTHEQUE-PHOTO.md`: `with` of the analysis export is a comma separated list and the `gps` option (latitude, longitude, provenance; file first, sidecar as a fallback) is documented as delivered by morfPhoto 0.21.0.

## [1.9.2] - 2026-11-27

### Changed

- `docs/CONTRAT-BIBLIOTHEQUE-PHOTO.md`: cursor pagination and `ETag`/`304` are marked as delivered by morfPhoto 0.20.0; only the proprietary providers remain to do.

## [1.9.1] - 2026-11-27

### Changed

- `docs/CONTRAT-BIBLIOTHEQUE-PHOTO.md`: status updated now that morfPhoto 0.19.0 implements the contract (providers `darktable` and `xmp`, embedded XMP, routes, filters, facets, `with=library`). Cursor pagination, `ETag`/`304` and the proprietary providers are listed as still to do. Keyword facets are decided as a flat list of full paths.

## [1.9.0] - 2026-11-27

### Added

- `docs/CONTRAT-BIBLIOTHEQUE-PHOTO.md`: the `morfphoto-library/1` contract (proposed, not implemented). It defines the photo library layer next to the EXIF index: the authority rule (the image file owns the shot, sidecars own the processing), a common model with versions and unknown values kept as `null`, a provider interface for the sidecars of several programs (darktable, generic XMP, RawTherapee, DxO, Capture One), per-field resolution by priority, the read-only routes under `/api/v1/library`, the filters, the `with=library` option of the analysis export and the `photo_library` capability. Linked from `CONTRACTS.md`.

## [1.8.2] - 2026-11-18

### Changed

- `docs/VALIDATION-REELLE-MORFSYSTEM.md`: note on the move of the Windows C++ toolchain to MSYS2 UCRT64 and on the three failures caused by mixing environments.

## [1.8.1] - 2026-10-15

### Changed

- CONTRAT-ACTIVITE.md: lists the services that declare `activity/1` today and the
  `IMetricsProvider::activity()` hook of morfBeacon 0.8.0 for beacon-based apps.

## [1.8.0] - 2026-09-29

### Changed

- **"Qui connaît la mesure la normalise" becomes the ninth principle** (it was a
  corollary of the eighth). Principles 9 to 12 are renumbered 10 to 13.

## [1.7.0] - 2026-09-29

### Added

- **Corollary to the eighth principle: whoever knows the measurement normalises
  it.** The component that knows the physical reality of a measurement publishes it
  normalised; analysis components consume it and never rebuild that knowledge nor
  keep a local fallback correction. Founding case: MeteoHub publishes sea-level
  pressure with each sensor's altitude; morfAnalytics holds no altitude anymore.

## [1.6.2] - 2026-09-27

### Fixed

- **`docs/TESTER-MISE-A-JOUR-LOCALE.md` used a removed script.** It deployed the
  shared `morfsystem.json` with morfMonitor's `deploy-config.sh --shared`; that file
  now belongs to morfTools `config.py shared` (`merge` / `apply`) alone. The same
  page said the agent could not update itself: it can since morfUpdate 0.8.0, on
  explicit opt-in (`"self": true`).

### Changed

- Em dashes replaced by `-` in the project's own files.

## [1.6.1] - 2026-09-09

### Added

- **LanAtlas** documented in `docs/ECOSYSTEM.md`: added to the applications node
  of the map and given its own section. It maps the local network (Livebox, Deco
  mesh, clients) and controls the connected devices that allow it (a Tuya LED
  strip today). Described as an autonomous desktop application, not a parc
  service: it runs standalone without any morfSystem component, may consume the
  parc bricks (morfBeacon, morfUpdate, morfTools) when present, announces itself
  over morfBeacon (`/status` on app port 8883, non-supervised), and its absence
  is never a fault.

## [1.6.0] - 2026-09-05

### Milestone - morfSystem ecosystem validated in real conditions

Not a software release: an ecosystem milestone. The morfSystem ecosystem is now
operational end to end in real conditions, recorded in
[`docs/VALIDATION-REELLE-MORFSYSTEM.md`](docs/VALIDATION-REELLE-MORFSYSTEM.md) and
surfaced as a status panel on the README.

- Packages operational on Windows x64, Linux x64 and Linux ARM64.
- ARM64 packages cross-compiled from WSL and deployed on a Raspberry Pi.
- Service supervision and restart validated (incl. the morfMonitor 0.16.2 stability
  fix verified on `pi4dev`).
- PhotoHub / morfPhoto operational: discovery, incremental indexing, folder preview,
  sorting and the qualification screen.
- Per-source read-only / read-write photo sources: morfPhoto declares a source
  `writable`, propagates it to the privileged mount helper, requests an `rw` mount,
  detects and remounts a source stuck in the wrong mode, and persists that mode -
  then writes only the `.morfphoto.json` sidecar, never the photos.
- Photo qualification validated: `.morfphoto.json` written on a read/write SMB mount,
  confirmed by a real create/delete test after reboot.
- Full chain development -> packaging -> installation -> operation validated.

Note: the manual `ro` -> `rw` `/etc/fstab` change on `pi4fred` was a **migration** of a
pre-existing install (configured before writable sources existed), not an installation
step. A fresh install is generated directly with the `writable` model and needs no manual
`fstab` edit. "Operational" is not "finished": the project keeps evolving; its foundation
is now mature enough to be used and tested for real.

## [1.5.2] - 2026-09-03

### Added

- A `.gitignore` (the repo had none) ignoring `.vscode/`, `.vs/`,
  `*.code-workspace` and common editor/system cruft. An editor-created `.vscode/`
  was otherwise untracked and made the working tree dirty, which blocked the
  release chain's clean-tree preflight.

## [1.5.1] - 2026-09-03

### Fixed

- Add the parc-standard `.gitattributes` (`* text=auto`, shell scripts LF, Windows
  scripts CRLF, binaries left untouched). Without it, a working tree checked out
  with CRLF by Git for Windows showed as dirty under WSL git (`core.autocrlf=false`),
  which made the release chain's dirty-tree check refuse the repo. With `text=auto`,
  line endings are normalised consistently in every environment.

## [1.5.0] - 2026-08-24

### Ajouté

- **`docs/CONTRAT-ACTIVITE.md`** : nouveau contrat générique `activity/1`. Un
  service déclare **ce qu'il est en train de faire** (indexation, compilation,
  collecte...) via un champ optionnel `activity` dans `/status` - jamais dans le
  heartbeat beacon. morfMonitor le lit en temps réel (« Activités en cours ») ;
  morfAnalytics l'historise à la fin, sur déclaration du service propriétaire
  (`POST /api/monitor/activity`). Contrat référencé depuis `CONTRACTS.md`.

## [1.4.15] - 2026-08-23

### Ajouté

- `docs/VALIDATION-REELLE-MORFSYSTEM.md` : section « Primo-installation complète
  depuis zéro (pi4dev, 23 août 2026) ». Consigne la reconstruction du parc entier
  depuis un dépôt nu (clone morfTools -> `dev clone` -> `install --all`, 9 services
  buildés et démarrés), les mécanismes confirmés (priorité de déploiement,
  résolution des dépendances système, prérequis de compilation) et les quatre
  défauts révélés puis corrigés (verbe `config` de morfDashboard, morfUpdate dans
  `beacon_apps`, message d'échec SMB, cache bytecode root dans l'arbre source).

## [1.4.14] - 2026-08-23

### Modifié

- Notice PHOTOS : `postinst` pose 750 sur le dossier du helper ; PhotoHub
  vérifie `GET /api/v1/sources/ready` avant l'envoi.

## [1.4.13] - 2026-08-23

### Modifié

- Notice TESTER : installer morfUpdate 0.4.5 **avant** morfMonitor 0.14.4
  (`apt`, pas le bouton). Déployer `morfsystem.json` après le paquet Monitor.

## [1.4.12] - 2026-08-22

### Modifié

- Notice TESTER-MISE-A-JOUR-LOCALE.md : `dpkg failed` alors que `sudo dpkg` réussit
  = helper setuid sans UID réel root (morfUpdate 0.4.4).

## [1.4.11] - 2026-08-22

### Modifié

- Notice TESTER-MISE-A-JOUR-LOCALE.md : tous les services du parc depuis morfMonitor, chaîne complète et tableau des blocages (`targets` à une entrée, libellé vs dépôt, helper, healthz).

## [1.4.10] - 2026-08-22

### Modifié

- Notice PHOTOS-SOURCES-RESEAU.md : topologie PhotoHub Windows × morfPhoto sur Pi validée (ASUS-DEV et PC-FRED), authentification Microsoft (nom Windows + mot de passe Microsoft, pas l'e-mail), tableau des erreurs SMB (`ACCOUNT_LOCKED_OUT`, fstab/setuid, progression fichiers).

## [1.4.9] - 2026-08-22

### Modifié

- Notice PHOTOS-SOURCES-RESEAU.md : une source SMB = un hostname = un montage
  `/mnt/photos_<slug>` = un fichier `smb-photos-<slug>.cred` = une racine,
  validation CIFS réelle avant fstab et JSON, pas de migration destructive des
  anciennes racines.

## [1.4.8] - 2026-08-21

### Ajouté

- Notice PHOTOS-SOURCES-RESEAU.md : sources morfPhoto poussées depuis PhotoHub, helper privilégié, posture LAN de confiance, trois topologies.

## [1.4.7] - 2026-08-21

### Ajouté

- Journal de [validation réelle](docs/VALIDATION-REELLE-MORFSYSTEM.md) : ce que le
  parc a réellement compilé, installé, découvert et confronté (plusieurs
  machines, PhotoHub croisé, GitHub, systemd). Relié depuis les README, la FAQ,
  l'architecture, l'écosystème et la feuille de route.

## [1.4.6] - 2026-08-21

### Modifié

- SiteWatch est la source de vérité des métriques GitHub (collecte immédiate et
  consolidation). morfCollector archive et rattrape. morfAnalytics n'analyse
  que cette vérité publiée.

## [1.4.5] - 2026-08-20

### Ajouté

- Les métriques d'audience des dépôts GitHub publics appartiennent à SiteWatch,
  pas à ComponentHub. morfCollector archive le brut (`github-traffic`) ;
  morfAnalytics GitHub en construit la mémoire. Documenté dans l'écosystème et
  la feuille de route.

## [1.4.4] - 2026-08-20

### Corrigé

- La notice de test de mise à jour locale décrit désormais le modèle LAN de
  confiance réellement livré : pas de jeton local ou GitHub pour les releases
  publiques, nettoyage des anciens fichiers de test et procédure fiable pour
  une installation depuis les sources.

## [1.4.3] - 2026-08-20

### Corrigé

- **Compte de service détecté au lieu d'être supposé.** Le guide de mise à jour
  locale récupère désormais l'identité réellement utilisée par l'unité
  `morfmonitor` avant de créer la copie du jeton. Il rétablit aussi les droits de
  lecture du fichier de configuration après `sudoedit`. Cela évite de bloquer le
  redémarrage lorsque l'installation utilise un compte différent de
  `morfmonitor`.

## [1.4.2] - 2026-08-20

### Ajouté

- **Guide complet de mise à jour locale.**
  [`docs/TESTER-MISE-A-JOUR-LOCALE.md`](docs/TESTER-MISE-A-JOUR-LOCALE.md)
  accompagne un débutant, depuis les paquets nécessaires jusqu'au premier clic
  dans morfMonitor : création du jeton GitHub limité, configuration réellement
  lue, permissions de chaque secret, cible explicitement autorisée, contrôles et
  diagnostic. Le périmètre local et les limites actuelles y sont explicités.

### Corrigé

- **Chemin de configuration unifié dans l'architecture.**
  `ARCHITECTURE.md` ne décrit plus l'ancien `/etc/<service>` : la configuration
  Linux est sous `/etc/morfsystem/<service>`, conformément à
  `FILESYSTEM.md` et aux paquets installés.

## [1.4.1] - 2026-08-19

### Modifié

- **Chemin d'installation rendu visible depuis le point d'entrée.** Le guide
  pratique (cloner, compiler, installer) existait mais n'était atteignable depuis
  aucune porte d'entrée de l'écosystème. `GETTING-STARTED.md` gagne une section
  « Je souhaite installer ou compiler morfSystem » qui pointe vers le guide de
  démarrage de morfTools, et le README (Discover / Découvrir) une entrée « Install
  & build / Installer & compiler ». Un débutant n'est plus laissé dans le
  conceptuel sans commande concrète.

## [1.4.0] - 2026-08-18

### Ajouté

- **Validation multi-plateforme du modèle « application cliente »** dans
  [`docs/ECOSYSTEM.md`](docs/ECOSYSTEM.md) (section PhotoHub). Le même PhotoHub
  tourne sous Windows et Linux x64, découvre morfPhoto par morfBeacon et retrouve
  l'état/config construit ailleurs (photothèque, dossiers, racines, index) : le
  client est sans état, rien à synchroniser entre deux exemplaires. Formalise
  aussi la distinction **application (non supervisée, vue mais non pilotée) vs
  service administrable** (ni `deploy`/`purge`/unité pour une application) et
  relie au septième principe (observer plutôt que contrôler).

## [1.3.1] - 2026-08-17

### Modifié

- **Doctrine d'effacement complétée** dans
  [`docs/FILESYSTEM.md`](docs/FILESYSTEM.md), au fil de l'implémentation : un
  emplacement configurable est **lu dans la configuration du service**, jamais
  deviné (sinon un effacement raterait une donnée déplacée) ; un effacement réel
  est **refusé tant que le service tourne** (éviter la corruption d'une donnée en
  cours d'écriture), sauf forçage explicite.

## [1.3.0] - 2026-08-17

### Ajouté

- **Doctrine d'effacement des données** dans
  [`docs/FILESYSTEM.md`](docs/FILESYSTEM.md) : le projet déclare les catégories
  qu'il sait effacer (identifiants libres, label, caractère destructif),
  l'orchestration se contente de transmettre l'intention. Prolonge la distinction
  `data` / `cache`, distingue effacement et désinstallation, et impose la
  simulation avant exécution. Le contrat technique vit dans morfDeploy.

## [1.2.1] - 2026-08-14

### Ajouté

- Complète l'intégration des trois nouveaux composants au parcours d'accueil
  [`docs/GETTING-STARTED.md`](docs/GETTING-STARTED.md) : morfPhoto (services),
  PhotoHub (applications), morfDeploy (outils).

## [1.2.0] - 2026-08-14

### Ajouté

- **Intégration des trois nouveaux composants dans la doc globale** :
  - **morfPhoto** (service métier) : indexation permanente de la photothèque,
    source de vérité des métadonnées photo ;
  - **PhotoHub** (application) : client de bureau de morfPhoto ;
  - **morfDeploy** (outils) : cœur de déploiement partagé, vendoré dans chaque
    service.
- Ajoutés au catalogue [`docs/ECOSYSTEM.md`](docs/ECOSYSTEM.md) (familles +
  diagramme des familles) et au registre des ports de
  [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) (morfPhoto `8793`, avec
  morfCollector `8792` complété au passage).

## [1.1.0] - 2026-07-28

### Modifié

- **Configuration regroupée sous `/etc/morfsystem/<service>`.** Tout le parc
  partage désormais un point d'entrée UNIQUE dans `/etc` (`/etc/morfsystem/`),
  qui contient le fichier partagé `morfsystem.json` et un sous-dossier par
  service, au lieu d'un `/etc/<service>` par service à la racine de `/etc`. Sous
  Windows : `%ProgramData%\morfsystem\<service>`. Les données restent sous
  `/opt/<service>`. L'ancien `/etc/<service>` est adopté à l'installation
  (`migrate_from`).


## [1.0.0] - 2026-07-27

### Ajouté

- **Documentation de référence complète de l'écosystème.** Parcours cohérent du
  *pourquoi* au *comment* : bien démarrer, philosophie, architecture (carte de
  l'écosystème, découverte, contrats, déploiement, exemple de bout en bout),
  principes d'architecture, contrats (avec un exemple concret morfBeacon),
  décisions de conception, cadre de décision, règles de développement, gestion des
  données locales, gouvernance, cycle de vie des projets, écosystème, glossaire.
- **Participer** : guide de contribution avec la section « Les interdits », et la
  checklist de création d'un projet.
- **Référence** : FAQ, feuille de route, « Ce que morfSystem n'est pas ».
- Convention de nommage des fichiers de doc en `MAJUSCULE.md`.
