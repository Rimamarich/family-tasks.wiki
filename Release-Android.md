# Family Tasks — Procédure de release Android

## 1. Objectif

Ce document décrit la procédure officielle pour produire une version Android release de Family Tasks.

L'objectif est simple :

> Une release doit être reproductible et ne doit pas dépendre de la mémoire des commandes utilisées lors de la release précédente.

La procédure est donc principalement automatisée dans :

`scripts/release.sh`

Le script régénère également la base de données de test avant chaque build, afin que l'APK contienne toujours les tâches à la date du jour.

---

## 2. Identité de l'application

L'identité Android officielle de Family Tasks est :

`fr.tribulle.familytasks`

Elle doit être identique dans `android/app/build.gradle.kts` pour :

- `namespace = "fr.tribulle.familytasks"`
- `applicationId = "fr.tribulle.familytasks"`

Cette identité ne doit pas être modifiée sans décision explicite.

---

## 3. Signature Android

Family Tasks utilise un keystore de release dédié.

Fichier : `familytasks-upload-keystore.jks`
Configuration : `android/key.properties`

Ces deux fichiers sont volontairement exclus de Git. Le `.gitignore` doit contenir :

```

*.jks
android/key.properties
```

Vérification :

```
git check-ignore -v familytasks-upload-keystore.jks android/key.properties
```

Les deux fichiers doivent être signalés comme ignorés.

**Sécurité**

Le keystore et les mots de passe ne doivent jamais être ajoutés au dépôt Git. Le keystore doit être conservé dans un emplacement de sauvegarde sûr. Les mots de passe doivent être conservés dans un gestionnaire de mots de passe.

---

## 4. Configuration Gradle

Le Codespace utilisé pour Family Tasks dispose d'environ 8 GiB de RAM.

Lors de la première release, Gradle avait automatiquement démarré avec `-Xmx8G`, alors que la machine disposait seulement d'environ 7,8 GiB, sans swap. Le daemon Gradle a alors disparu brutalement pendant le build.

La configuration retenue est donc :

```
org.gradle.jvmargs=-Xmx3g -XX:MaxMetaspaceSize=1g -XX:ReservedCodeCacheSize=512m -XX:+HeapDumpOnOutOfMemoryError
```

Cette limite doit rester cohérente avec la taille de la machine Codespaces.

---

## 5. Pourquoi ne pas faire systématiquement "flutter clean" ?

`flutter clean` n'est pas une étape normale de chaque release. Il supprime les artefacts de compilation et oblige Flutter/Gradle à reconstruire davantage de choses.

La procédure normale est donc simplement `bash scripts/release.sh`.

Si un problème de build persistant apparaît et qu'il ressemble à un état de build corrompu, `flutter clean` peut être utilisé comme opération de dépannage. Ce n'est pas une étape obligatoire avant chaque release.

---

## 6. Le problème rencontré lors de la première release

### Problème 1 — daemon Gradle disparu

Première tentative :

```
Gradle daemon disappeared unexpectedly
```

Le daemon avait été lancé avec `-Xmx8G` sur une machine de 7,8 GiB RAM, 0 GiB swap. Il pouvait donc consommer une quantité de mémoire trop importante pour l'environnement global.

**Première correction** :

```
org.gradle.jvmargs=-Xmx3g -XX:MaxMetaspaceSize=1g -XX:ReservedCodeCacheSize=512m -XX:+HeapDumpOnOutOfMemoryError
```

Cette configuration a bien été prise en compte par le daemon suivant (confirmé dans son log : `memory: 3 GiB`). Malgré cela, la tentative suivante a de nouveau échoué avec exactement le même message — cette fois en quelques secondes au lieu de plusieurs minutes, signe qu'il ne s'agissait plus du même problème, mais probablement d'un daemon resté actif depuis la tentative précédente et occupant déjà de la mémoire.

**Deuxième correction** :

```
cd android
./gradlew --stop
cd ..
flutter clean
```

**Leçon retenue** : une limite mémoire correcte ne suffit pas à elle seule. D'anciens daemons Gradle peuvent rester actifs plusieurs heures et continuer à consommer de la mémoire. C'est pourquoi `scripts/release.sh` arrête systématiquement les daemons existants avant chaque build, sans supposer qu'aucun n'est resté actif.

### Problème 2 — Flutter introuvable

Après une manipulation de l'environnement Codespaces :

```
bash: flutter: command not found
```

Le problème était différent du problème Gradle. Le SDK Flutter était toujours présent (`/home/codespace/flutter/bin/flutter`), mais son emplacement n'était plus dans le PATH.

Correction temporaire :

```
export PATH="/home/codespace/flutter/bin:$PATH"
export ANDROID_HOME="/home/codespace/android-sdk"
export ANDROID_SDK_ROOT="/home/codespace/android-sdk"
```

**Leçon** : ces deux problèmes doivent rester distincts dans le diagnostic.

| Symptôme | Cause probable |
|---|---|
| "Gradle daemon disappeared" | mémoire / processus Gradle résiduel |
| "flutter: command not found" | PATH / environnement Flutter et Android absent |

Ils ne doivent pas être considérés comme une seule panne.

---

## 7. Stabilisation de Codespaces

Le projet contient `.devcontainer/devcontainer.json`.

Cette configuration conserve l'environnement Linux par défaut de GitHub Codespaces et garantit que Flutter 3.44.9 **et** le SDK Android (`ANDROID_HOME`) sont disponibles de manière reproductible, sans dépendre des exports manuels d'une session de terminal.

Lorsqu'une modification du devcontainer est poussée dans le dépôt, le Codespace doit être reconstruit : `Codespaces: Rebuild Container`.

Après reconstruction, vérifier :

```
flutter --version
flutter doctor
```

---

## 8. Procédure officielle de release

### Étape 1 — ouvrir le Codespace

Ouvrir la branche `V1-chat`, ou la branche de release appropriée.

### Étape 2 — lancer la release

Depuis la racine du projet :

```
bash scripts/release.sh
```

Le script vérifie automatiquement :

- Flutter ;
- le SDK Android (`ANDROID_HOME`) ;
- la structure du projet ;
- `applicationId` ;
- `namespace` ;
- `key.properties` ;
- le keystore ;
- la configuration mémoire Gradle ;
- la mémoire disponible ;
- les anciens daemons Gradle.

Puis il :

1. Régénère la base de données de test à la date du jour (via `scripts/reset-db.sh`) ;
2. Vérifie que la base contient bien des tâches ;
3. Copie la base dans `assets/family-tasks.db` ;
4. Lance `flutter build apk --release`.

Un `flutter doctor` séparé n'est plus une étape nécessaire de la procédure : le script vérifie déjà Flutter et le SDK Android avant de lancer quoi que ce soit de coûteux. `flutter doctor` reste utile ponctuellement, en dépannage, si le script échoue de façon inattendue.

---

## 9. APK produit

En cas de succès : `build/app/outputs/flutter-apk/app-release.apk`

Le script vérifie automatiquement que le fichier existe.

---

## 10. Régénération de la base de test

Avant chaque build, `release.sh` :

1. Lance `scripts/reset-db.sh` pour régénérer la base avec la date du jour ;
2. Vérifie que la base contient bien des tâches ;
3. Copie la base dans `assets/family-tasks.db`.

Cela garantit que l'APK contient toujours les tâches de test à la date du jour, sans intervention manuelle.

**Note importante** : sur l'appareil Android, la sauvegarde automatique Google peut restaurer les anciennes données d'une application après réinstallation. Pour tester avec une base propre, désactiver la sauvegarde Google pour Family Tasks dans les paramètres Android.

---

## 11. Ce qu'il ne faut jamais faire

Ne jamais :

- committer `familytasks-upload-keystore.jks` ;
- committer `android/key.properties` ;
- mettre un mot de passe directement dans `build.gradle.kts` ;
- augmenter `-Xmx` jusqu'à une valeur proche de toute la RAM disponible ;
- modifier `applicationId` sans décision explicite ;
- faire un `flutter clean` systématiquement avant chaque release.

---

## 12. Ce que nous apprend cette première release

**1. L'environnement de build fait partie du projet.** Le code seul ne suffit pas. Flutter, Android SDK, Java, Gradle, PATH et mémoire disponible influencent directement la capacité à produire une release. C'est pourquoi la configuration Codespaces est versionnée dans Git.

**2. Les secrets doivent rester hors du dépôt.** Le keystore et `key.properties` sont ignorés par Git mais doivent être sauvegardés ailleurs. Le dépôt contient uniquement la configuration nécessaire pour les utiliser.

**3. Une procédure manuelle est fragile.** Nous avons découvert plusieurs problèmes simplement parce que l'environnement avait changé. La solution n'est pas de mémoriser davantage de commandes, mais d'automatiser les vérifications — le rôle de `scripts/release.sh`.

**4. Un échec doit être diagnostiquable.** Les messages "daemon disappeared" et "flutter not found" doivent conduire à deux diagnostics différents. Le script vérifie donc les préconditions avant de lancer un build lourd.

**5. La base de test doit être à jour.** Les tâches de test sont datées du jour où la base est générée. Sans régénération, l'APK contient des tâches obsolètes qui ne s'affichent pas. Le script `release.sh` régénère donc la base automatiquement avant chaque build.

---

## 13. Principe de maintenance

> Une opération que nous devons répéter ne devrait pas dépendre de notre mémoire.

Lorsqu'un problème de release est rencontré et résolu, nous devons nous demander :

1. Peut-on empêcher le problème ?
2. Peut-on le détecter automatiquement ?
3. Peut-on automatiser sa correction ?
4. Si ce n'est pas possible, peut-on documenter clairement le diagnostic ?

Le wiki est la mémoire du projet. Le script est la procédure reproductible. Le devcontainer est l'environnement reproductible.

---

## 14. Commande à retenir

Pour une release normale :

```
bash scripts/release.sh
```

C'est la seule commande de release que nous avons vocation à mémoriser.
