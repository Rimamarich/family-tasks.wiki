# Architecture technique V1 — Family Tasks

**Statut : 🟢 Validée par prototype technique**

---

## 1. Objectif

Family Tasks V1 doit être une véritable application Android, simple, rapide et utilisable hors ligne.

L'objectif est de construire la plus petite application réellement utile, sans ajouter de services ou de couches techniques qui ne sont pas nécessaires à la V1.

L'architecture doit néanmoins permettre une évolution ultérieure vers :

- plusieurs appareils pour une même famille ;
- une synchronisation des données ;
- une base de données en ligne ;
- une distribution de l'application, notamment via F-Droid.

Ces évolutions ne font pas partie de la V1.

---

## 2. Architecture retenue

L'architecture V1 repose sur les éléments suivants :

| Élément | Choix |
|---|---|
| Application | Android via Flutter |
| Langage | Dart |
| Interface | Flutter |
| Base de données locale | SQLite |
| Source des tâches | Fichiers ICS |
| Fonctionnement | Hors ligne |
| Synchronisation | Manuelle via ICS |
| Sauvegarde | Export / import local |
| Développement | GitHub Codespaces |
| Distribution V1 | APK Android |
| Serveur | Aucun |
| Base de données cloud | Aucune |

---

## 3. Principe architectural

Le principe directeur de Family Tasks V1 est :

> **« Stabilité des données, flexibilité de l'architecture. »**

L'application doit rester suffisamment simple pour être développée, testée et utilisée facilement.

En revanche, les données de l'utilisateur doivent être considérées comme durables et récupérables.

Cela implique notamment :

- SQLite comme stockage local ;
- export/import comme mécanisme de sauvegarde ;
- absence de dépendance obligatoire à un serveur ;
- synchronisation multi-appareils reportée ;
- possibilité de faire évoluer ultérieurement l'architecture sans remettre en cause les données existantes.

---

## 4. Fonctionnement hors ligne

Family Tasks V1 est conçue pour fonctionner sans connexion Internet pour les opérations quotidiennes.

Les opérations locales comprennent notamment :

- consulter les tâches ;
- valider une tâche ;
- dévalider une tâche ;
- gérer les étoiles ;
- consulter les récompenses ;
- contribuer à une récompense ;
- obtenir une récompense ;
- consulter les paramètres enregistrés.

La connexion Internet peut être utilisée lorsqu'une synchronisation via un fichier ICS est demandée.

L'application ne dépend donc :

- ni d'un serveur ;
- ni d'une base de données cloud ;
- ni d'une connexion permanente.

---

## 5. SQLite comme stockage local

SQLite constitue la base de données locale de Family Tasks.

Chaque appareil possède initialement sa propre base :

```text
📱 Tablette
   └── SQLite A

📱 Téléphone
   └── SQLite B
```

Les bases locales ne sont pas automatiquement synchronisées dans la V1.

SQLite est retenu car il correspond bien au besoin :

- stockage local ;
- fonctionnement hors ligne ;
- simplicité ;
- robustesse ;
- format standard ;
- possibilité d'export et de restauration ;
- possibilité d'évolution ultérieure.

La structure de la base est définie dans le wiki dédié à la base de données V1.

---

## 6. ICS comme source des tâches

Les tâches de Family Tasks V1 proviennent des fichiers ICS.

Le fonctionnement prévu est :

```text
ICS
 │
 ▼
Lecture des événements
 │
 ▼
Interprétation
 │
 ├── membre(s)
 ├── étoiles
 ├── moment
 ├── date
 └── ICS UID
 │
 ▼
SQLite
 │
 ▼
Application
```

L'ICS constitue donc la source des tâches, tandis que SQLite constitue le stockage local utilisé par l'application.

La synchronisation V1 est volontairement simple :

> **« Un fichier ICS peut être importé dans l'application lorsque l'utilisateur souhaite mettre à jour les tâches. »**

Aucune synchronisation permanente avec un serveur n'est nécessaire.

---

## 7. Sauvegarde et restauration

La V1 doit permettre l'export et l'import des données locales.

Le principe minimal retenu est de conserver les données dans un fichier de sauvegarde pouvant être déplacé ou copié par l'utilisateur.

À ce stade, le format de sauvegarde privilégié est le fichier SQLite lui-même, sous réserve de validation lors de l'implémentation.

```text
SQLite
   │
   ▼
Export
   │
   ▼
Fichier de sauvegarde
   │
   ├── stockage local
   ├── Google Drive
   ├── kDrive
   ├── Shadow Drive
   └── autre emplacement choisi
```

La restauration suit le principe inverse :

```text
Fichier de sauvegarde
        │
        ▼
      Import
        │
        ▼
     SQLite
```

Le cloud n'est donc pas une composante de l'architecture V1.

Il peut simplement servir de lieu de conservation d'une sauvegarde exportée.

---

## 8. Sauvegarde automatique

Une sauvegarde automatique locale pourra être envisagée ultérieurement.

Elle pourrait notamment :

- effectuer une sauvegarde quotidienne ;
- conserver plusieurs sauvegardes récentes ;
- vérifier au démarrage si une sauvegarde récente est disponible et lisible.

Cependant, cette fonctionnalité n'est pas nécessaire pour valider l'architecture de base de la V1.

Elle sera développée uniquement si le besoin est confirmé.

---

## 9. Identité et signature de l'application

L'application doit disposer d'une identité Android stable avant l'intégration de données réelles.

Deux éléments doivent notamment être fixés :

- un `applicationId` définitif, et non celui généré par défaut (`com.example...`) ;
- une clé de signature de release conservée de manière durable.

La clé de signature est importante car Android l'utilise pour déterminer qu'une nouvelle version constitue bien une mise à jour de la même application.

Le principe retenu est donc :

```text
Family Tasks
     │
     ├── applicationId stable
     │
     └── clé de signature stable
              │
              ▼
       Versions successives
              │
              ▼
     Mise à jour de l'application
```

La clé de signature ne doit jamais être stockée dans le dépôt GitHub.

Elle doit être sauvegardée en dehors du Codespace, dans un emplacement sécurisé et durable.

Cette configuration doit être réalisée avant que l'application ne contienne des données familiales réelles.

La procédure technique détaillée de signature fera l'objet d'une documentation séparée.

---

## 10. Évolution vers plusieurs appareils

La V1 ne nécessite aucun serveur.

Chaque appareil possède sa base SQLite locale.

Une synchronisation multi-appareils pourra être ajoutée ultérieurement si le besoin apparaît.

Une architecture future pourrait être :

```text
             ☁️ Données familiales
              /      |      \
             /       |       \
            ▼        ▼        ▼
       📱 Téléphone 📱 Tablette 📱 Autre
           │          │          │
        SQLite      SQLite     SQLite
        local       local      local
```

Cette architecture n'est pas implémentée dans la V1.

Le modèle relationnel de SQLite est cependant conservé afin de ne pas fermer cette possibilité d'évolution.

---

## 11. Distribution future

La V1 sera distribuée sous forme d'APK Android pour les tests et l'utilisation familiale.

Une distribution future via F-Droid reste envisageable.

La publication sur F-Droid n'est cependant pas une fonctionnalité de la V1.

Elle constitue une possibilité d'évolution du projet.

---

## 12. Environnement de développement

Le développement est réalisé depuis GitHub Codespaces.

Codespaces constitue uniquement l'atelier de développement.

Il ne fait pas partie de l'architecture fonctionnelle de l'application.

```text
GitHub
   │
   ▼
Codespaces
   │
   ▼
Projet Flutter
   │
   ▼
APK Android
   │
   ▼
📱 Appareil Android
```

Le choix de Codespaces répond à un besoin pratique de développement sans installation locale d'un environnement complet.

---

## 13. Validation de l'environnement technique

Un projet de validation indépendant nommé **Test** a été créé afin de vérifier la faisabilité de l'environnement.

Les tests réalisés ont permis de valider :

- installation de Flutter dans Codespaces ;
- utilisation de Dart ;
- création d'un projet Flutter ;
- analyse du projet avec `flutter analyze` ;
- compilation Android avec `flutter build apk --debug` ;
- récupération de l'APK ;
- installation de l'APK sur un smartphone Android ;
- installation de l'APK sur une tablette Android ;
- fonctionnement de l'application sur les deux appareils ;
- fonctionnement d'une première interaction utilisateur.

### Résultat

Le principe :

```text
GitHub Codespaces
        ↓
     Flutter
        ↓
   Projet Android
        ↓
    APK signée
        ↓
Téléphone / Tablette
```

est désormais validé expérimentalement.

---

## 14. Particularité rencontrée avec la tablette Xiaomi

Lors du test sur une tablette Redmi Pad Pro sous HyperOS, l'installation de l'APK a initialement été bloquée.

Le problème ne venait pas de l'application ni de Flutter.

L'installation a fonctionné après désactivation des mécanismes de verrouillage d'applications nécessitant un code à tracer avec les points pour l'ouverture du navigateur / processus d'installation.

Ce point doit être conservé comme information de dépannage, notamment pour les futurs tests sur des appareils Xiaomi/Redmi.

Il ne constitue pas une limitation de l'architecture Family Tasks.

---

## 15. Ce qui n'est pas prévu dans la V1

Afin de préserver la simplicité du projet, les éléments suivants ne sont pas prévus initialement :

- serveur ;
- compte utilisateur ;
- authentification ;
- synchronisation automatique entre appareils ;
- base de données cloud ;
- Firebase ;
- historique complet ;
- notifications ;
- statistiques ;
- fonctionnalités sociales ;
- architecture complexe de services ;
- synchronisation permanente avec un serveur.

Ces fonctionnalités pourront être ajoutées uniquement si un besoin réel apparaît.

---

## 16. Décision finale

Le prototype technique **Test** a permis de valider l'environnement nécessaire au développement de Family Tasks V1.

Sont désormais considérés comme validés :

- 🟢 Flutter ;
- 🟢 Dart ;
- 🟢 Android ;
- 🟢 GitHub Codespaces ;
- 🟢 compilation APK ;
- 🟢 récupération de l'APK ;
- 🟢 installation sur smartphone ;
- 🟢 installation sur tablette ;
- 🟢 fonctionnement de l'application sur les deux types d'appareils.

Le choix de l'architecture générale est donc désormais suffisamment validé pour commencer le véritable projet.

La prochaine étape n'est plus de démontrer que Flutter fonctionne dans Codespaces.

La prochaine étape est de commencer Family Tasks V1 dans le dépôt dédié, avec :

- l'identité Android définitive ;
- la signature de release ;
- SQLite ;
- les données de test définies dans le cahier de conception ;
- l'architecture minimale nécessaire au fonctionnement de la V1.

---

## 17. Règle de développement

La validation technique ne doit pas entraîner un retour à une architecture complexe.

Le principe reste :

> **« Construire la plus petite application réellement utile, puis n'ajouter que ce qui se révèle nécessaire. »**

Chaque nouvelle fonctionnalité devra donc démontrer son utilité avant d'être intégrée.

L'architecture doit rester suffisamment simple pour être comprise, testée et maintenue facilement.

---

## 18. Statut des décisions

| Élément | Statut |
|---|---|
| Application Android | 🟢 Validé |
| Flutter | 🟢 Validé par prototype |
| Dart | 🟢 Validé par prototype |
| GitHub Codespaces | 🟢 Validé par prototype |
| Compilation APK | 🟢 Validé |
| Installation smartphone | 🟢 Validé |
| Installation tablette | 🟢 Validé |
| SQLite local | 🟢 Choix retenu — validation fonctionnelle à réaliser |
| Fonctionnement hors ligne | 🟢 Exigence V1 |
| ICS comme source des tâches | 🟢 Choix retenu — implémentation à réaliser |
| Export / import | 🟢 Prévu |
| Format de sauvegarde SQLite | 🟡 À valider lors de l'implémentation |
| Signature release | 🟡 À configurer avant les premières données réelles |
| `applicationId` définitif | 🟡 À définir avant les premières données réelles |
| Sauvegarde automatique | 🟡 À tester ultérieurement |
| Cloud | ⚪ Reporté |
| Synchronisation multi-appareils | ⚪ Reportée |
| F-Droid | ⚪ Évolution future |

---

> **Principe architectural : stabilité des données, flexibilité de l'architecture.**

L'environnement de développement est maintenant suffisamment validé pour passer du prototype technique au développement de Family Tasks V1.