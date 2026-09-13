# Architecture des fichiers — Family Tasks V1

## 1. Objectif

Ce document définit l'organisation des fichiers source de l'application Family Tasks.

L'objectif est simple :

> Chaque fichier a un rôle unique et identifiable. N'importe quelle personne reprenant le projet doit pouvoir trouver rapidement où intervenir.

---

## 2. Principe général

L'application est construite comme un assemblage de briques.

```text
main.dart       →  Point d'entrée, lance l'application
app.dart        →  Configuration générale (thème, titre, navigation)
models/         →  Description des données (membre, tâche)
services/       →  Accès à la base de données SQLite
screens/        →  Pages complètes (tâches, réjouissances, paramètres)
widgets/        →  Briques visuelles réutilisables (header, menu, cartes)
```

Une page (dans `screens/`) est un assemblage de widgets.
Un widget (dans `widgets/`) est un morceau d'interface indépendant.
Un service (dans `services/`) centralise les requêtes SQL liées à une table.

---

## 3. Arborescence

```text
lib/
├── main.dart                          Point d'entrée de l'application
├── app.dart                           Configuration + navigation (Drawer, onglets)
│
├── models/
│   ├── member.dart                    Ce qu'est un membre de la famille
│   ├── task.dart                      Ce qu'est une tâche
│   └── sync_error.dart                Ce qu'est une erreur de synchronisation
│
├── services/
│   ├── database_helper.dart           Ouverture de la base SQLite
│   ├── member_service.dart            Accès à la table members
│   ├── task_service.dart              Accès à la table tasks
│   ├── moment_service.dart            Accès à la table moments
│   ├── reward_service.dart            Accès aux tables rewards, contributions, redemptions
│   ├── config_service.dart            Accès à la table config
│   └── ics_service.dart               Synchronisation ICS (tasks + sync_errors)
│
├── screens/
│   ├── family_screen.dart             Vue familiale des tâches
│   ├── rewards_screen.dart            Réjouissances disponibles et obtenues
│   └── settings_screen.dart           Paramètres de l'application
│
└── widgets/
    ├── family_header.dart             Barre supérieure (date, moment, progression)
    ├── header.dart                    ⚠️ Doublon à vérifier (semble non utilisé)
    ├── bottom_menu.dart               Barre inférieure (navigation)
    ├── member_column.dart             Colonne d'affichage d'un membre
    ├── task_card.dart                 Carte d'une tâche
    ├── pin_dialog.dart                Popup de saisie du code PIN
    ├── contribute_dialog.dart         Popup de contribution
    ├── member_edit_dialog.dart        Popup d'édition d'un membre
    ├── moment_edit_dialog.dart        Popup d'édition d'un moment
    └── reward_edit_dialog.dart        Popup d'édition d'une récompense
```

> ⚠️ **`widgets/header.dart`** semble être un doublon non utilisé de
> `widgets/family_header.dart`. À vérifier puis à supprimer si
> confirmé.

---

## 4. Rôle de chaque dossier

### models/

Contient **la description des données** manipulées par l'application.

Un modèle répond à la question : « De quoi est composé un membre ? De quoi est composée une tâche ? »

Ces fichiers ne contiennent **aucun code visuel**. Ils décrivent uniquement des propriétés (nom, couleur, étoiles, etc.).

Ils sont utilisés par les écrans et les services.

### services/

Contient **l'accès à la base de données SQLite**.

Un service centralise toutes les requêtes SQL liées à une table (lecture, insertion, mise à jour, suppression).

Les écrans ne connaissent pas SQLite : ils passent par les services. Si la base change, seuls les services sont à modifier.

Chaque service expose des méthodes claires : `getAll()`, `getById()`, `insert()`, `update()`, `delete()`.

> **Cas particulier** : `ics_service.dart` ne correspond pas à une seule
> table. Il **orchestre** plusieurs services (`member_service`,
> `moment_service`, `task_service`, `config_service`) pour transformer
> un fichier ICS en lignes dans `tasks`, et journalise les erreurs dans
> `sync_errors`.

### screens/

Contient **les pages complètes** de l'application.

Une page est un assemblage de widgets. Elle orchestre la disposition générale et contient la logique propre à l'écran (état des données, actions utilisateur).

Chaque écran de l'application correspond à un fichier dans ce dossier.

### widgets/

Contient **les briques visuelles réutilisables**.

Un widget est un morceau d'interface indépendant qui peut être utilisé dans plusieurs pages.

Exemples :

- `FamilyHeader` est utilisé dans toutes les pages
- `BottomMenu` est utilisé dans `app.dart` (centralisé)
- `TaskCard` est utilisé dans `MemberColumn`

---

## 5. Principe d'assemblage

```text
┌─────────────────────────────────────────┐
│           Page (screens/)               │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │  FamilyHeader (widgets/)        │    │
│  └─────────────────────────────────┘    │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │  Corps                          │    │
│  │                                 │    │
│  │  ┌──────────┐  ┌──────────┐     │    │
│  │  │ Member   │  │ Member   │ ... │    │
│  │  │ Column 1 │  │ Column 2 │     │    │
│  │  │          │  │          │     │    │
│  │  │ ┌──────┐ │  │ ┌──────┐ │     │    │
│  │  │ │Task  │ │  │ │Task  │ │     │    │
│  │  │ │Card  │ │  │ │Card  │ │     │    │
│  │  │ └──────┘ │  │ └──────┘ │     │    │
│  │  └──────────┘  └──────────┘     │    │
│  └─────────────────────────────────┘    │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │  BottomMenu (widgets/)          │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
```

---

## 6. Flux des données

Les écrans chargent les données depuis les services à l'initialisation.

```text
┌───────────────────┐
│      SQLite       │
│ family-tasks.db   │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│    Services       │  ← Requêtes SQL
│ (member, task,    │
│  moment, ...)     │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│     Modèles       │  ← Objets Dart (FamilyMember, TaskItem...)
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│      Écrans       │  ← Affichage et interactions utilisateur
│   (screens/)      │
└───────────────────┘
```

Chaque écran possède une méthode `_loadData()` qui recharge les données depuis les services et met à jour l'état local.

---

## 7. Logique métier

La logique métier (calcul du moment actuel, calcul de la progression, validation d'une tâche) reste dans la page (`screens/`).

En V1, la simplicité prime : la logique reste proche de l'endroit où elle est utilisée. Elle pourra être déplacée dans un dossier dédié si elle devient suffisamment complexe.

> **Exception notable** : la synchronisation ICS, bien que proche de la
> logique métier, est isolée dans `services/ics_service.dart` car elle
> est déclenchée depuis plusieurs endroits (`app.dart` au lancement,
> `settings_screen.dart` via le bouton Synchroniser) et manipule
> plusieurs tables.

---

## 8. Ce qui n'est pas dans cette arborescence

Les éléments suivants sont volontairement absents :

- `providers/` ou `state/` — pas de gestion d'état globale en V1
- `utils/` — pourra être créé si nécessaire
- `pages/` — le dossier `screens/` remplit ce rôle

---

## 9. Dossier `scripts/`

Le projet contient un dossier `scripts/` à la racine (hors de `lib/`) avec les scripts d'automatisation :

```text
scripts/
├── codespace-setup.sh    Initialise un nouvel environnement Codespace
└── release.sh            Compile l'APK Android release
```

### codespace-setup.sh

À lancer une fois après l'ouverture d'un nouveau Codespace sur la branche de travail.

Il effectue :

- vérification de la présence de Flutter ;
- vérification du SDK Android ;
- `flutter pub get` ;
- vérification (et régénération si besoin) de `android/gradlew` ;
- vérification de la présence de `android/key.properties` et du keystore associé.

Il ne compile rien : il prépare l'environnement pour permettre ensuite
`flutter run` ou `release.sh`.

### release.sh

Point d'entrée unique pour produire une APK Android release.

Il effectue :

- vérification de Flutter et du SDK Android ;
- vérification de l'identité Android (`applicationId`, `namespace`) ;
- vérification de `android/key.properties` et du keystore ;
- vérification de la mémoire disponible ;
- vérification de la présence de `database/schema.sql` ;
- arrêt des daemons Gradle ;
- `flutter build apk --release` ;
- vérification de la présence de l'APK produit.

> `release.sh` ne régénère **pas** la base de données. La base est créée
> au premier lancement de l'application sur l'appareil, puis peuplée par
> la synchronisation ICS.

---

## 10. Autres dossiers

```text
database/
└── schema.sql                Schéma SQLite de référence

android/
├── app/build.gradle.kts      Configuration Android (applicationId, signature)
├── key.properties            Configuration de signature (hors Git)
└── gradle.properties         Configuration Gradle

.devcontainer/
├── devcontainer.json         Configuration GitHub Codespaces
└── setup.sh                  Installation de Flutter et du SDK Android
```

### `.devcontainer/devcontainer.json`

Déclare l'environnement de développement Codespace :

- variables d'environnement (`FLUTTER_ROOT`, `ANDROID_HOME`, `PATH`) ;
- extension VSCode recommandée (`Dart-Code.flutter`) ;
- commande post-création : `bash .devcontainer/setup.sh`.

### `.devcontainer/setup.sh`

Installe et prépare l'environnement dans un Codespace neuf :

- installation de Flutter (version figée) ;
- installation du SDK Android (command-line tools + composants) ;
- acceptation des licences ;
- `flutter precache --android`.

---

## 11. Règles de développement

- **Un fichier = un widget, un modèle ou un service.** Pas de classes multiples sans lien direct.
- **Un widget dans `widgets/` ne dépend pas d'une page spécifique.** Il doit pouvoir être utilisé partout.
- **Une page dans `screens/` assemble des widgets.** Elle ne contient pas de code de widget réutilisable.
- **Un modèle ne contient que des données.** Pas de code visuel, pas de logique métier complexe.
- **Un service centralise les accès à une table.** Aucun écran ne contient de SQL directement.
- **Un service peut orchestrer plusieurs tables** s'il porte une logique transversale (cas de `ics_service.dart`).
- **Avant d'ajouter un nouveau dossier, se demander : est-ce vraiment nécessaire maintenant ?**

---

## 12. État actuel

| Élément | Statut |
|---|---|
| Arborescence créée | 🟢 En place |
| `models/task.dart` | 🟢 En place |
| `models/member.dart` | 🟢 En place |
| `models/sync_error.dart` | 🟢 En place |
| `services/database_helper.dart` | 🟢 En place |
| `services/member_service.dart` | 🟢 En place |
| `services/task_service.dart` | 🟢 En place |
| `services/moment_service.dart` | 🟢 En place |
| `services/reward_service.dart` | 🟢 En place |
| `services/config_service.dart` | 🟢 En place |
| `services/ics_service.dart` | 🟢 En place |
| `widgets/family_header.dart` | 🟢 En place |
| `widgets/header.dart` | ⚠️ Doublon à vérifier |
| `widgets/bottom_menu.dart` | 🟢 En place |
| `widgets/member_column.dart` | 🟢 En place |
| `widgets/task_card.dart` | 🟢 En place |
| `widgets/pin_dialog.dart` | 🟢 En place |
| `widgets/contribute_dialog.dart` | 🟢 En place |
| `widgets/member_edit_dialog.dart` | 🟢 En place |
| `widgets/moment_edit_dialog.dart` | 🟢 En place |
| `widgets/reward_edit_dialog.dart` | 🟢 En place |
| `screens/family_screen.dart` | 🟢 En place |
| `screens/rewards_screen.dart` | 🟢 En place |
| `screens/settings_screen.dart` | 🟢 En place |
| `app.dart` | 🟢 En place |
| `main.dart` | 🟢 En place |
| `scripts/codespace-setup.sh` | 🟢 En place |
| `scripts/release.sh` | 🟢 En place |
| `.devcontainer/devcontainer.json` | 🟢 En place |
| `.devcontainer/setup.sh` | 🟢 En place |