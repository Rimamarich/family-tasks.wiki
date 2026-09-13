# Family Tasks — Procédure de release Android

## 1. Objectif

Ce document décrit la procédure officielle pour produire une version Android release de Family Tasks.

L'objectif est simple :

> Une release doit être reproductible et ne doit pas dépendre de la mémoire des commandes utilisées lors de la release précédente.

La procédure est donc principalement automatisée dans :

```text
scripts/release.sh
```

Le script ne touche pas à la base de données : celle-ci est créée **vide** au premier lancement de l'application sur l'appareil, puis peuplée par la **synchronisation ICS** et par la **première configuration**.

---

## 2. Identité de l'application

L'identité Android officielle de Family Tasks est :

```text
fr.tribulle.familytasks
```

Elle doit être identique dans `android/app/build.gradle.kts` pour :

```kotlin
namespace = "fr.tribulle.familytasks"

applicationId = "fr.tribulle.familytasks"
```

Cette identité ne doit pas être modifiée sans décision explicite.

---

## 3. Signature Android

Family Tasks utilise un keystore de release dédié.

- Fichier : `familytasks-upload-keystore.jks`
- Configuration : `android/key.properties`

Ces deux fichiers sont volontairement exclus de Git. Le `.gitignore` doit contenir :

```text
*.jks
android/key.properties
```

Vérification :

```bash
git check-ignore -v familytasks-upload-keystore.jks android/key.properties
```

Les deux fichiers doivent être signalés comme ignorés.

### Sécurité

Le keystore et les mots de passe ne doivent **jamais** être ajoutés au dépôt Git.

Le keystore doit être conservé dans un emplacement de sauvegarde sûr.
Les mots de passe doivent être conservés dans un gestionnaire de mots de passe.

---

## 4. Configuration Gradle

Le Codespace utilisé pour Family Tasks dispose d'environ 8 GiB de RAM, sans swap. C'est une observation conjoncturelle, pas un prérequis figé.

La configuration retenue est :

```properties
org.gradle.jvmargs=-Xmx3g -XX:MaxMetaspaceSize=1g -XX:ReservedCodeCacheSize=512m -XX:+HeapDumpOnOutOfMemoryError
```

Cette limite doit rester **cohérente avec la taille de la machine Codespaces** sur laquelle le build est lancé.

> Le script `release.sh` vérifie la mémoire disponible avant de lancer le build.

---

## 5. Pourquoi ne pas faire systématiquement `flutter clean` ?

`flutter clean` n'est **pas** une étape normale de chaque release. Il supprime les artefacts de compilation et oblige Flutter/Gradle à reconstruire davantage de choses.

La procédure normale est donc simplement :

```bash
bash scripts/release.sh
```

Si un problème de build persistant apparaît et qu'il ressemble à un état de build corrompu, `flutter clean` peut être utilisé **comme opération de dépannage**. Ce n'est pas une étape obligatoire avant chaque release.

---

## 6. Stabilisation de Codespaces

Le projet contient `.devcontainer/` :

- `devcontainer.json` déclare les variables d'environnement, l'extension VSCode recommandée et la commande post-création ;
- `setup.sh` installe Flutter et le SDK Android dans un Codespace neuf.

Cette configuration garantit que **Flutter** et le **SDK Android** (`ANDROID_HOME`) sont disponibles de manière reproductible, sans dépendre des exports manuels d'une session de terminal.

Lorsqu'une modification du devcontainer est poussée dans le dépôt, le Codespace doit être reconstruit : **Codespaces: Rebuild Container**.

Après reconstruction, vérifier :

```bash
flutter --version
flutter doctor
```

---

## 7. Procédure officielle de release

### Étape 1 — ouvrir le Codespace

Ouvrir la branche `V1-chat`, ou la branche de release appropriée.

### Étape 2 — lancer la release

Depuis la racine du projet :

```bash
bash scripts/release.sh
```

Le script vérifie automatiquement :

- Flutter ;
- le SDK Android (`ANDROID_HOME`) ;
- la structure du projet ;
- l'`applicationId` ;
- le `namespace` ;
- `key.properties` ;
- le keystore ;
- la configuration mémoire Gradle ;
- la mémoire disponible ;
- les anciens daemons Gradle ;
- la présence de `database/schema.sql`.

Puis il :

- arrête les daemons Gradle existants ;
- lance `flutter build apk --release` ;
- vérifie que l'APK a bien été produit.

> ⚠️ `release.sh` **ne touche pas à la base de données**. Il n'appelle **ni** `reset-db.sh` (qui n'existe plus), **ni** aucun script de peuplement. La base est créée vide au premier lancement de l'application sur l'appareil.

Un `flutter doctor` séparé n'est plus une étape nécessaire de la procédure : le script vérifie déjà Flutter et le SDK Android avant de lancer quoi que ce soit de coûteux. `flutter doctor` reste utile ponctuellement, en dépannage, si le script échoue de façon inattendue.

---

## 8. APK produit

En cas de succès :

```text
build/app/outputs/flutter-apk/app-release.apk
```

Le script vérifie automatiquement que le fichier existe.

---

## 9. Base de données et premier lancement

La base de données **n'est pas incluse dans l'APK** et **n'est pas régénérée au build**.

À l'installation sur un appareil :

1. la base est créée **vide** au tout premier lancement, à partir de `database/schema.sql` ;
2. une ligne de configuration par défaut est insérée (`parent_pin = '0000'`, `ics_url = ''`) ;
3. l'utilisateur est redirigé vers les **Paramètres** pour configurer la famille (membres, moments, URL ICS, code PIN) ;
4. une fois la configuration activée, la **synchronisation ICS** peuple la base avec les tâches du jour.

> Pour le détail du parcours, voir la page **Premier lancement & configuration**.

### Note sur la sauvegarde Android

Sur l'appareil Android, la **sauvegarde automatique Google** peut restaurer les anciennes données d'une application après réinstallation.

Pour tester avec une base propre, il faut désactiver la sauvegarde Google pour Family Tasks dans les paramètres Android de l'appareil.

---

## 10. Ce qu'il ne faut jamais faire

Ne jamais :

- committer `familytasks-upload-keystore.jks` ;
- committer `android/key.properties` ;
- mettre un mot de passe directement dans `build.gradle.kts` ;
- augmenter `-Xmx` jusqu'à une valeur proche de toute la RAM disponible ;
- modifier `applicationId` sans décision explicite ;
- faire un `flutter clean` systématiquement avant chaque release.

---

## 11. Principe de maintenance

> Une opération que nous devons répéter ne devrait pas dépendre de notre mémoire.

Lorsqu'un problème de release est rencontré et résolu, nous devons nous demander :

- Peut-on empêcher le problème ?
- Peut-on le détecter automatiquement ?
- Peut-on automatiser sa correction ?
- Si ce n'est pas possible, peut-on documenter clairement le diagnostic ?

Le wiki est la mémoire du projet.
Le script est la procédure reproductible.
Le devcontainer est l'environnement reproductible.

---

## 12. Commande à retenir

Pour une release normale :

```bash
bash scripts/release.sh
```

C'est la seule commande de release que nous avons vocation à mémoriser.

---

## Annexe — Retour d'expérience : première release

Cette annexe documente les problèmes rencontrés lors de la **première release** de Family Tasks. Elle sert de référence de diagnostic pour les futures releases.

### Problème 1 — daemon Gradle disparu

**Symptôme :**

```text
Gradle daemon disappeared unexpectedly
```

**Cause :**

Le daemon avait été lancé avec `-Xmx8G` sur une machine de 7,8 GiB RAM, 0 GiB swap. Il pouvait donc consommer une quantité de mémoire trop importante pour l'environnement global.

**Première correction :**

```properties
org.gradle.jvmargs=-Xmx3g -XX:MaxMetaspaceSize=1g -XX:ReservedCodeCacheSize=512m -XX:+HeapDumpOnOutOfMemoryError
```

Cette configuration a bien été prise en compte par le daemon suivant (confirmé dans son log : `memory: 3 GiB`). Malgré cela, la tentative suivante a de nouveau échoué avec exactement le même message — cette fois en quelques secondes au lieu de plusieurs minutes, signe qu'il ne s'agissait plus du même problème, mais probablement d'un daemon resté actif depuis la tentative précédente et occupant déjà de la mémoire.

**Deuxième correction :**

```bash
cd android
./gradlew --stop
cd ..
flutter clean
```

**Leçon retenue :** une limite mémoire correcte ne suffit pas à elle seule. D'anciens daemons Gradle peuvent rester actifs plusieurs heures et continuer à consommer de la mémoire. C'est pourquoi `scripts/release.sh` arrête systématiquement les daemons existants avant chaque build, sans supposer qu'aucun n'est resté actif.

### Problème 2 — Flutter introuvable

**Symptôme :**

```text
bash: flutter: command not found
```

**Cause :**

Le problème était différent du problème Gradle. Le SDK Flutter était toujours présent (`/home/codespace/flutter/bin/flutter`), mais son emplacement n'était plus dans le `PATH`.

**Correction temporaire :**

```bash
export PATH="/home/codespace/flutter/bin:$PATH"
export ANDROID_HOME="/home/codespace/android-sdk"
export ANDROID_SDK_ROOT="/home/codespace/android-sdk"
```

**Leçon :** ces deux problèmes doivent rester distincts dans le diagnostic.

### Deux pannes distinctes

| Symptôme | Cause probable |
|---|---|
| `Gradle daemon disappeared` | mémoire / processus Gradle résiduel |
| `flutter: command not found` | `PATH` / environnement Flutter et Android absent |

Elles ne doivent pas être considérées comme une seule panne.

### Ce que nous apprend cette première release

1. **L'environnement de build fait partie du projet.** Le code seul ne suffit pas. Flutter, Android SDK, Java, Gradle, `PATH` et mémoire disponible influencent directement la capacité à produire une release. C'est pourquoi la configuration Codespaces est versionnée dans Git.

2. **Les secrets doivent rester hors du dépôt.** Le keystore et `key.properties` sont ignorés par Git mais doivent être sauvegardés ailleurs. Le dépôt contient uniquement la configuration nécessaire pour les utiliser.

3. **Une procédure manuelle est fragile.** Nous avons découvert plusieurs problèmes simplement parce que l'environnement avait changé. La solution n'est pas de mémoriser davantage de commandes, mais d'automatiser les vérifications — le rôle de `scripts/release.sh`.

4. **Un échec doit être diagnostiquable.** Les messages « daemon disappeared » et « flutter not found » doivent conduire à deux diagnostics différents. Le script vérifie donc les préconditions avant de lancer un build lourd.

5. **La base de test n'est plus régénérée au build.** La base est créée **vide** au premier lancement de l'application sur l'appareil, puis peuplée par la synchronisation ICS et par la configuration initiale. Il n'y a donc plus de mécanisme de régénération à prévoir dans la procédure de release.