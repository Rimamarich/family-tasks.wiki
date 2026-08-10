Recréer l’environnement de développement après la suppression d’un Codespace

Objectif

Cette procédure permet de reprendre le développement de Family Tasks si le Codespace actuel est inutilisable et doit être supprimé puis recréé.

Le projet est versionné sur GitHub. Le nouveau Codespace reconstruit donc l’essentiel de l’environnement automatiquement à partir du dépôt et du fichier ".devcontainer/devcontainer.json".

---

1. Créer un nouveau Codespace

Depuis le dépôt GitHub Family Tasks, créer un nouveau Codespace sur la branche :

V1-chat

Attendre que le Codespace termine complètement son initialisation.

Le projet doit alors être disponible dans :

/workspaces/family-tasks

---

2. Vérifier l’environnement Flutter

Dans le terminal :

flutter --version

La version attendue pour la V1 est :

Flutter 3.44.9

Vérifier également :

echo $ANDROID_HOME

La valeur attendue est :

/home/codespace/android-sdk

Le fichier ".devcontainer/devcontainer.json" configure automatiquement Flutter et les variables nécessaires à l'environnement Android.

---

3. Vérifier le projet

Depuis la racine du projet :

git status

Le dépôt doit être sur :

V1-chat

Puis vérifier que Flutter reconnaît correctement le projet :

flutter doctor

Les éventuels avertissements qui ne concernent pas Android ou Flutter peuvent être examinés séparément. Ils ne signifient pas nécessairement que l'environnement est inutilisable.

---

4. Restaurer les fichiers privés de signature Android

Deux fichiers nécessaires à la création d'une APK Android release ne sont volontairement pas stockés dans GitHub :

android/key.properties
familytasks-upload-keystore.jks

Ils contiennent des informations sensibles et doivent être conservés dans un emplacement sécurisé.

Après création d'un nouveau Codespace, remettre :

android/key.properties

et :

familytasks-upload-keystore.jks

aux emplacements attendus.

Structure attendue

family-tasks/
├── familytasks-upload-keystore.jks
├── android/
│   ├── key.properties
│   └── app/
│       └── build.gradle.kts
└── ...

Ne jamais ajouter ces fichiers à Git.

Ils sont explicitement exclus du versionnement par ".gitignore".

---

5. Vérifier la signature Android

Une fois les fichiers privés remis en place :

ls -l familytasks-upload-keystore.jks

puis :

ls -l android/key.properties

La présence des deux fichiers doit être confirmée.

---

6. Tester la release

Le projet possède un script dédié :

bash scripts/release.sh

Le script vérifie automatiquement notamment :

- Flutter ;
- le SDK Android ;
- l'identité de l'application ;
- "key.properties" ;
- le keystore ;
- la configuration Gradle ;
- la mémoire disponible ;
- puis construit l'APK release.

En cas de problème, corriger uniquement le premier problème signalé avant de poursuivre.

---

7. APK générée

En cas de réussite, l'APK est créée ici :

build/app/outputs/flutter-apk/app-release.apk

Le script affiche également :

✓ RELEASE RÉUSSIE

---

8. Vérification finale de Git

Avant de reprendre le développement :

git status

Le dépôt doit être propre, à l'exception éventuelle des fichiers locaux volontairement ignorés.

Vérifier notamment que les fichiers sensibles ne sont pas suivis :

git status --ignored

Les fichiers suivants doivent rester ignorés :

android/key.properties
*.jks

---

Résumé rapide

En cas de Codespace inutilisable :

1. Créer un nouveau Codespace sur V1-chat
        ↓
2. Attendre la fin de l'initialisation
        ↓
3. Vérifier Flutter
        ↓
4. Restaurer key.properties
        ↓
5. Restaurer familytasks-upload-keystore.jks
        ↓
6. Lancer :
   bash scripts/release.sh
        ↓
7. Vérifier :
   ✓ RELEASE RÉUSSIE
        ↓
8. Reprendre le développement

Principe de sécurité

Le dépôt GitHub contient tout ce qui est nécessaire au développement du projet, à l'exception volontaire des éléments secrets de signature Android.

Le keystore et "key.properties" doivent donc toujours être conservés séparément, dans un emplacement sécurisé.

Ne jamais mettre les mots de passe, le keystore ou "key.properties" dans le wiki ou dans le dépôt GitHub.