# Conception des écrans — Family Tasks V1

## 1. Objectif

Ce document décrit la conception des trois écrans principaux de l'application Family Tasks V1 :

- Tâches : vue familiale des tâches du jour
- Réjouissances : récompenses disponibles et obtenues
- Paramètres : configuration de l'application

Chaque écran est un assemblage de widgets réutilisables (header, menu, cartes, popups).

## 2. Architecture commune

Les trois écrans partagent la même structure de base :

```
┌─────────────────────────────────┐
│ Header (family_header.dart)     │  ← Date, moment, progression
├─────────────────────────────────┤
│                                 │
│ Contenu de l'écran              │  ← Spécifique à chaque écran
│                                 │
├─────────────────────────────────┤
│ BottomMenu (bottom_menu.dart)   │  ← 3 onglets
└─────────────────────────────────┘
```

Le header est présent dans chaque écran. Le menu inférieur est géré de manière centralisée dans `app.dart`.

### Header commun

Le header est un widget autonome (`FamilyHeader`) qui :

- charge automatiquement les données depuis la base ;
- calcule la progression familiale (tâches terminées / total) ;
- détermine le moment actuel à partir des moments en base ;
- peut être rechargé via la méthode `reload()` appelée depuis un `GlobalKey`.

### Menu inférieur responsive

Le `BottomMenu` est conditionné par un seuil de hauteur défini dans `app.dart` :

```dart
static const double _limitedHeightThreshold = 550;
```

Lorsque la hauteur disponible est inférieure à ce seuil (typiquement un téléphone en mode paysage), le menu inférieur disparaît automatiquement. Un bouton sandwich (☰) apparaît dans le header et ouvre un tiroir latéral (Drawer) avec les mêmes options de navigation.

Sur les écrans plus hauts (tablette, téléphone en portrait), le menu inférieur reste visible.

### Marges adaptatives pour Réjouissances et Paramètres

Les écrans Réjouissances et Paramètres utilisent un contenu centré avec une largeur maximale pour éviter un étalement excessif sur les grands écrans :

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

- Menu inférieur : 3 icônes avec libellés (Tâches, Réjouissances, Paramètres). L'onglet actif est mis en évidence par la couleur primaire. Ce menu disparaît automatiquement quand la hauteur d'écran est inférieure à 550 dp.
- Tiroir latéral : accessible via le bouton sandwich du header en mode compact, ou par glissement depuis le bord gauche.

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

- Colonnes membres : chaque membre a sa colonne (avatar, nom, étoiles) avec ses tâches regroupées par moment de la journée (Matin, Temps de midi, Après-midi, Soirée, Fin de soirée).
- Moments : le moment actuel est automatiquement ouvert. Les autres sont repliés.
- Validation : taper sur une tâche la valide (✅) et ajoute les étoiles au solde du membre. Taper à nouveau la dévalide et retire les étoiles.
- Progression : la barre du header montre la progression de toute la famille (tâches terminées / total).
- Navigation horizontale : un `PageView` permet de faire défiler les colonnes des membres. Un aperçu de la colonne suivante est visible pour indiquer qu'on peut continuer à défiler.

### 4.3.1 Adaptation automatique à la largeur d'écran

L'affichage des colonnes membres s'adapte automatiquement à la largeur disponible, avec deux stratégies distinctes selon l'orientation :

#### Mode portrait

- En dessous de 450 dp de large (téléphone) : une seule colonne plein écran, pas d'aperçu.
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

#### Gestion du contrôleur

Le `PageController` est recréé uniquement lorsque l'orientation change (portrait ↔ paysage), en conservant la page courante. Cela évite les bugs d'affichage (écran blanc) tout en garantissant une adaptation correcte.

### 4.4 Popups

#### Bravo !

Quand un membre termine toutes ses tâches du jour, une popup apparaît automatiquement :

```
🎉 Bravo !
[message d'encouragement aléatoire]
            [Super !]
```

Le message est choisi aléatoirement parmi les 5 messages configurés dans les Paramètres (stockés en base dans `config.message_1` à `config.message_5`).

#### Étoiles empruntées

Quand un membre décoche une tâche et que son solde devient négatif, une popup apparaît :

```
💸 Étoiles empruntées
[Nom] a dépensé ses étoiles.
Maintenant, [Nom] doit regagner X ⭐ pour rembourser !
            [Compris !]
```

Le solde s'affiche en rouge dans la colonne du membre.

### 4.5 Widgets utilisés

| Widget | Fichier | Rôle |
|---|---|---|
| `FamilyHeader` | `widgets/family_header.dart` | Date, moment, progression |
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
- Le bouton Contribuer ouvre une popup de contribution.
- Seules les récompenses **actives** (`rewards.active = 1`) apparaissent.
- Une récompense unique déjà obtenue disparaît de cette liste (elle peut être réactivée dans les Paramètres).
- Une récompense réutilisable obtenue reste dans la liste et repart à zéro pour la prochaine obtention.

#### Contribution

1. L'utilisateur appuie sur Contribuer.
2. Une popup s'ouvre avec :
   - Un sélecteur de membre : « Qui es-tu ? » (choix parmi les membres)
   - Le solde actuel du membre sélectionné, affiché clairement dans un encadré bleu
   - Le montant maximum possible, affiché en orange
   - Un pavé numérique tactile pour saisir le montant
   - Un affichage du montant saisi en grand
3. Les étoiles sont immédiatement retirées du solde du membre.
4. Si le total atteint le coût, la récompense passe en « obtenue ».

Le montant maximum est limité par le solde du membre et par ce qu'il reste à financer.

#### Note pour une récompense obtenue

Si la récompense nécessite une note (`requires_note = true`), une popup apparaît au moment de l'obtention :

```
Bravo ! 🎉
« Soirée cinéma » obtenue !
Tu peux ajouter une précision :
[___________________________]
      [Passer]  [Enregistrer]
```

La note est conservée et affichée dans la carte de la récompense obtenue.

#### Dernières obtenues

- Affiche les **obtentions** (et non les récompenses), triées par date décroissante (la plus récente en premier).
- Une récompense réutilisable obtenue plusieurs fois apparaît donc plusieurs fois avec des dates différentes.
- Le nombre d'obtentions affichées est réglable dans les Paramètres (stocké dans `config.max_obtenues`, plafonné par `config.max_obtenues_limit`).
- Chaque carte affiche : titre, date, note éventuelle.

### 5.4 Widgets utilisés

| Widget | Fichier | Rôle |
|---|---|---|
| `FamilyHeader` | `widgets/family_header.dart` | Date, moment |
| `ContributeDialog` | `widgets/contribute_dialog.dart` | Popup de contribution avec pavé numérique |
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
│  Marie    👩 🩷  ⏸️ 🗑️           │
│  Antoine  👨 🟢  ⏸️ 🗑️           │
│  Mimi     👧 🔵  ⏸️ 🗑️           │
│  Alex     👦 🟠  ⏸️ 🗑️           │
│                          [+ Ajouter] │
│                                 │
│ ⏰ Moments de la journée         │
│  [texte d'aide]                 │
│  Matin              10:30  🗑️   │
│  Temps de midi       13:00  🗑️   │
│  ...                            │
│                          [+ Ajouter] │
│                                 │
│ 🏆 Réjouissances                 │
│  Nb obtenues affichées : [3]    │
│  Soirée cinéma      20⭐  🔘 🗑️  │
│  Soirée pizza       25⭐  🔘 🗑️  │
│                          [+ Ajouter] │
│                                 │
│ 🔄 Synchronisation ICS           │
│  [https://exemple.fr/famille.ics]│
│  [Enregistrer] [Synchroniser]    │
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
│  [Message 1 : ___________]      │
│  [Message 2 : ___________]      │
│  [Message 3 : ___________]      │
│  [Message 4 : ___________]      │
│  [Message 5 : ___________]      │
│  [Enregistrer les messages]      │
├─────────────────────────────────┤
│ 🏠 Tâches  🏆 Réjouissances  ⚙️ │
└─────────────────────────────────┘
```

### 6.3 Sections

#### Membres

- Liste des membres avec avatar, nom, couleur.
- Ajouter : popup avec prénom, choix d'avatar (14 emojis), choix de couleur (8 couleurs).
- Modifier : clic sur un membre → popup de modification.
- Pause : interrupteur pour mettre un membre en pause/vacances. Un membre en pause n'apparaît plus dans les tâches du jour.
- Supprimer : **le bouton corbeille n'apparaît que si le membre n'a aucune tâche et aucune contribution**. Si le membre a un historique, seule la mise en pause est possible.
- Accessible aux enfants pour changer leur avatar et couleur.

#### Moments de la journée

- Un texte d'aide est affiché en haut de la section :
  > Pour ajouter un moment entre deux existants, modifie d'abord l'heure de fin du moment qui précède pour libérer un créneau. Chaque moment doit avoir une heure de fin unique.
- Liste des moments avec leur heure de fin (format HH:MM).
- Ajouter : popup avec nom du moment et sélecteur d'heure. **Bloqué si l'heure est déjà utilisée par un autre moment**.
- Modifier : clic sur un moment → popup de modification. **Bloqué si la nouvelle heure est déjà utilisée par un autre moment**.
- Supprimer : si le moment contient des tâches, une popup propose de les déplacer vers un autre moment. Sinon, suppression directe. **Le dernier moment ne peut pas être supprimé.**

#### Réjouissances

- Liste des récompenses avec titre, coût, badges (Unique, Note requise, Masquée).
- Ajouter : popup avec titre, coût, interrupteurs Unique et Note requise.
- Modifier : clic sur une récompense → popup de modification.
  - Le coût ne peut pas être modifié en dessous du montant déjà contribué.
  - Si le nouveau coût égale le montant contribué, la récompense passe automatiquement en « obtenue ».
  - Si la récompense nécessite une note, une popup la demande avant de finaliser.
- Switch activer/désactiver : visible pour toutes les récompenses. Une récompense désactivée disparaît des disponibles, mais son historique est conservé.
- Supprimer : avec confirmation.
- Nb obtenues affichées : réglable avec boutons +/− jusqu'à la limite définie par `config.max_obtenues_limit` (50 par défaut).

#### Synchronisation ICS

- Champ pour l'adresse URL du fichier ICS.
- Bouton Enregistrer : sauvegarde l'URL dans `config.ics_url`.
- Bouton Synchroniser : pour le moment, affiche un message temporaire.

#### Code PIN parental

- Saisie sur 4 cases séparées avec clavier numérique intégré.
- Chaque chiffre saisi s'affiche brièvement (~600 ms) puis est masqué par un point.
- Bouton de validation (✓) activé quand les 4 chiffres sont saisis.
- Bouton retour (⌫) pour effacer le dernier chiffre.

#### Messages d'encouragement

- Cinq champs texte éditables, correspondant aux 5 messages stockés dans `config.message_1` à `config.message_5`.
- Bouton Enregistrer pour sauvegarder les 5 messages.
- Un message est choisi aléatoirement à chaque popup « Bravo ! » de l'écran Tâches.

### 6.4 Widgets utilisés

| Widget | Fichier | Rôle |
|---|---|---|
| `FamilyHeader` | `widgets/family_header.dart` | Date, moment |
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
│ ⭐ Coût : 20⭐ • Restant : 8⭐  │
│                                 │
│ Qui es-tu ?                     │
│ [👩 Marie] [👨 Antoine]          │
│ [👧 Mimi]  [👦 Alex]            │
│                                 │
│         12 ⭐                    │
│                                 │
│ 💼 Ton solde : 24⭐  Max : 8⭐   │
│                                 │
│     [1] [2] [3]                 │
│     [4] [5] [6]                 │
│     [7] [8] [9]                 │
│     [C] [0] [⌫]                 │
│                                 │
│       [Annuler]  [Contribuer]   │
└─────────────────────────────────┘
```

- Sélection du membre par des `ChoiceChip` (avatar + prénom).
- Le montant maximum est automatiquement limité au minimum entre le solde du membre et le restant à atteindre.
- Le solde et le maximum sont affichés dans un encadré bleu clair.
- Saisie du montant par pavé numérique tactile.
- Le contenu du dialogue est scrollable pour éviter tout chevauchement avec les boutons Annuler/Contribuer.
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
- Champ coût en étoiles, avec indication du minimum acceptable en mode modification (montant déjà contribué).
- Interrupteur « Récompense unique ».
- Interrupteur « Nécessite une note ».

## 8. Sources de données

Les écrans utilisent maintenant tous les services d'accès à la base SQLite. Il n'y a plus de données en dur dans les écrans.

Les services utilisés sont :

| Service | Rôle |
|---|---|
| `MemberService` | Lecture/écriture des membres |
| `MomentService` | Lecture/écriture des moments |
| `TaskService` | Lecture/écriture des tâches |
| `RewardService` | Lecture/écriture des récompenses, contributions et redemptions |
| `ConfigService` | Lecture/écriture de la configuration |

Chaque écran a une méthode `_loadData()` qui charge les données nécessaires depuis la base et met à jour l'état local.

## 9. Modèles de données

### FamilyMember (`models/member.dart`)

```
Propriétés :
  - id         (int?)       : identifiant en base
  - name       (String)     : prénom du membre
  - avatar     (String)     : emoji utilisé comme avatar
  - color      (Color)      : couleur associée
  - stars      (int)        : solde d'étoiles
  - tasks      (List<TaskItem>) : liste des tâches
  - pause      (bool)       : membre en pause/vacances
```

### TaskItem (`models/task.dart`)

```
Propriétés :
  - id          (int?)    : identifiant en base
  - title       (String)  : titre de la tâche
  - stars       (int)     : étoiles gagnées
  - momentId    (int?)    : identifiant du moment en base
  - moment      (String?) : nom du moment (calculé à l'affichage)
  - description (String?) : description optionnelle
  - completed   (bool)    : tâche terminée
  - taskDate    (String?) : date de la tâche
```

### Reward (`services/reward_service.dart`)

```
Propriétés :
  - id            (int?)  : identifiant en base
  - title         (String): titre de la récompense
  - cost          (int)   : coût en étoiles
  - uniqueReward  (bool)  : récompense unique
  - requiresNote  (bool)  : nécessite une note
  - active        (bool)  : visible ou masquée
```

### RewardContribution (`services/reward_service.dart`)

```
Propriétés :
  - id            (int?)  : identifiant en base
  - rewardId      (int)   : identifiant de la récompense
  - memberId      (int)   : identifiant du membre
  - stars         (int)   : montant contribué
  - redemptionId  (int?)  : redemption associée, ou null si non consommée
```

### Redemption (`services/reward_service.dart`)

```
Propriétés :
  - id            (int?)  : identifiant en base
  - rewardId      (int)   : identifiant de la récompense
  - stars         (int)   : coût payé
  - note          (String?): note éventuelle
  - createdAt     (String): date et heure d'obtention
```

## 10. Règles métier

### Validation des tâches

- Cocher une tâche → les étoiles sont ajoutées au solde du membre.
- Décocher une tâche → les étoiles sont retirées.
- Si le solde devient négatif, un message « Étoiles empruntées » apparaît et le solde s'affiche en rouge.
- Toutes les tâches d'un membre sont terminées → popup « Bravo ! » avec message aléatoire.

### Contribution aux récompenses

- Chaque membre contribue pour lui-même.
- Le montant est limité par le solde du membre et le restant à atteindre.
- Les étoiles sont retirées immédiatement.
- Si le total atteint le coût, la récompense est obtenue.
- Si `requiresNote` est vrai, une popup demande une précision avant de finaliser.
- Une récompense unique obtenue disparaît des disponibles.
- Une récompense réutilisable reste disponible et repart à zéro pour la prochaine obtention.

### Modification du coût d'une récompense

- Le coût ne peut pas être abaissé en dessous du montant déjà contribué.
- Si le nouveau coût égale le montant contribué, la récompense passe automatiquement en « obtenue ».
- Si la récompense nécessite une note, une popup demande la note à ce moment-là.

### Gestion des moments

- Chaque moment a une heure de fin unique.
- Ajouter ou modifier un moment avec une heure déjà utilisée est bloqué.
- Supprimer un moment contenant des tâches propose de les déplacer vers un autre moment.
- Le dernier moment ne peut pas être supprimé.

### Gestion des membres

- Un membre peut être mis en pause (il n'apparaît plus dans les tâches du jour).
- Un membre ne peut être supprimé que s'il n'a aucune tâche et aucune contribution.
- Sinon, seule la mise en pause est possible.

## 11. État actuel

| Élément | Statut |
|---|---|
| Écran Tâches | 🟢 Fonctionnel (base SQLite) |
| Écran Réjouissances | 🟢 Fonctionnel (base SQLite) |
| Écran Paramètres | 🟢 Fonctionnel (base SQLite) |
| Navigation (menu + tiroir) | 🟢 Fonctionnelle |
| Header centralisé et responsive | 🟢 Fonctionnel |
| Menu responsive (hauteur) | 🟢 Fonctionnel |
| Affichage adaptatif des colonnes | 🟢 Fonctionnel |
| Marges centrées (Réjouissances, Paramètres) | 🟢 Fonctionnelles |
| Popup Bravo! | 🟢 Fonctionnelle |
| Popup Étoiles empruntées | 🟢 Fonctionnelle |
| Popup Contribution avec pavé numérique | 🟢 Fonctionnelle |
| Popup Note (récompense) | 🟢 Fonctionnelle |
| Popups d'édition (membre, moment, récompense) | 🟢 Fonctionnelles |
| Saisie PIN | 🟢 Fonctionnelle |
| Messages d'encouragement (5 champs) | 🟢 Fonctionnels |
| Gestion des moments (doublons, déplacement) | 🟢 Fonctionnelle |
| Suppression conditionnelle des membres | 🟢 Fonctionnelle |
| Limite configurable du nombre de réjouissances | 🟢 Fonctionnelle |
| Connexion base de données | 🟢 Effectuée |
| Synchronisation ICS réelle | 🟡 À venir |