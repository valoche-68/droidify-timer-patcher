# Droid-ify — patch « minuteries de mises à jour »

Dépôt **patcher** (façon Morphe) : il ne contient pas le code de Droid-ify, seulement un patch unifié appliqué automatiquement sur **chaque nouvelle version stable officielle** de [Droid-ify](https://github.com/Droid-ify/client), puis testé, compilé, signé et publié dans les [Releases](../../releases).

## Ce que le patch ajoute

Dans **Paramètres** de l'application :

| Réglage | Choix |
|---|---|
| **Intervalle de recherche des mises à jour** (synchro des dépôts) | heures + minutes, entre 15 min et 999 h 59 |
| **Installation automatique** | Désactivée · Juste après chaque recherche · Minuterie séparée |
| ↳ en mode *Minuterie séparée* | intervalle (h + min, 15 min – 999 h 59) · réseau (Wi-Fi / réseau non facturé ou tout réseau) · seulement en charge · seulement si l'appareil est inactif |

### Spécificités Droid-ify

- Dans la version officielle, la recherche des mises à jour est figée à **12 h** (`SyncService.Job`) et l'installation automatique est un simple interrupteur qui installe **toujours juste après la recherche**.
- Le patch rend l'intervalle de recherche réglable (défaut : 12 h) et remplace l'interrupteur par un choix de mode (**Désactivée** · **Juste après chaque recherche** · **Selon sa propre minuterie** via un worker périodique `AutoUpdateWorker`, défaut : 24 h, réseau non facturé, sans exigence de charge ni d'inactivité, batterie non faible toujours requise).
- En mode *Minuterie séparée*, la première exécution attend l'intervalle choisi afin de laisser le temps d'ajuster les conditions. Les contraintes sont vérifiées avant chaque soumission ; un téléchargement déjà accepté par `DownloadService` peut se terminer même si les conditions évoluent ensuite.
- Les anciens réglages / sauvegardes avec `autoUpdate = true` (sans `autoUpdateMode`) migrent automatiquement vers « Juste après chaque recherche », tandis qu'un mode explicitement réglé sur « Désactivée » est toujours respecté.
- Textes ajoutés en anglais et en français dans des fichiers dédiés `strings_timer.xml` (les autres langues affichent l'anglais pour les nouveaux réglages).

> [!NOTE]
> Android planifie ces tâches de façon **approximative** (WorkManager / JobScheduler) : minimum 15 min, et l'exécution peut être retardée par le mode Doze, l'économiseur de batterie ou des conditions non remplies (réseau, charge, inactivité…).

L'application est installée sous un **nom de paquet distinct** (`com.looker.droidify.timer`) : elle cohabite avec la version officielle. Le nom affiché reste « Droid-ify ».

> [!IMPORTANT]
> Sur Android 12+, les mises à jour silencieuses avec l'installateur standard (`SessionInstaller`) dépendent du niveau de SDK ciblé par l'APK, de l'installateur d'origine et de la propriété des mises à jour. Les apps installées par la version officielle peuvent demander une confirmation une première fois (sauf installateur Root / Shizuku).

## Fonctionnement automatique (GitHub Actions)

- **Tous les jours à 10h01 (heure de Paris, `timezone: Europe/Paris`)** : le job `check` (lecture seule) vérifie la dernière release stable officielle `Droid-ify/client`. Rien de nouveau → arrêt en quelques secondes. *(GitHub Actions peut toutefois décaler l'horaire réel en cas de charge.)*
- **Pipeline sécurisé en 3 jobs séparés** :
  1. `check` (`contents: read`) : sélection de la version stable, contrôle anti-régression et détection d'une éventuelle réconciliation de `state.json`.
  2. `build-test` (`contents: read`, sans secrets) : clone du tag officiel → `scripts/apply_patch.sh` (avec récupération du tag de base de `patch-base.json` pour `git apply --3way`) → tests unitaires → build release non signé → vérification de monotonie du `versionCode`.
  3. `sign-and-publish` (`contents: write`, runner isolé) : alignement 16 Ko (`zipalign -P 16`), signature et contrôle strict du certificat + métadonnées `aapt2` (`scripts/sign_apk.sh`) → création d'un brouillon de release + vérification des 2 fichiers (`APK` + `SHA256SUMS.txt`) → publication → mise à jour de `state.json` (récupérable automatiquement si le push échoue).
- Un workflow dédié `validate-patch.yml` valide automatiquement chaque modification de `patches/**` ou `scripts/**` sans signature ni publication.
- **Nommage** : `Droid-ify <version officielle> - patch v<version du patch>` (ex. `Droid-ify v0.7.9 - patch v0.2.0`).
- **Version du patch** : `+0.1.0` à chaque nouvelle version officielle, `+0.0.1` pour une reconstruction de la même version.
- **versionCode** = versionCode officiel × 100 + index de reconstruction → toujours croissant (mises à jour acceptées par Android/Obtainium).

### Déclenchement manuel

**Actions → Auto-Patch & Build → Run workflow** :
- `upstream_tag` : vide = dernière stable, ou un tag stable `vX.Y.Z` précis ;
- `bump_type` : `auto` / `minor` / `patch` ;
- `force_build` : reconstruire une version déjà publiée (ex. après correction du patch).

## Secrets requis

| Secret | Description |
|---|---|
| `KEY_JKS` | keystore PKCS12 encodé en base64 (une ligne) |
| `ALIAS` | alias de la clé |
| `ANDROID_KEY_PASSWORD` | mot de passe de la clé |
| `ANDROID_STORE_PASSWORD` | mot de passe du keystore |

Empreinte SHA-256 du certificat attendu : `6a06af7388b2dfae619c129b72dde7f005a6b8794384eed716d124a952dfe15a`.

## Mettre à jour le patch

```bash
git clone --depth 1 --branch <tag> https://github.com/Droid-ify/client.git work
bash scripts/apply_patch.sh work      # ou résoudre les conflits à la main
# … modifier / corriger dans work/, compiler, tester …
bash scripts/regen_patch.sh work      # régénère et vérifie patches/droidify-timer.patch sans toucher votre index Git
```
Puis mettre à jour `patch-base.json`, committer et relancer le workflow avec `force_build`.
