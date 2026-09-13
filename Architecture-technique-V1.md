# Architecture technique V1 — Family Tasks

Statut : 🟢 V1 en place

## 1. Objectif

Family Tasks V1 est une véritable application Android, simple, rapide et utilisable hors ligne.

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
| Synchronisation | Automatique au lancement + manuelle via ICS |
| Sauvegarde | Non implémentée en V1 |
| Développement | GitHub Codespaces |
| Distribution V1 | APK Android |
| Serveur | Aucun |
| Base de données cloud | Aucune |

---

## 3. Principe architectural

Le principe directeur de Family Tasks V1 est :

> « Stabilité des données, flexibilité de l'architecture. »

L'application doit rester suffisamment simple pour être développée, testée et utilisée facilement.

En revanche, les données de l'utilisateur doivent être considérées comme durables et récupérables.

Cela implique notamment :

- SQLite comme stockage local ;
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

La connexion Internet est utilisée dans **deux cas** :

- **Synchronisation automatique au lancement** — si la famille est
  configurée (`family_configured = 1`) et qu'une URL ICS est renseignée,
  l'application tente une synchronisation à l'ouverture.
- **Synchronisation manuelle** — via le bouton **Synchroniser** dans les
  Paramètres.

Si la connexion est absente à ce moment, la synchronisation échoue
proprement : le statut `failed` est enregistré et affiché dans les
Paramètres, mais l'application reste pleinement utilisable avec les
données déjà présentes en base.

L'application ne dépend donc :

- ni d'un serveur ;
- ni d'une base de données cloud ;
- ni d'une connexion permanente.

---

## 5. SQLite comme stockage local

SQLite constitue la base de données locale de Family Tasks.

Chaque appareil possède sa propre base :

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
- possibilité d'évolution ultérieure.

La structure de la base est définie dans le wiki dédié à la base de
données V1.

La base est créée **vide** au premier lancement de l'application, à
partir de `database/schema.sql`. Son peuplement se fait ensuite par
**la synchronisation ICS** et par **la configuration des paramètres**
au premier lancement (membres, moments, code PIN).

---

## 6. ICS comme source des tâches

Les tâches de Family Tasks V1 proviennent des fichiers ICS.

Le fonctionnement est le suivant :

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

### Format des titres

Les informations propres à Family Tasks sont encodées dans le titre de
l'événement :

- `@Membre` → cible un ou plusieurs membres précis ;
- `#N` → nombre d'étoiles ;
- aucun `@membre` → la tâche concerne tous les membres actifs ;
- aucun `#N` → la tâche utilise `config.default_stars`.

### Récurrences

Les événements récurrents sont interprétés via le champ `RRULE` de
l'événement ICS, grâce au package Dart `rrule`. Chaque occurrence à la
date du jour produit une tâche distincte.

### Anti-doublon

Une occurrence ICS est unique pour un membre donné selon :

```text
ics_uid + task_date + member_id
```

Cette règle est protégée par une contrainte `UNIQUE` directement dans
SQLite.

### Synchronisation

La synchronisation V1 est volontairement simple :

- **automatique** au lancement de l'application, si la famille est
  configurée et qu'une URL ICS est disponible ;
- **manuelle** via le bouton **Synchroniser** dans les Paramètres.

À chaque synchronisation, les tâches **non terminées** du jour sont
supprimées puis recréées à partir des événements ICS. Les tâches
**terminées** sont figées et ne sont jamais modifiées.

Les erreurs de synchronisation (membre inconnu, étoiles invalides...)
sont journalisées dans la table `sync_errors` et consultables dans les
Paramètres.

---

## 7. Sauvegarde et restauration

**Aucune fonctionnalité d'export ni d'import de la base n'est
implémentée dans la V1.**

Le fichier SQLite local peut être copié manuellement depuis un appareil
rooté ou via des outils système, mais l'application elle-même ne propose
pas de mécanisme d'export ou de sauvegarde intégré.

Cette fonctionnalité est reportée à une évolution ultérieure
(voir section 13).

---

## 8. Identité et signature de l'application

L'application dispose d'une identité Android stable.

Les deux éléments sont fixés :

- **`applicationId`** : `fr.tribulle.familytasks`
- **`namespace`** : `fr.tribulle.familytasks`
- **Clé de signature release** : configurée via `android/key.properties`
  (fichier **hors Git**) + un keystore `.jks` conservé en dehors du
  dépôt.

La clé de signature est importante car Android l'utilise pour déterminer
qu'une nouvelle version constitue bien une mise à jour de la même
application.

```text
Family Tasks
│
├── applicationId stable
└── clé de signature stable
 │
 ▼
Versions successives
 │
 ▼
Mise à jour de l'application
```

La clé de signature ne doit **jamais** être stockée dans le dépôt
GitHub. Elle doit être sauvegardée en dehors du Codespace, dans un
emplacement sécurisé et durable.

Le script `scripts/release.sh` vérifie la présence de `key.properties`
et du keystore avant toute compilation release.

---

## 9. Évolution vers plusieurs appareils

La V1 ne nécessite aucun serveur.

Chaque appareil possède sa base SQLite locale.

Une synchronisation multi-appareils pourra être ajoutée ultérieurement
si le besoin apparaît.

Une architecture future pourrait être :

```text
☁️ Données familiales
    /       |       \
   /        |        \
  ▼         ▼         ▼
📱 Téléphone 📱 Tablette 📱 Autre
   │         │         │
   SQLite    SQLite    SQLite
   local     local     local
```

Cette architecture n'est pas implémentée dans la V1.

Le modèle relationnel de SQLite est cependant conservé afin de ne pas
fermer cette possibilité d'évolution.

---

## 10. Distribution future

La V1 est distribuée sous forme d'APK Android pour les tests et
l'utilisation familiale.

Une distribution future via F-Droid reste envisageable.

La publication sur F-Droid n'est cependant pas une fonctionnalité de la
V1. Elle constitue une possibilité d'évolution du projet.

---

## 11. Environnement de développement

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

Le choix de Codespaces répond à un besoin pratique de développement
sans installation locale d'un environnement complet.

L'environnement Codespace est défini dans `.devcontainer/` :

- `devcontainer.json` déclare les variables d'environnement et
  l'extension VSCode recommandée ;
- `setup.sh` installe Flutter et le SDK Android dans un Codespace neuf.

Deux scripts facilitent le travail dans cet environnement :

- `scripts/codespace-setup.sh` — prépare un Codespace fraîchement
  ouvert (vérifie Flutter, le SDK Android, `gradlew`, `key.properties`) ;
- `scripts/release.sh` — compile l'APK Android release après
  vérifications.

---

## 12. Validation technique initiale

Avant de démarrer le développement de Family Tasks V1, un projet de
validation indépendant nommé **Test** a été créé afin de vérifier la
faisabilité de l'environnement.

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

### Note de dépannage : appareils Xiaomi / Redmi

Lors du test sur une tablette Redmi Pad Pro sous HyperOS, l'installation
de l'APK a initialement été bloquée.

Le problème ne venait ni de l'application ni de Flutter. L'installation
a fonctionné après désactivation des mécanismes de verrouillage
d'applications nécessitant un code à tracer avec les points pour
l'ouverture du navigateur / processus d'installation.

Ce point reste utile à connaître pour de futurs tests sur des appareils
Xiaomi/Redmi. Il ne constitue pas une limitation de l'architecture
Family Tasks.

---

## 13. Évolutions futures

Les éléments suivants sont **reportés** et ne font pas partie de la V1.

### Sauvegarde et restauration

- export de la base SQLite locale vers un fichier de sauvegarde ;
- import d'un fichier de sauvegarde pour restaurer une base ;
- stockage possible du fichier de sauvegarde sur un cloud personnel
  (Google Drive, kDrive, Shadow Drive...), utilisé uniquement comme
  emplacement de conservation, sans intégration applicative.

### Sauvegarde automatique

- sauvegarde locale quotidienne ;
- conservation de plusieurs sauvegardes récentes ;
- vérification au démarrage de la présence d'une sauvegarde récente et
  lisible.

### Synchronisation multi-appareils

- synchronisation des données entre plusieurs appareils d'une même
  famille ;
- introduction possible d'un serveur ou d'une base cloud.

### Distribution

- publication sur F-Droid.

Ces fonctionnalités pourront être ajoutées uniquement si un besoin réel
apparaît.

---

## 14. Ce qui n'est pas prévu dans la V1

Afin de préserver la simplicité du projet, les éléments suivants ne sont
pas prévus initialement :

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

Ces fonctionnalités pourront être ajoutées uniquement si un besoin réel
apparaît.

> **À noter** : la V1 *contient bien* une synchronisation automatique
> **depuis l'agenda ICS** au lancement de l'application. Ce qui n'est
> pas prévu, c'est une synchronisation **entre appareils**.

---

## 15. Règle de développement

La validation technique ne doit pas entraîner un retour à une
architecture complexe.

Le principe reste :

> « Construire la plus petite application réellement utile, puis
> n'ajouter que ce qui se révèle nécessaire. »

Chaque nouvelle fonctionnalité devra donc démontrer son utilité avant
d'être intégrée.

L'architecture doit rester suffisamment simple pour être comprise,
testée et maintenue facilement.

---

## 16. Statut des décisions

| Élément | Statut |
|---|---|
| Application Android | 🟢 Validé |
| Flutter | 🟢 Validé |
| Dart | 🟢 Validé |
| GitHub Codespaces | 🟢 Validé |
| Compilation APK | 🟢 Validé |
| Installation smartphone | 🟢 Validé |
| Installation tablette | 🟢 Validé |
| SQLite local | 🟢 Implémenté et fonctionnel |
| Fonctionnement hors ligne | 🟢 Implémenté |
| ICS comme source des tâches | 🟢 Implémenté (avec RRULE) |
| Synchronisation automatique au lancement | 🟢 Implémenté |
| Synchronisation manuelle | 🟢 Implémenté |
| `applicationId` définitif | 🟢 Défini (`fr.tribulle.familytasks`) |
| Signature release | 🟢 Configurée |
| Export / import de la base | ⚪ Reporté |
| Sauvegarde automatique | ⚪ Reportée |
| Cloud | ⚪ Reporté |
| Synchronisation multi-appareils | ⚪ Reportée |
| F-Droid | ⚪ Évolution future |

Principe architectural : **stabilité des données, flexibilité de
l'architecture**.