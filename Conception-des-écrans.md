# Conception des écrans — Family Tasks V1

## 1. Objectif

Ce document décrit la conception des trois écrans principaux de l'application Family Tasks V1 :

- **Tâches** : vue familiale des tâches du jour
- **Réjouissances** : récompenses disponibles et obtenues
- **Paramètres** : configuration de l'application

Chaque écran est un assemblage de widgets réutilisables (header, menu, cartes, popups).

---

## 2. Architecture commune

Les trois écrans partagent la même structure de base :

```text
┌─────────────────────────────────┐
│  Header (family_header.dart)    │  ← Date, moment, progression
├─────────────────────────────────┤
│                                 │
│  Contenu de l'écran             │  ← Spécifique à chaque écran
│                                 │
├─────────────────────────────────┤
│  BottomMenu (bottom_menu.dart)  │  ← 3 onglets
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

Lorsque la hauteur disponible est inférieure à ce seuil (typiquement un téléphone en mode paysage), le menu inférieur disparaît automatiquement. Un bouton sandwich (☰) apparaît dans le header et ouvre un tiroir latéral (`Drawer`) avec les mêmes options de navigation.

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

---

## 3. Navigation

La navigation entre les écrans se fait de deux façons :

- **Menu inférieur** : 3 icônes avec libellés (Tâches, Réjouissances, Paramètres). L'onglet actif est mis en évidence par la couleur primaire. Ce menu disparaît automatiquement quand la hauteur d'écran est inférieure à 550 dp.
- **Tiroir latéral** : accessible via le bouton sandwich du header en mode compact, ou par glissement depuis le bord gauche.

La navigation est gérée par `app.dart` via un `IndexedStack` qui conserve l'état de chaque écran. Le `LayoutBuilder` de `app.dart` détermine si le menu doit être affiché ou masqué.

### Protection de l'onglet Paramètres

L'accès à l'onglet **Paramètres** est protégé par un **code PIN parental**.

Lorsque l'utilisateur sélectionne l'onglet Paramètres (via le menu inférieur ou le tiroir), une popup `PinDialog` s'ouvre et demande le code à 4 chiffres. Tant que le code n'est pas validé, l'application reste sur l'onglet courant.

Le code PIN est stocké dans `config.parent_pin` (valeur par défaut : `0000`, à changer lors de la première configuration).

### Structure de app.dart

```text
MaterialApp
└── Scaffold
    ├── Drawer (tiroir latéral)
    ├── SafeArea
    │   └── LayoutBuilder
    │       └── Column
    │           ├── Expanded → écran actif
    │           └── if (!isCompact) BottomMenu
```

---

## 4. Écran Tâches (family_screen.dart)

### 4.1 Rôle

Afficher les tâches du jour pour chaque membre de la famille, permettre de les valider ou dévalider, et suivre la progression globale.

### 4.2 Structure

```text
┌─────────────────────────────────┐
│ Header : date + moment + barre  │
│ de progression familiale        │
├─────────────────────────────────┤
│  ┌──────────┐ ┌──────────┐      │
│  │ Colonne  │ │ Colonne  │ ...  │ ← PageView horizontal
│  │ Membre 1 │ │ Membre 2 │      │
│  │          │ │          │      │
│  │ Matin    │ │ Matin    │      │
│  │ ┌────┐   │ │ ┌────┐   │      │
│  │ │Tâche│  │ │ │Tâche│  │      │
│  │ └────┘   │ │ └────┘   │      │
│  │ Midi     │ │ Midi     │      │
│  │ ┌────┐   │ │ ┌────┐   │      │
│  │ │Tâche│  │ │ │Tâche│  │      │
│  │ └────┘   │ │ └────┘   │      │
│  └──────────┘ └──────────┘      │
├─────────────────────────────────┤
│ 🏠 Tâches  🏆 Réjouissances ⚙️  │
└─────────────────────────────────┘
```

### 4.3 Fonctionnement

- **Colonnes membres** : chaque membre a sa colonne (avatar, nom, étoiles) avec ses tâches regroupées par moment de la journée (Matin, Temps de midi, Après-midi, Soirée, Fin de soirée).
- **Moments** : le moment actuel est automatiquement ouvert. Les autres sont repliés.
- **Validation** : taper sur une tâche la valide (✅) et ajoute les étoiles au solde du membre. Taper à nouveau la dévalide et retire les étoiles.
- **Progression** : la barre du header montre la progression de toute la famille (tâches terminées / total).
- **Navigation horizontale** : un `PageView` permet de faire défiler les colonnes des membres. Un aperçu de la colonne suivante est visible pour indiquer qu'on peut continuer à défiler.

#### 4.3.1 Adaptation automatique à la largeur d'écran

L'affichage des colonnes membres s'adapte automatiquement à la largeur disponible, avec deux stratégies distinctes selon l'orientation.

**Mode portrait**

- En dessous de **450 dp** de large (téléphone) : une seule colonne plein écran, pas d'aperçu.
- Entre **450 et 900 dp** (tablette portrait) : la colonne principale occupe entre 100 % et 55 % de la largeur, avec un aperçu de plus en plus visible du membre suivant.
- Au-delà de **900 dp** : l'aperçu atteint son maximum (45 % de la largeur).

**Mode paysage**

La largeur cible est de **3,3 colonnes visibles** (3 complètes + un aperçu de la 4e), avec une largeur minimale de **260 dp** par colonne pour garantir la lisibilité.

Cette cible est automatiquement réduite si l'écran est trop étroit ou s'il y a moins de 4 membres.

**Constantes de réglage**

Ces valeurs sont définies en haut de `family_screen.dart` et peuvent être ajustées :

| Constante | Rôle | Valeur |
|---|---|---|
| `_landscapeTargetSlots` | Nombre de colonnes visibles en paysage | 3.3 |
| `_landscapeMinColumnWidth` | Largeur minimale d'une colonne en paysage | 260 dp |
| `_portraitPeekStartWidth` | Largeur en dessous de laquelle on voit 1 seule colonne | 450 dp |
| `_portraitPeekFullWidth` | Largeur au-delà de laquelle l'aperçu est maximal | 900 dp |
| `_portraitMaxPeekFraction` | Pourcentage d'aperçu maximal en portrait | 0.45 (45 %) |

**Gestion du contrôleur**

Le `PageController` est recréé uniquement lorsque l'orientation change (portrait ↔ paysage), en conservant la page courante. Cela évite les bugs d'affichage (écran blanc) tout en garantissant une adaptation correcte.

### 4.4 Popups

**Bravo !**

Quand un membre termine toutes ses tâches du jour (à l'issue d'une validation), une popup apparaît automatiquement :

```text
🎉 Bravo !
[message d'encouragement aléatoire]
[Super !]
```

Le message est choisi aléatoirement parmi les 5 messages configurés dans les Paramètres (stockés en base dans `config.message_1` à `config.message_5`).

**Étoiles empruntées**

Quand un membre décoche une tâche et que son solde devient négatif, une popup apparaît :

```text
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

---

## 5. Écran Réjouissances (rewards_screen.dart)

### 5.1 Rôle

Afficher les récompenses disponibles (avec possibilité de contribuer) et les dernières récompenses obtenues.

### 5.2 Structure

```text
┌─────────────────────────────────┐
│ Header : date + moment          │
├─────────────────────────────────┤
│ 🏆 Réjouissances disponibles    │
│                                 │
│  ┌─────────────────────────────┐│
│  │ Soirée cinéma        20⭐   ││
│  │ ████████░░░░░░  12/20       ││
│  │ Encore 8⭐  [Contribuer]    ││
│  └─────────────────────────────┘│
│  ┌─────────────────────────────┐│
│  │ Choisir le repas     15⭐   ││
│  │ ░░░░░░░░░░░░░░  0/15        ││
│  │ Encore 15⭐ [Contribuer]    ││
│  └─────────────────────────────┘│
│                                 │
│ 🎉 Dernières obtenues           │
│  ┌─────────────────────────────┐│
│  │ Soirée pizza           ✅   ││
│  │ Obtenue le 11 août 2026     ││
│  │ "Reine"                     ││
│  └─────────────────────────────┘│
├─────────────────────────────────┤
│ 🏠 Tâches  🏆 Réjouissances ⚙️  │
└─────────────────────────────────┘
```

### 5.3 Fonctionnement

**Récompenses disponibles**

- Chaque carte affiche : titre, coût total, barre de progression, montant restant.
- Le bouton **Contribuer** ouvre une popup de contribution.
- Seules les récompenses **actives** (`rewards.active = 1`) apparaissent.
- Une récompense **unique** déjà obtenue disparaît de cette liste (elle peut être réactivée dans les Paramètres).
- Une récompense **réutilisable** obtenue reste dans la liste et repart à zéro pour la prochaine obtention.

**Contribution**

- L'utilisateur appuie sur **Contribuer**.
- Une popup s'ouvre avec :
  - un sélecteur de membre : « Qui es-tu ? » (choix parmi les membres) ;
  - le solde actuel du membre sélectionné, affiché clairement dans un encadré bleu ;
  - le montant maximum possible, affiché en orange ;
  - un pavé numérique tactile pour saisir le montant ;
  - un affichage du montant saisi en grand.
- Les étoiles sont immédiatement retirées du solde du membre.
- Si le total atteint le coût, la récompense passe en « obtenue ».
- Le montant maximum est limité par le solde du membre et par ce qu'il reste à financer.

**Note pour une récompense obtenue**

Si la récompense nécessite une note (`requires_note = true`), une popup apparaît au moment de l'obtention :

```text
Bravo ! 🎉
« Soirée cinéma » obtenue !

Tu peux ajouter une précision :
[___________________________]
[Passer]  [Enregistrer]
```

La note est conservée et affichée dans la carte de la récompense obtenue.

**Dernières obtenues**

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

---

## 6. Écran Paramètres (settings_screen.dart)

### 6.1 Rôle

Permettre aux parents de configurer l'application, et à chaque membre de personnaliser son avatar et sa couleur.

L'accès à cet écran est **protégé par code PIN** (voir section 3).

### 6.2 Structure

```text
┌─────────────────────────────────┐
│ Header : date + moment          │
├─────────────────────────────────┤
│ 🟠 État de la famille           │
│ ⚠️  Configurer :               │
│   1. Membres                    │
│   2. Moments                    │
│   3. URL ICS                    │
│   4. Code PIN                   │
│ [ Configuration terminée  ○]   │
│                                 │
│ 📖 Comment configurer l'agenda ?│
│ [▼ Afficher les 6 étapes]      │
│                                 │
│ 👨👩👧👦 Membres                │
│ Marie 👩 🩷  ⏸️ 🗑️               │
│ Antoine 👨 🟢  ⏸️ 🗑️             │
│ Mimi 👧 🔵  ⏸️ 🗑️                │
│ Alex 👦 🟠  ⏸️ 🗑️                │
│ [+ Ajouter]                     │
│                                 │
│ ⏰ Moments de la journée        │
│ [texte d'aide]                  │
│ Matin            10:30  🗑️      │
│ Temps de midi    13:00  🗑️      │
│ Après-midi       18:00  🗑️      │
│ Soirée           19:30  🗑️      │
│ Fin de soirée    21:30  🗑️      │
│ [+ Ajouter]                     │
│                                 │
│ 🔄 Synchronisation ICS          │
│ [https://exemple.fr/famille.ics]│
│ [Enregistrer] [Synchroniser]    │
│ ┌─────────────────────────────┐ │
│ │ ✅ Dernière sync : 12/09/26 │ │
│ │ Aucune erreur détectée.     │ │
│ │              [Voir le détail]│ │
│ └─────────────────────────────┘ │
│                                 │
│ 🔒 Code PIN parental            │
│ Nouveau code PIN (4 chiffres) : │
│ [ _ ][ _ ][ _ ][ _ ]            │
│ [1][2][3]                       │
│ [4][5][6]                       │
│ [7][8][9]                       │
│ [⌫][0][✓]                       │
│                                 │
│ 🏆 Réjouissances                │
│ Nb obtenues affichées : [− 3 +] │
│ Étoiles par défaut :    [− 5 +] │
│ Soirée cinéma  20⭐ 🔘 🗑️        │
│ Soirée pizza   25⭐ 🔘 🗑️        │
│ [+ Ajouter]                     │
│                                 │
│ 💬 Messages d'encouragement     │
│ [Message 1 : ___________]       │
│ [Message 2 : ___________]       │
│ [Message 3 : ___________]       │
│ [Message 4 : ___________]       │
│ [Message 5 : ___________]       │
│ [Enregistrer les messages]      │
├─────────────────────────────────┤
│ 🏠 Tâches  🏆 Réjouissances ⚙️  │
└─────────────────────────────────┘
```

### 6.3 Sections

L'écran est organisé en 8 sections, dans cet ordre :

1. État de la famille
2. Comment configurer l'agenda ? (aide dépliable)
3. Membres
4. Moments de la journée
5. Synchronisation ICS
6. Code PIN parental
7. Réjouissances
8. Messages d'encouragement

#### 6.3.1 État de la famille

Section en haut de l'écran, affichée avec un fond coloré selon l'état :

- **Orange** si la configuration n'est pas terminée (`family_configured = 0`) ;
- **Vert** si elle est terminée (`family_configured = 1`).

Contient :

- un titre « État de la famille » avec une icône (⚠️ orange ou ✅ vert) ;
- un rappel des 4 éléments à configurer (membres, moments, URL ICS, code PIN) ;
- un texte précisant que le reste (réjouissances, messages) est optionnel ;
- un **switch « Configuration terminée »**.

Ce switch active ou désactive **la synchronisation ICS au lancement de l'application** :

| État | `family_configured` | Effet |
|---|---|---|
| Désactivé (orange) | `0` | Aucune synchronisation au lancement |
| Activé (vert) | `1` | Synchronisation ICS déclenchée à chaque lancement de l'app |

> ⚠️ Ce switch ne déclenche **pas** de synchronisation périodique. Il autorise simplement la synchronisation à se lancer **au prochain démarrage** de l'application.

#### 6.3.2 Comment configurer l'agenda ? (aide dépliable)

Section d'aide sous forme d'`ExpansionTile` replié par défaut.

Contient un guide pas-à-pas en 6 étapes :

1. Créer un agenda dédié aux tâches (Google Agenda, Nextcloud, iCloud, Outlook, Proton Calendar...).
2. Régler le premier jour de la semaine sur lundi.
3. Écrire les titres avec le bon format (`@Membre`, `#N`, description dans le champ Description).
4. Récupérer l'adresse au format iCal (⚠️ remplacer `webcal://` par `https://`).
5. Coller l'URL dans la section « Synchronisation ICS » ci-dessous.
6. Activer le switch « Configuration terminée » pour autoriser la synchronisation au lancement de l'application.

#### 6.3.3 Membres

- Liste des membres avec avatar, nom, couleur.
- **Ajouter** : popup avec prénom, choix d'avatar (14 emojis), choix de couleur (8 couleurs).
- **Modifier** : clic sur un membre → popup de modification.
- **Pause** : interrupteur pour mettre un membre en pause/vacances. Un membre en pause n'apparaît plus dans les tâches du jour et n'est plus ciblé par la synchronisation ICS.
- **Supprimer** : le bouton corbeille n'apparaît que si le membre n'a **aucune tâche et aucune contribution**. Si le membre a un historique, seule la mise en pause est possible.

#### 6.3.4 Moments de la journée

Un texte d'aide est affiché en haut de la section :

> Pour ajouter un moment entre deux existants, modifie d'abord l'heure de fin du moment qui précède pour libérer un créneau. Chaque moment doit avoir une heure de fin unique.

- Liste des moments avec leur heure de fin (format `HH:MM`).
- **Ajouter** : popup avec nom du moment et sélecteur d'heure. Bloqué si l'heure est déjà utilisée par un autre moment.
- **Modifier** : clic sur un moment → popup de modification. Bloqué si la nouvelle heure est déjà utilisée par un autre moment.
- **Supprimer** : si le moment contient des tâches, une popup propose de les déplacer vers un autre moment. Sinon, suppression directe. Le dernier moment ne peut pas être supprimé.

#### 6.3.5 Synchronisation ICS

- Champ pour l'adresse URL du fichier ICS.
- Bouton **Enregistrer** : sauvegarde l'URL dans `config.ics_url`.
- Bouton **Synchroniser** : lance une synchronisation ICS réelle **immédiatement** (téléchargement, parsing, création des tâches du jour).
- **Bloc de statut de synchronisation** sous les boutons, avec un code couleur :

| Statut | Couleur | Signification |
|---|---|---|
| `success` | 🟢 Vert | Aucune erreur |
| `partial` | 🟠 Orange | Certains événements ont échoué |
| `failed` | 🔴 Rouge | Échec global (réseau, URL invalide...) |

Le bloc affiche la date de la dernière synchronisation et un message explicatif. Si des erreurs existent dans `sync_errors`, un bouton **« Voir le détail »** ouvre le **journal des erreurs** (titre de l'événement + message d'erreur, un par ligne).

> 💡 **Les deux seuls déclencheurs de synchronisation :**
> - **le lancement de l'application**, si `family_configured = 1` et qu'une URL ICS est renseignée ;
> - **le bouton Synchroniser** de cette section.
>
> Il n'existe **aucune synchronisation périodique** (toutes les X minutes) ni **aucune synchronisation à l'entrée dans un moment**.

#### 6.3.6 Code PIN parental

- Saisie sur 4 cases séparées avec clavier numérique intégré.
- Chaque chiffre saisi s'affiche brièvement (~600 ms) puis est masqué par un point.
- Bouton de validation (✓) activé quand les 4 chiffres sont saisis.
- Bouton retour (⌫) pour effacer le dernier chiffre.
- **Enregistrer** met à jour `config.parent_pin`.

#### 6.3.7 Réjouissances

- **Nb obtenues affichées** : réglable avec boutons +/− jusqu'à la limite définie par `config.max_obtenues_limit` (50 par défaut). Stocké dans `config.max_obtenues`.
- **Étoiles par défaut** : réglable avec boutons +/−. Stocké dans `config.default_stars`. Utilisé pour toute tâche ICS dont le titre ne contient pas de `#N`.
- Liste des récompenses avec titre, coût, badges (Unique, Note requise, Masquée).
- **Ajouter** : popup avec titre, coût, interrupteurs Unique et Note requise.
- **Modifier** : clic sur une récompense → popup de modification.
  - Le coût ne peut pas être modifié en dessous du montant déjà contribué.
  - Si le nouveau coût égale le montant contribué, la récompense passe automatiquement en « obtenue ».
  - Si la récompense nécessite une note, une popup la demande avant de finaliser.
- **Switch activer/désactiver** : visible pour toutes les récompenses. Une récompense désactivée disparaît des disponibles, mais son historique est conservé.
- **Supprimer** : avec confirmation.

#### 6.3.8 Messages d'encouragement

- Cinq champs texte éditables, correspondant aux 5 messages stockés dans `config.message_1` à `config.message_5`.
- Bouton **Enregistrer** pour sauvegarder les 5 messages.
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

---

## 7. Popups transversales

### Contribution (ContributeDialog)

```text
┌─────────────────────────────────┐
│ Contribuer à                    │
│ « Soirée cinéma »               │
│                                 │
│ ⭐ Coût : 20⭐ • Restant : 8⭐   │
│                                 │
│ Qui es-tu ?                     │
│ [👩 Marie] [👨 Antoine]         │
│ [👧 Mimi]  [👦 Alex]            │
│                                 │
│             12 ⭐               │
│                                 │
│ 💼 Ton solde : 24⭐  Max : 8⭐  │
│                                 │
│ [1] [2] [3]                     │
│ [4] [5] [6]                     │
│ [7] [8] [9]                     │
│ [C] [0] [⌫]                     │
│                                 │
│        [Annuler] [Contribuer]   │
└─────────────────────────────────┘
```

- Sélection du membre par des `ChoiceChip` (avatar + prénom).
- Le montant maximum est automatiquement limité au minimum entre le solde du membre et le restant à atteindre.
- Le solde et le maximum sont affichés dans un encadré bleu clair.
- Saisie du montant par pavé numérique tactile.
- Le contenu du dialogue est scrollable pour éviter tout chevauchement avec les boutons Annuler/Contribuer.
- Le bouton **Contribuer** est grisé tant qu'aucun membre n'est sélectionné.

### Saisie du PIN (PinDialog)

```text
┌─────────────────────────────────┐
│ Code PIN parental               │
│                                 │
│ Entrez le code à 4 chiffres     │
│ pour accéder aux paramètres.    │
│                                 │
│ [ _ ][ _ ][ _ ][ _ ]            │
│                                 │
│ [1] [2] [3]                     │
│ [4] [5] [6]                     │
│ [7] [8] [9]                     │
│ [⌫] [0] [C]                     │
│                                 │
│                    [Annuler]    │
└─────────────────────────────────┘
```

- Affichée automatiquement à chaque tentative d'accès à l'onglet Paramètres.
- Non dismissible en cliquant à l'extérieur (barrière).
- Après 4 chiffres, la validation est automatique et comparée à `config.parent_pin`.
- En cas d'erreur : message « Code PIN incorrect » et effacement des 4 chiffres.
- En cas de succès : accès à l'onglet Paramètres.
- Le même widget de saisie (`PinInput`) est utilisé dans les Paramètres pour définir un **nouveau** PIN.

### Édition de membre (MemberEditDialog)

- Mode ajout ou modification.
- Champ prénom.
- Grille d'avatars (14 emojis) : clic pour sélectionner, l'avatar sélectionné est mis en évidence.
- Grille de couleurs (8 couleurs) : clic pour sélectionner, la couleur sélectionnée a une bordure noire.

### Édition de moment (MomentEditDialog)

- Mode ajout ou modification.
- Champ nom du moment.
- Sélecteur d'heure (`TimePicker`) pour l'heure de fin.

### Édition de récompense (RewardEditDialog)

- Mode ajout ou modification.
- Champ titre.
- Champ coût en étoiles, avec indication du minimum acceptable en mode modification (montant déjà contribué).
- Interrupteur « Récompense unique ».
- Interrupteur « Nécessite une note ».

---

## 8. Sources de données

Les écrans utilisent tous les services d'accès à la base SQLite. Il n'y a pas de données en dur dans les écrans.

Les services utilisés sont :

| Service | Rôle |
|---|---|
| `MemberService` | Lecture/écriture des membres |
| `MomentService` | Lecture/écriture des moments |
| `TaskService` | Lecture/écriture des tâches |
| `RewardService` | Lecture/écriture des récompenses, contributions et redemptions |
| `ConfigService` | Lecture/écriture de la configuration |
| `IcsService` | Synchronisation ICS : alimente `tasks` et journalise dans `sync_errors` |

Chaque écran a une méthode `_loadData()` qui charge les données nécessaires depuis la base et met à jour l'état local.

> `IcsService` n'est pas appelé directement par les écrans au chargement, mais par `app.dart` (au lancement de l'application) et par `settings_screen.dart` (bouton Synchroniser).

---

## 9. Modèles de données

### FamilyMember (`models/member.dart`)

```text
Propriétés :
- id (int?)                 : identifiant en base
- name (String)             : prénom du membre
- avatar (String)           : emoji utilisé comme avatar
- color (Color)             : couleur associée
- stars (int)               : solde d'étoiles
- tasks (List<TaskItem>)    : liste des tâches
- pause (bool)              : membre en pause / vacances
```

### TaskItem (`models/task.dart`)

```text
Propriétés :
- id (int?)                 : identifiant en base
- title (String)            : titre de la tâche
- stars (int)               : étoiles gagnées
- momentId (int?)           : identifiant du moment en base
- moment (String?)          : nom du moment (calculé à l'affichage)
- description (String?)     : description optionnelle
- completed (bool)          : tâche terminée
- taskDate (String?)        : date de la tâche
- taskTime (String?)        : heure de la tâche (HH:MM)
```

### SyncError (`models/sync_error.dart`)

```text
Propriétés :
- id (int?)                 : identifiant en base
- eventTitle (String)       : titre de l'événement ICS en erreur
- errorMessage (String)     : message décrivant le problème
- createdAt (String)        : date et heure ISO de détection
```

### Reward (`services/reward_service.dart`)

```text
Propriétés :
- id (int?)                 : identifiant en base
- title (String)            : titre de la récompense
- cost (int)                : coût en étoiles
- uniqueReward (bool)       : récompense unique
- requiresNote (bool)       : nécessite une note
- active (bool)             : visible ou masquée
```

### RewardContribution (`services/reward_service.dart`)

```text
Propriétés :
- id (int?)                 : identifiant en base
- rewardId (int)            : identifiant de la récompense
- memberId (int)            : identifiant du membre
- stars (int)               : montant contribué
- redemptionId (int?)       : redemption associée, ou null si non consommée
```

### Redemption (`services/reward_service.dart`)

```text
Propriétés :
- id (int?)                 : identifiant en base
- rewardId (int)            : identifiant de la récompense
- stars (int)               : coût payé
- note (String?)            : note éventuelle
- createdAt (String)        : date et heure d'obtention
```

---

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

### Synchronisation ICS

- La synchronisation **au lancement** est déclenchée à l'ouverture de l'application si `family_configured = 1` et si une URL ICS est renseignée.
- La synchronisation **manuelle** est déclenchée par le bouton Synchroniser dans Paramètres.
- Il n'existe **aucune synchronisation périodique**.
- Les tâches non terminées du jour sont supprimées puis recréées depuis les événements ICS.
- Les tâches terminées sont figées et ne sont pas modifiées.
- Le statut de la dernière synchronisation est stocké dans `config.last_sync_*` et affiché dans Paramètres.
- Les erreurs de synchronisation sont journalisées dans `sync_errors` et consultables via « Voir le détail ».

---

## 11. État actuel

| Élément | Statut |
|---|---|
| Écran Tâches | 🟢 Fonctionnel (base SQLite) |
| Écran Réjouissances | 🟢 Fonctionnel (base SQLite) |
| Écran Paramètres | 🟢 Fonctionnel (base SQLite) |
| Navigation (menu + tiroir) | 🟢 Fonctionnelle |
| Protection PIN de l'onglet Paramètres | 🟢 Fonctionnelle |
| Header centralisé et responsive | 🟢 Fonctionnel |
| Menu responsive (hauteur) | 🟢 Fonctionnel |
| Affichage adaptatif des colonnes | 🟢 Fonctionnel |
| Marges centrées (Réjouissances, Paramètres) | 🟢 Fonctionnelles |
| Section « État de la famille » | 🟢 Fonctionnelle |
| Aide ICS dépliable | 🟢 Fonctionnelle |
| Popup Bravo ! | 🟢 Fonctionnelle |
| Popup Étoiles empruntées | 🟢 Fonctionnelle |
| Popup Contribution avec pavé numérique | 🟢 Fonctionnelle |
| Popup Note (récompense) | 🟢 Fonctionnelle |
| Popups d'édition (membre, moment, récompense) | 🟢 Fonctionnelles |
| Saisie PIN | 🟢 Fonctionnelle |
| Messages d'encouragement (5 champs) | 🟢 Fonctionnels |
| Gestion des moments (doublons, déplacement) | 🟢 Fonctionnelle |
| Suppression conditionnelle des membres | 🟢 Fonctionnelle |
| Limite configurable du nombre de réjouissances | 🟢 Fonctionnelle |
| Réglage « Étoiles par défaut » | 🟢 Fonctionnel |
| Statut de synchronisation + journal des erreurs | 🟢 Fonctionnels |
| Connexion base de données | 🟢 Effectuée |
| Synchronisation ICS | 🟢 Fonctionnelle (manuelle + au lancement) |
| Synchronisation ICS périodique | ⚪ Non implémentée |
| Pull-to-refresh sur l'écran Tâches | ⚪ Non implémenté |