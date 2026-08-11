# Architecture des fichiers — Family Tasks V1

## 1. Objectif

Ce document définit l'organisation des fichiers source de l'application Family Tasks.

L'objectif est simple :

> Chaque fichier a un rôle unique et identifiable. N'importe quelle personne reprenant le projet doit pouvoir trouver rapidement où intervenir.

## 2. Principe général

L'application est construite comme un assemblage de briques.

```
main.dart          → Point d'entrée, lance l'application
app.dart           → Configuration générale (thème, titre)
models/            → Description des données (membre, tâche)
screens/           → Pages complètes (écran famille, récompenses...)
widgets/           → Briques visuelles réutilisables (header, menu, cartes)
```

Une page (dans `screens/`) est un assemblage de widgets.
Un widget (dans `widgets/`) est un morceau d'interface indépendant.

## 3. Arborescence

```
lib/
├── main.dart              Point d'entrée de l'application
├── app.dart               Configuration MaterialApp (thème, titre)
├── models/
│   ├── member.dart        Ce qu'est un membre de la famille
│   └── task.dart          Ce qu'est une tâche
├── screens/
│   └── family_screen.dart Page d'accueil : vue familiale des tâches
└── widgets/
    ├── header.dart        Barre supérieure (date, progression)
    ├── bottom_menu.dart   Barre inférieure (navigation)
    ├── member_column.dart Colonne d'affichage d'un membre
    └── task_card.dart     Carte d'une tâche (titre, étoiles, validation)
```

## 4. Rôle de chaque dossier

### `models/`

Contient **la description des données** manipulées par l'application.

Un modèle répond à la question : « De quoi est composé un membre ? De quoi est composée une tâche ? »

Ces fichiers ne contiennent **aucun code visuel**. Ils décrivent uniquement des propriétés (nom, couleur, étoiles, etc.).

Ils seront utilisés par :
- les widgets (pour afficher les données)
- le futur code d'accès à la base SQLite (pour lire et écrire)

### `screens/`

Contient **les pages complètes** de l'application.

Une page est un assemblage de widgets. Elle orchestre la disposition générale et contient la logique propre à l'écran (état des données, actions utilisateur).

Chaque écran de l'application correspond à un fichier dans ce dossier.

### `widgets/`

Contient **les briques visuelles réutilisables**.

Un widget est un morceau d'interface indépendant qui peut être utilisé dans plusieurs pages.

Exemples :
- Le header est utilisé dans toutes les pages
- Le menu inférieur est utilisé dans toutes les pages
- Une carte de tâche est utilisée dans la page famille

## 5. Principe d'assemblage

```
┌─────────────────────────────────────────┐
│ Page (screens/)                         │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ Header (widgets/header.dart)    │    │
│  └─────────────────────────────────┘    │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ Corps                           │    │
│  │  ┌──────────┐ ┌──────────┐      │    │
│  │  │ Colonne  │ │ Colonne  │ ...  │    │
│  │  │ Membre 1 │ │ Membre 2 │      │    │
│  │  │          │ │          │      │    │
│  │  │ ┌──────┐ │ │ ┌──────┐ │      │    │
│  │  │ │Carte │ │ │ │Carte │ │      │    │
│  │  │ │tâche │ │ │ │tâche │ │      │    │
│  │  │ └──────┘ │ │ └──────┘ │      │    │
│  │  │ ┌──────┐ │ │ ┌──────┐ │      │    │
│  │  │ │Carte │ │ │ │Carte │ │      │    │
│  │  │ │tâche │ │ │ │tâche │ │      │    │
│  │  │ └──────┘ │ │ └──────┘ │      │    │
│  │  └──────────┘ └──────────┘      │    │
│  └─────────────────────────────────┘    │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ Menu (widgets/bottom_menu.dart) │    │
│  └─────────────────────────────────┘    │
└─────────────────────────────────────────┘
```

## 6. Logique métier

La logique métier (calcul du moment actuel, calcul de la progression, validation d'une tâche) est pour le moment conservée dans la page (`screens/`).

Elle pourra être déplacée dans un dossier `services/` ou `utils/` si elle devient suffisamment complexe pour justifier une séparation.

En V1, la simplicité prime : la logique reste proche de l'endroit où elle est utilisée.

## 7. Ce qui n'est pas dans cette arborescence

Les éléments suivants sont volontairement absents :

- `services/` — la logique métier est encore simple
- `providers/` ou `state/` — pas de gestion d'état globale en V1
- `utils/` — pourra être créé si nécessaire
- `pages/` — le dossier `screens/` remplit ce rôle

## 8. Règles de développement

1. **Un fichier = un widget ou un modèle.** Pas de classes multiples sans lien direct.
2. **Un widget dans `widgets/` ne dépend pas d'une page spécifique.** Il doit pouvoir être utilisé partout.
3. **Une page dans `screens/` assemble des widgets.** Elle ne contient pas de code de widget réutilisable.
4. **Un modèle ne contient que des données.** Pas de code visuel, pas de logique métier complexe.
5. **Avant d'ajouter un nouveau dossier, se demander : est-ce vraiment nécessaire maintenant ?**

## 9. État actuel

| Élément | Statut |
|---|---|
| Arborescence créée | 🟢 En place |
| Fichiers vides créés | 🟢 En place |
| `models/task.dart` | 🟡 À remplir |
| `models/member.dart` | 🟡 À remplir |
| `widgets/task_card.dart` | 🟡 À remplir |
| `widgets/member_column.dart` | 🟡 À remplir |
| `widgets/header.dart` | 🟡 À remplir |
| `widgets/bottom_menu.dart` | 🟡 À remplir |
| `app.dart` | 🟡 À remplir |
| `screens/family_screen.dart` | 🟡 À remplir |
| `main.dart` | 🟡 À modifier |