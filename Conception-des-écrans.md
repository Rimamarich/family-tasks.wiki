# Conception des écrans — Family Tasks V1

## 1. Objectif

Ce document décrit la conception des trois écrans principaux de l'application Family Tasks V1 :

- **Tâches** : vue familiale des tâches du jour
- **Réjouissances** : récompenses disponibles et obtenues
- **Paramètres** : configuration de l'application

Chaque écran est un assemblage de widgets réutilisables (header, menu, cartes, popups).

## 2. Architecture commune

Les trois écrans partagent la même structure de base :

```
┌─────────────────────────────────┐
│ Header (header.dart)            │  ← Date, moment, progression
├─────────────────────────────────┤
│                                 │
│ Contenu de l'écran              │  ← Spécifique à chaque écran
│                                 │
├─────────────────────────────────┤
│ BottomMenu (bottom_menu.dart)   │  ← 3 onglets : Tâches, Réjouissances, Paramètres
└─────────────────────────────────┘
```

Le **header** est présent dans chaque écran. Le **menu inférieur** est géré de manière centralisée dans `app.dart`.

### Menu inférieur responsive

Le `BottomMenu` est conditionné par un seuil de hauteur défini dans `app.dart` :

```dart
static const double _limitedHeightThreshold = 550;
```

Lorsque la hauteur disponible est inférieure à ce seuil (typiquement un téléphone en mode paysage), le menu inférieur disparaît automatiquement. Un bouton sandwich (☰) apparaît dans le header et ouvre un **tiroir latéral** (Drawer) avec les mêmes options de navigation.

Sur les écrans plus hauts (tablette, téléphone en portrait), le menu inférieur reste visible.

### Marges adaptatives pour Réjouissances et Paramètres

Les écrans **Réjouissances** et **Paramètres** utilisent un contenu centré avec une largeur maximale pour éviter un étalement excessif sur les grands écrans :

```dart
Center(
  child: ConstrainedBox(
    constraints: const BoxConstraints(maxWidth: 700),
    child: ListView(...),
  ),
),
```

Sur un téléphone, le contenu prend toute la largeur. Sur une tablette en plein écran, il est centré avec des marges latérales confortables.

## 3. Navigation

La navigation entre les écrans se fait de deux façons :

1. **Menu inférieur** : 3 icônes avec libellés (Tâches, Réjouissances, Paramètres). L'onglet actif est mis en évidence par la couleur primaire. Ce menu disparaît automatiquement quand la hauteur d'écran est inférieure à 550 dp.
2. **Tiroir latéral** : accessible via le bouton sandwich du header en mode compact, ou par glissement depuis le bord gauche.

La navigation est gérée par `app.dart` via un `IndexedStack` qui conserve l'état de chaque écran. Le `LayoutBuilder` de `app.dart` détermine si le menu doit être affiché ou masqué.

### Structure de app.dart

```
MaterialApp
  └── Scaffold
        ├── Drawer (tiroir latéral)
        ├── SafeArea
        │     └── LayoutBuilder
        │           └── Column
        │                 ├── Expanded → IndexedStack (écran actif)
        │                 └── if (!isCompact) BottomMenu
        └── BottomMenu (conditionné)
```

## 4. Écran Tâches (family_screen.dart)

### 4.1 Rôle

Afficher les tâches du jour pour chaque membre de la famille, permettre de les valider ou dévalider, et suivre la progression globale.

### 4.2 Structure

```
┌─────────────────────────────────┐
│ Header : date + moment + barre  │
│ de progression familiale        │
├─────────────────────────────────┤
│ ┌──────────┐ ┌──────────┐       │
│ │ Colonne  │ │ Colonne  │ ...   │  ← PageView horizontal
│ │ Membre 1 │ │ Membre 2 │       │
│ │          │ │          │       │
│ │ Matin    │ │ Matin    │       │
│ │  ┌────┐  │ │  ┌────┐  │       │
│ │  │Tâche│ │ │  │Tâche│ │       │
│ │  └────┘  │ │  └────┘  │       │
│ │ Midi     │ │ Midi     │       │
│ │  ┌────┐  │ │  ┌────┐  │       │
│ │  │Tâche│ │ │  │Tâche│ │       │
│ │  └────┘  │ │  └────┘  │       │
│ └──────────┘ └──────────┘       │
├─────────────────────────────────┤
│ 🏠 Tâches  🏆 Réjouissances  ⚙️ │
└─────────────────────────────────┘
```

### 4.3 Fonctionnement

- **Colonnes membres** : chaque membre a sa colonne (avatar, nom, étoiles) avec ses tâches regroupées par moment de la journée (Matin, Temps de midi, Après-midi, Soirée, Fin de soirée).
- **Moments** : le moment actuel est automatiquement ouvert. Les autres sont repliés.
- **Validation** : taper sur une tâche la valide (✅) et ajoute les étoiles au solde du membre. Taper à nouveau la dévalide et retire les étoiles.
- **Progression** : la barre du header montre la progression de toute la famille (tâches terminées / total).
- **Navigation horizontale** : un `PageView` permet de faire défiler les colonnes des membres. Un aperçu de la colonne suivante est visible pour indiquer qu'on peut continuer à défiler.

### 4.3.1 Adaptation automatique à la largeur d'écran

L'affichage des colonnes membres s'adapte automatiquement à la largeur disponible, avec deux stratégies distinctes selon l'orientation :

#### Mode portrait

- En dessous de 450 dp de large (téléphone) : **une seule colonne** plein écran, pas d'aperçu.
- Entre 450 et 900 dp (tablette portrait) : la colonne principale occupe entre 100% et 55% de la largeur, avec un aperçu de plus en plus visible du membre suivant.
- Au-delà de 900 dp : l'aperçu atteint son maximum (45% de la largeur).

#### Mode paysage

- La largeur cible est de 3,3 colonnes visibles (3 complètes + un aperçu de la 4e), avec une largeur minimale de 260 dp par colonne pour garantir la lisibilité.
- Cette cible est automatiquement réduite si l'écran est trop étroit ou s'il y a moins de 4 membres.

#### Constantes de réglage

Ces valeurs sont définies en haut de `family_screen.dart` et peuvent être ajustées :

| Constante | Rôle | Valeur |
|---|---|---|
| `_landscapeTargetSlots` | Nombre de colonnes visibles en paysage | 3.3 |
| `_landscapeMinColumnWidth` | Largeur minimale d'une colonne en paysage | 260 dp |
| `_portraitPeekStartWidth` | Largeur en dessous de laquelle on voit 1 seule colonne | 450 dp |
| `_portraitPeekFullWidth` | Largeur au-delà de laquelle l'aperçu est maximal | 900 dp |
| `_portraitMaxPeekFraction` | Pourcentage d'aperçu maximal en portrait | 0.45 (45%) |
| `_limitedHeightThreshold` | Hauteur en dessous de laquelle le menu disparaît | 550 dp |

#### Gestion du contrôleur

Le `PageController` est recréé uniquement lorsque l'orientation change (portrait ↔ paysage), en conservant la page courante. Cela évite les bugs d'affichage (écran blanc) tout en garantissant une adaptation correcte.

### 4.4 Popups

#### Bravo !

Quand un membre termine **toutes ses tâches du jour**, une popup apparaît automatiquement :

```
🎉 Bravo !
[message d'encouragement aléatoire]
            [Super !]
```

Le message est choisi aléatoirement parmi la liste personnalisable dans les Paramètres.

### 4.5 Widgets utilisés

| Widget | Fichier | Rôle |
|---|---|---|
| `HeaderWidget` | `widgets/header.dart` | Date, moment, progression |
| `MemberColumn` | `widgets/member_column.dart` | Colonne d'un membre avec ses tâches |
| `TaskCard` | `widgets/task_card.dart` | Carte d'une tâche (titre, étoiles, validation) |
| `BottomMenu` | `widgets/bottom_menu.dart` | Navigation inférieure |

## 5. Écran Réjouissances (rewards_screen.dart)

### 5.1 Rôle

Afficher les récompenses disponibles (avec possibilité de contribuer) et les dernières récompenses obtenues.

### 5.2 Structure

```
┌─────────────────────────────────┐
│ Header : date + moment          │
├─────────────────────────────────┤
│ 🏆 Réjouissances disponibles    │
│                                 │
│ ┌─────────────────────────────┐ │
│ │ Soirée cinéma         20⭐  │ │
│ │ ████████░░░░░░  12/20      │ │
│ │ Encore 8⭐      [Contribuer]│ │
│ └─────────────────────────────┘ │
│ ┌─────────────────────────────┐ │
│ │ Choisir le repas      15⭐  │ │
│ │ ░░░░░░░░░░░░░░   0/15      │ │
│ │ Encore 15⭐      [Contribuer]│ │
│ └─────────────────────────────┘ │
│                                 │
│ 🎉 Dernières obtenues           │
│ ┌─────────────────────────────┐ │
│ │ Soirée pizza ✅              │ │
│ │ Obtenue le 11 août 2026      │ │
│ │ "Reine"                      │ │
│ └─────────────────────────────┘ │
├─────────────────────────────────┤
│ 🏠 Tâches  🏆 Réjouissances  ⚙️ │
└─────────────────────────────────┘
```

### 5.3 Fonctionnement

#### Récompenses disponibles

- Chaque carte affiche : titre, coût total, barre de progression, montant restant.
- Le bouton **Contribuer** ouvre une popup de contribution.
- Une récompense unique déjà obtenue **disparaît** de cette liste (elle peut être réactivée dans les Paramètres).

#### Contribution

1. L'utilisateur appuie sur **Contribuer**.
2. Une popup s'ouvre avec :
   - Un sélecteur de membre : « Qui es-tu ? » (choix parmi les membres)
   - Le solde actuel du membre sélectionné
   - Un champ pour saisir le montant (limité au solde et au restant)
   - Un bouton **Contribuer**
3. Les étoiles sont immédiatement retirées du solde du membre.
4. Si le total atteint le coût, la récompense passe en « obtenue ».

#### Note pour une récompense obtenue

Si la récompense nécessite une note (`requires_note: true`), une popup apparaît au moment de l'obtention :

```
Bravo ! 🎉
« Soirée cinéma » obtenue !
Tu peux ajouter une précision :
[___________________________]
      [Passer]  [Enregistrer]
```

La note est conservée et affichée dans la carte de la récompense obtenue.

#### Dernières obtenues

- Affiche les dernières récompenses obtenues (nombre réglable dans les Paramètres, défaut : 3).
- Chaque carte affiche : titre, date, note éventuelle.

### 5.4 Widgets utilisés

| Widget | Fichier | Rôle |
|---|---|---|
| `HeaderWidget` | `widgets/header.dart` | Date, moment |
| `ContributeDialog` | `widgets/contribute_dialog.dart` | Popup de contribution |
| `BottomMenu` | `widgets/bottom_menu.dart` | Navigation inférieure |

## 6. Écran Paramètres (settings_screen.dart)

### 6.1 Rôle

Permettre aux parents de configurer l'application, et aux enfants de personnaliser leur avatar et couleur.

### 6.2 Structure

```
┌─────────────────────────────────┐
│ Header : date + moment          │
├─────────────────────────────────┤
│ 👨‍👩‍👧‍👦 Membres                    │
│  Marie    👩 🔵  ⏸️ 🗑️           │
│  Antoine  👨 🟢  ⏸️ 🗑️           │
│  Mimi     👧 🩷  ⏸️ 🗑️           │
│  Alex     👦 🟠  ⏸️ 🗑️           │
│                          [+ Ajouter] │
│                                 │
│ ⏰ Moments de la journée         │
│  Matin              10:30  🗑️   │
│  Temps de midi       13:00  🗑️   │
│  ...                            │
│                          [+ Ajouter] │
│                                 │
│ 🏆 Réjouissances                 │
│  Nb obtenues affichées : [3]    │
│  Soirée cinéma      20⭐  🗑️    │
│  Soirée pizza       25⭐  🔄 🗑️  │
│                          [+ Ajouter] │
│                                 │
│ 🔄 Synchronisation ICS           │
│  [https://exemple.fr/famille.ics]│
│  [Synchroniser maintenant]       │
│                                 │
│ 🔒 Code PIN parental             │
│  Nouveau code PIN (4 chiffres) : │
│  [ _ ][ _ ][ _ ][ _ ]           │
│  [1][2][3]                       │
│  [4][5][6]                       │
│  [7][8][9]                       │
│  [⌫][0][✓]                       │
│                                 │
│ 💬 Messages d'encouragement      │
│  "Tu es un champion ! 🏆"   🗑️  │
│  "Quelle journée productive !"🗑️ │
│                          [+ Ajouter] │
├─────────────────────────────────┤
│ 🏠 Tâches  🏆 Réjouissances  ⚙️ │
└─────────────────────────────────┘
```

### 6.3 Sections

#### Membres

- Liste des membres avec avatar, nom, couleur.
- **Ajouter** : popup avec prénom, choix d'avatar (14 emojis), choix de couleur (8 couleurs).
- **Modifier** : clic sur un membre → popup de modification.
- **Pause** : interrupteur pour mettre un membre en pause/vacances. Un membre en pause n'apparaît plus dans les tâches du jour.
- **Supprimer** : avec confirmation (les étoiles et l'historique sont perdus).
- Accessible aux enfants pour changer leur avatar et couleur.

#### Moments de la journée

- Liste des moments avec leur heure de fin (format HH:MM).
- **Ajouter** : popup avec nom du moment et sélecteur d'heure.
- **Modifier** : clic sur un moment → popup de modification.
- **Supprimer** : avec confirmation.

#### Réjouissances

- Liste des récompenses avec titre, coût, badges (Unique, Note requise, Obtenue).
- **Ajouter** : popup avec titre, coût, interrupteurs Unique et Note requise.
- **Modifier** : clic sur une récompense → popup de modification.
- **Réactiver** : pour les récompenses uniques obtenues, bouton pour les remettre en disponible.
- **Supprimer** : avec confirmation.
- **Nb obtenues affichées** : réglable avec boutons +/− (combien de récompenses obtenues afficher dans l'écran Réjouissances).

#### Synchronisation ICS

- Champ pour l'adresse URL du fichier ICS.
- Bouton **Synchroniser maintenant** (pour le moment, affiche un message temporaire).

#### Code PIN parental

- Saisie sur 4 cases séparées avec clavier numérique intégré.
- Chaque chiffre saisi s'affiche brièvement (~600 ms) puis est masqué par un point.
- Bouton de validation (✓) activé quand les 4 chiffres sont saisis.
- Bouton retour (⌫) pour effacer le dernier chiffre.

#### Messages d'encouragement

- Liste de messages personnalisés qui apparaîtront dans la popup « Bravo ! » de l'écran Tâches.
- **Ajouter** : popup avec champ texte (max 100 caractères).
- **Supprimer** : bouton poubelle sur chaque message.
- Un message est choisi aléatoirement à chaque popup « Bravo ! ».

### 6.4 Widgets utilisés

| Widget | Fichier | Rôle |
|---|---|---|
| `HeaderWidget` | `widgets/header.dart` | Date, moment |
| `MemberEditDialog` | `widgets/member_edit_dialog.dart` | Popup ajout/modification membre |
| `MomentEditDialog` | `widgets/moment_edit_dialog.dart` | Popup ajout/modification moment |
| `RewardEditDialog` | `widgets/reward_edit_dialog.dart` | Popup ajout/modification récompense |
| `PinInputWidget` | Dans `settings_screen.dart` | Saisie du code PIN à 4 chiffres |
| `BottomMenu` | `widgets/bottom_menu.dart` | Navigation inférieure |

## 7. Popups transversales

### Contribution (ContributeDialog)

```
┌─────────────────────────────────┐
│ Contribuer à                    │
│ « Soirée cinéma »               │
│                                 │
│ Coût : 20⭐  •  Restant : 8⭐    │
│                                 │
│ Qui es-tu ?                     │
│ [👩 Marie] [👨 Antoine]          │
│ [👧 Mimi]  [👦 Alex]            │
│                                 │
│ Montant : [____] ⭐              │
│ Ton solde : 24⭐                 │
│                                 │
│       [Annuler]  [Contribuer]   │
└─────────────────────────────────┘
```

- Sélection du membre par des `ChoiceChip` (avatar + prénom).
- Le montant maximum est automatiquement limité au minimum entre le solde du membre et le restant à atteindre.
- Le bouton Contribuer est grisé tant qu'aucun membre n'est sélectionné.

### Édition de membre (MemberEditDialog)

- Mode ajout ou modification.
- Champ prénom.
- Grille d'avatars (14 emojis) : clic pour sélectionner, l'avatar sélectionné est mis en évidence.
- Grille de couleurs (8 couleurs) : clic pour sélectionner, la couleur sélectionnée a une bordure noire.

### Édition de moment (MomentEditDialog)

- Mode ajout ou modification.
- Champ nom du moment.
- Sélecteur d'heure (TimePicker) pour l'heure de fin.

### Édition de récompense (RewardEditDialog)

- Mode ajout ou modification.
- Champ titre.
- Champ coût en étoiles.
- Interrupteur « Récompense unique ».
- Interrupteur « Nécessite une note ».

## 8. Données temporaires

En attendant la connexion à la base de données SQLite, chaque écran utilise des **données en dur** pour permettre le développement et les tests :

- `FamilyScreen` : 4 membres avec leurs tâches
- `RewardsScreen` : 5 récompenses (3 disponibles, 2 obtenues) et 4 membres
- `SettingsScreen` : 4 membres, 5 moments, 4 récompenses, 5 messages d'encouragement

Ces données seront remplacées par des appels à la base SQLite dans une phase ultérieure.

## 9. Modèles de données

### FamilyMember (models/member.dart)

```
Propriétés :
  - name       (String)     : prénom du membre
  - avatar     (String)     : emoji utilisé comme avatar
  - color      (Color)      : couleur associée
  - stars      (int)        : solde d'étoiles
  - tasks      (List<TaskItem>) : liste des tâches
  - pause      (bool)       : membre en pause/vacances
```

### TaskItem (models/task.dart)

```
Propriétés :
  - title       (String)     : titre de la tâche
  - stars       (int)        : étoiles gagnées
  - moment      (String)     : moment de la journée
  - description (String?)    : description optionnelle
  - completed   (bool)       : tâche terminée
```

### Reward (temporaire dans rewards_screen.dart et settings_screen.dart)

```
Propriétés :
  - title         (String)  : titre de la récompense
  - cost          (int)     : coût en étoiles
  - contributed   (int)     : montant déjà contribué
  - isObtained    (bool)    : récompense obtenue
  - obtainedDate  (String?) : date d'obtention
  - note          (String?) : note éventuelle
  - unique        (bool)    : récompense unique
  - requiresNote  (bool)    : nécessite une note à l'obtention
```

## 10. Règles métier

### Validation des tâches

1. Cocher une tâche → les étoiles sont ajoutées au solde du membre.
2. Décocher une tâche → les étoiles sont retirées.
3. Toutes les tâches d'un membre sont terminées → popup « Bravo ! » avec message aléatoire.

### Contribution aux récompenses

1. Chaque membre contribue pour lui-même.
2. Le montant est limité par le solde du membre et le restant à atteindre.
3. Les étoiles sont retirées immédiatement.
4. Si le total atteint le coût, la récompense est obtenue.
5. Si `requiresNote` est vrai, une popup demande une précision avant de finaliser.
6. Une récompense unique obtenue disparaît des disponibles.

### Réactivation d'une récompense

Dans les Paramètres, une récompense unique obtenue peut être réactivée. Elle redevient disponible dans l'écran Réjouissances.

## 11. État actuel

| Élément | Statut |
|---|---|
| Écran Tâches | 🟢 Fonctionnel (données en dur) |
| Écran Réjouissances | 🟢 Fonctionnel (données en dur) |
| Écran Paramètres | 🟢 Fonctionnel (données en dur) |
| Navigation (menu + tiroir) | 🟢 Fonctionnelle |
| Menu responsive (hauteur) | 🟢 Fonctionnel |
| Affichage adaptatif des colonnes | 🟢 Fonctionnel (portrait/paysage, téléphone/tablette) |
| Marges centrées (Réjouissances, Paramètres) | 🟢 Fonctionnelles |
| Popup Bravo! | 🟢 Fonctionnelle |
| Popup Contribution | 🟢 Fonctionnelle |
| Popup Note (récompense) | 🟢 Fonctionnelle |
| Popups d'édition (membre, moment, récompense) | 🟢 Fonctionnelles |
| Saisie PIN | 🟢 Fonctionnelle |
| Messages d'encouragement | 🟢 Fonctionnels |
| Connexion base de données | 🟡 À venir |
| Synchronisation ICS réelle | 🟡 À venir |