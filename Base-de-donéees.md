# Base de données V1 — Family Tasks

## 1. Objectif

La base de données de Family Tasks V1 doit rester volontairement simple.

Elle doit permettre de gérer :

- les membres de la famille ;
- les tâches quotidiennes provenant du fichier ICS ;
- les moments de la journée ;
- les étoiles gagnées ;
- les récompenses ;
- les contributions de plusieurs membres à une récompense ;
- les récompenses effectivement obtenues ;
- les erreurs de synchronisation ;
- les paramètres globaux nécessaires au fonctionnement de l'application.

La base de données est locale et utilise SQLite.

Principe général :

> Construire la plus petite base de données réellement nécessaire au fonctionnement de la V1.

Aucune structure supplémentaire ne doit être créée uniquement pour anticiper des besoins futurs.

---

## 2. Schéma général

```text
members
├── id
├── name
├── avatar
├── stars
├── color
└── pause

moments
├── id
├── name
└── heure_de_fin

tasks
├── id
├── ics_uid
├── title
├── description
├── member_id
├── stars
├── completed
├── moment_id
├── task_date
└── task_time

rewards
├── id
├── title
├── cost
├── unique_reward
├── requires_note
└── active

reward_contributions
├── id
├── reward_id
├── member_id
├── stars
└── redemption_id

redemptions
├── id
├── reward_id
├── stars
├── note
└── created_at

config
├── id
├── parent_pin
├── ics_url
├── max_obtenues
├── max_obtenues_limit
├── default_stars
├── family_configured
├── last_sync_at
├── last_sync_status
├── last_sync_message
├── message_1
├── message_2
├── message_3
├── message_4
└── message_5

sync_errors
├── id
├── event_title
├── error_message
└── created_at
```

La base comporte actuellement **8 tables** :

- `members`
- `moments`
- `tasks`
- `rewards`
- `reward_contributions`
- `redemptions`
- `config`
- `sync_errors`

---

## 3. Table `members`

Représente les membres de la famille.

```text
members
├── id
├── name
├── avatar
├── stars
├── color
└── pause
```

### Champs

| Champ | Rôle |
|---|---|
| `id` | Identifiant unique du membre |
| `name` | Nom affiché |
| `avatar` | Identifiant d'un avatar prédéfini |
| `stars` | Solde actuel d'étoiles |
| `color` | Couleur associée au membre |
| `pause` | Indique si le membre est actuellement en pause / vacances |

> Un membre en pause est exclu des tâches du jour et n'est plus ciblé
> par la synchronisation ICS.

---

## 4. Table `moments`

Représente les différents moments de la journée.

```text
moments
├── id
├── name
└── heure_de_fin
```

Les moments sont utilisés pour organiser les tâches dans la journée.

Jeu de données V1 par défaut :

- Matin → 10:30
- Temps de midi → 13:00
- Après-midi → 18:00
- Soirée → 19:30
- Fin de soirée → 21:30

Chaque moment doit avoir une heure de fin **unique**.

> ⚠️ Règle applicative, non contrainte par SQLite. Les moments sont
> triés par heure de fin croissante.

---

## 5. Table `tasks`

Représente les occurrences concrètes des tâches provenant de l'ICS.

```text
tasks
├── id
├── ics_uid
├── title
├── description
├── member_id
├── stars
├── completed
├── moment_id
├── task_date
└── task_time
```

Une ligne `tasks` représente une tâche pour un membre et une date donnée.

Les tâches ne sont **pas** créées comme des modèles récurrents dans
SQLite. Les répétitions sont gérées par l'ICS.

### Champs particuliers

- `task_date` : date de la tâche, au format `YYYY-MM-DD`.
- `task_time` : heure de l'événement ICS, au format `HH:MM`. Sert au
  tri des tâches dans la colonne du membre et à affiner le calcul du
  moment courant.

### Contrainte d'unicité

```sql
UNIQUE (ics_uid, task_date, member_id)
```

Cette contrainte empêche qu'une même occurrence ICS soit importée deux
fois pour le même membre. Elle permet aussi qu'un événement destiné à
plusieurs membres produise plusieurs lignes **sans** être considéré
comme un doublon (car `member_id` diffère).

---

## 6. Table `rewards`

Représente les récompenses disponibles.

```text
rewards
├── id
├── title
├── cost
├── unique_reward
├── requires_note
└── active
```

### Champs particuliers

**`unique_reward`**
Indique si la récompense ne peut être obtenue qu'une seule fois.

**`requires_note`**
Indique si une note doit être fournie lorsque la récompense est obtenue.

**`active`**
Indique si la récompense est active (visible dans les disponibles) ou
masquée. Une récompense masquée n'apparaît plus dans l'écran
Réjouissances, mais son historique est conservé. Cela permet de
réactiver une récompense unique déjà obtenue sans perdre les données.

---

## 7. Table `reward_contributions`

Représente les étoiles apportées par les membres au financement d'une
récompense.

```text
reward_contributions
├── id
├── reward_id
├── member_id
├── stars
└── redemption_id
```

Une récompense peut être financée par un ou plusieurs membres.

Une contribution **non consommée** possède :

```text
redemption_id = NULL
```

Une contribution **utilisée** pour obtenir une récompense possède
l'identifiant de la redemption correspondante.

---

## 8. Table `redemptions`

Représente une récompense effectivement obtenue.

```text
redemptions
├── id
├── reward_id
├── stars
├── note
└── created_at
```

Le champ `stars` conserve le coût effectivement payé au moment de
l'obtention.

---

## 9. Table `config`

Contient les paramètres globaux nécessaires au fonctionnement de
l'application.

```text
config
├── id
├── parent_pin
├── ics_url
├── max_obtenues
├── max_obtenues_limit
├── default_stars
├── family_configured
├── last_sync_at
├── last_sync_status
├── last_sync_message
├── message_1
├── message_2
├── message_3
├── message_4
└── message_5
```

La table `config` ne peut contenir **qu'une seule ligne**.

La contrainte utilisée est :

```sql
id INTEGER PRIMARY KEY CHECK (id = 1)
```

### Champs particuliers

**`parent_pin`**
Code PIN parental à 4 chiffres. Valeur par défaut : `0000`.

**`ics_url`**
Adresse du fichier ICS à synchroniser. Vide au premier lancement.

**`max_obtenues`**
Nombre de réjouissances obtenues à afficher dans l'écran Réjouissances.
Valeur par défaut : `3`. Réglable dans les paramètres.

**`max_obtenues_limit`**
Limite maximale du réglage `max_obtenues`. Valeur par défaut : `50`.
Non modifiable dans la V1.

**`default_stars`**
Nombre d'étoiles attribuées par défaut à une tâche dont le titre ICS ne
contient pas de `#N`. Valeur par défaut : `5`. Réglable dans les
paramètres.

**`family_configured`**
Indique si la configuration familiale est terminée (`1`) ou non (`0`).
Tant que ce champ vaut `0`, la synchronisation automatique n'est pas
déclenchée.

**`last_sync_at`**
Date et heure ISO de la dernière tentative de synchronisation.

**`last_sync_status`**
Statut de la dernière synchronisation : `success`, `partial` ou
`failed`.

**`last_sync_message`**
Message explicatif du statut (nombre d'erreurs, message réseau, etc.).

**`message_1` à `message_5`**
Cinq messages d'encouragement affichés aléatoirement quand un membre
termine toutes ses tâches. Modifiables dans les paramètres.

---

## 10. Table `sync_errors`

Journalise les erreurs rencontrées lors de la dernière synchronisation
ICS.

```text
sync_errors
├── id
├── event_title
├── error_message
└── created_at
```

### Champs

| Champ | Rôle |
|---|---|
| `id` | Identifiant unique |
| `event_title` | Titre brut de l'événement ICS en erreur |
| `error_message` | Message décrivant le problème |
| `created_at` | Date et heure ISO de la détection |

### Alimentation

Alimentée par `IcsService` lorsqu'un événement ICS ne peut pas être
converti en tâche. Causes possibles :

- membre ciblé inconnu ou en pause ;
- nombre d'étoiles invalide ;
- plusieurs `#N` dans le titre ;
- aucun moment ne correspond à l'heure de l'événement ;
- aucun membre actif dans la famille.

### Cycle de vie

La table est **vidée à chaque nouvelle synchronisation** (au début du
traitement). Elle ne contient donc que les erreurs de la **dernière**
tentative.

Le contenu est consultable depuis les Paramètres via le bouton
**« Voir le détail »** du bloc de statut de synchronisation.

> Aucune clé étrangère : la table est indépendante du reste du schéma.

---

## 11. Paramètres de l'application

La page Paramètres ne nécessite pas une table spécifique.

### Membres

Les membres peuvent modifier :

- leur avatar ;
- leur couleur.

Ces informations sont stockées dans `members`.

### Parents

Les parents peuvent :

- modifier les moments de la journée ;
- ajouter, modifier, supprimer des récompenses ;
- activer ou masquer une récompense ;
- mettre les membres en pause / vacances ;
- modifier le code PIN ;
- modifier l'adresse du fichier ICS ;
- lancer une synchronisation manuelle ;
- activer / désactiver la configuration familiale ;
- modifier le nombre de réjouissances obtenues affichées ;
- modifier le nombre d'étoiles par défaut ;
- modifier les 5 messages d'encouragement.

Le bouton **Synchroniser** est une action, non une donnée.

---

## 12. Relations entre les tables

```text
┌──────────────┐
│   members    │
│──────────────│
│ id           │
│ name         │
│ avatar       │
│ stars        │
│ color        │
│ pause        │
└──────┬───────┘
       │
┌──────┴──────────────────┐
│                         │
▼                         ▼
┌──────────────┐   ┌──────────────────────┐
│    tasks     │   │ reward_contributions │
└──────┬───────┘   └──────────┬───────────┘
       │                      │
       ▼                      ▼
┌──────────────┐   ┌──────────────┐
│   moments    │   │   rewards    │
└──────────────┘   └──────┬───────┘
                          │
                          ▼
                   ┌──────────────┐
                   │  redemptions │
                   └──────────────┘

┌──────────────┐
│    config    │
└──────────────┘

┌──────────────┐
│ sync_errors  │
└──────────────┘
```

### Clés étrangères

```text
tasks.member_id                → members.id
tasks.moment_id                → moments.id
reward_contributions.member_id → members.id
reward_contributions.reward_id → rewards.id
reward_contributions.redemption_id → redemptions.id
redemptions.reward_id          → rewards.id
```

`config` et `sync_errors` sont **indépendantes** (aucune clé étrangère).

---

## 13. Principes d'intégrité

La base doit empêcher autant que possible les données incohérentes.

Exemples :

- une tâche ne peut pas référencer un membre inexistant ;
- une tâche ne peut pas référencer un moment inexistant ;
- une contribution ne peut pas référencer une récompense inexistante ;
- une contribution ne peut pas référencer un membre inexistant ;
- une contribution ne peut pas référencer une redemption inexistante ;
- une redemption ne peut pas référencer une récompense inexistante ;
- la configuration est limitée à une seule ligne ;
- une occurrence ICS ne peut pas créer deux tâches pour le même membre ;
- deux moments ne peuvent pas avoir la même heure de fin (règle applicative, non contrainte SQL).

Les contraintes SQLite doivent être utilisées pour protéger ces règles lorsque cela est possible.

Les clés étrangères doivent être activées sur chaque connexion SQLite :

```sql
PRAGMA foreign_keys = ON;
```

---

## 14. Ce qui n'existe volontairement pas en V1

Les structures suivantes ne font pas partie du modèle actuel :

```text
star_transactions
history
task_templates
recurring_tasks
beneficiaries
reward_types
family_rewards
user_accounts
settings
```

### Pourquoi ?

Parce que :

- les tâches récurrentes sont gérées par l'ICS ;
- les tâches sont des occurrences importées ;
- les récompenses ne sont pas catégorisées personnel / collectif ;
- le solde d'étoiles est directement dans `members` ;
- l'historique général des tâches et des mouvements d'étoiles n'est pas implémenté dans la V1 ;
- les redemptions et contributions nécessaires au fonctionnement des récompenses sont toutefois conservées ;
- les paramètres sont répartis dans les tables concernées ou dans `config`.

Aucune structure supplémentaire ne doit être ajoutée sans besoin fonctionnel démontré.

---

## 15. Architecture fonctionnelle de la synchronisation

La synchronisation est responsable de transformer les événements ICS en
données `tasks`.

```text
FICHIER ICS
    │
    ▼
Lecture des événements
    │
    ▼
Lecture des informations propres à Family Tasks
    │
    ┌──────────┼──────────┐
    │          │          │
    ▼          ▼          ▼
membres    étoiles    autres données
    │
    ▼
détermination des destinataires
    │
    ▼
création / mise à jour des occurrences
    │
    ▼
tasks
```

### Règle des destinataires

- `@Marie` → une tâche pour Marie.
- `@Marie @Mimi` → deux tâches indépendantes.
- Aucun `@membre` → une tâche pour chaque membre de la famille (hors
  membres en pause).

### Règle des étoiles

- `#N` dans le titre → la tâche vaut `N` étoiles.
- Pas de `#N` → la tâche vaut `config.default_stars`.

---

## 16. Règle des répétitions

Un événement répété dans l'ICS produit une occurrence distincte pour chaque date.

Exemple :

```text
ics_uid = abc123
  2026-08-10 → occurrence 1
  2026-08-11 → occurrence 2
  2026-08-12 → occurrence 3
```

Chaque occurrence possède sa propre ligne dans `tasks`.

Les récurrences sont interprétées via le package `rrule`, à partir du
champ `RRULE` de l'événement ICS.

---

## 17. Règle anti-doublon

Une même occurrence ICS ne doit être importée qu'une seule fois pour un même membre, même si la synchronisation est lancée plusieurs fois.

L'identification unique d'une tâche repose sur :

```text
ics_uid + task_date + member_id
```

Cette règle est également protégée directement par SQLite :

```sql
UNIQUE (ics_uid, task_date, member_id)
```

Ainsi, un événement destiné à plusieurs membres peut produire plusieurs lignes sans être considéré comme un doublon.

---

## 18. Règle de resynchronisation

La synchronisation peut rencontrer une tâche qui existe déjà dans SQLite.

### Tâche non terminée

Si la tâche n'est pas terminée :

```text
completed = 0
```

les informations provenant de l'ICS peuvent être actualisées.

Cela permet notamment de prendre en compte une modification du :

- titre ;
- descriptif ;
- nombre d'étoiles ;
- moment ;
- ou autre donnée issue de l'événement ICS.

En pratique, la synchronisation supprime d'abord toutes les tâches
**non terminées** de la date du jour, puis les recrée à partir des
événements ICS.

### Tâche terminée

Si la tâche est déjà terminée :

```text
completed = 1
```

elle est considérée comme figée.

Une synchronisation ultérieure ne doit pas modifier cette tâche.

Cette règle évite qu'une modification ultérieure du fichier ICS ne modifie rétroactivement :

- une tâche déjà validée ;
- les étoiles déjà attribuées ;
- l'état historique de la tâche.

---

## 19. Validation des tâches et étoiles

Lorsqu'une tâche est validée :

```text
tasks.completed ↓ passe à 1
        ↓
tasks.stars ↓ ajoutées au solde du membre
        ↓
members.stars
```

Lorsqu'une tâche est dévalidée, les étoiles correspondantes sont retirées du solde du membre.

La V1 ne possède pas de table `star_transactions`.

Le solde courant est directement conservé dans :

```text
members.stars
```

### Solde négatif

Un membre peut avoir un solde négatif s'il a dépensé plus d'étoiles
qu'il n'en a gagné, puis dévalidé une tâche. Dans ce cas, un message lui
explique qu'il doit regagner les étoiles empruntées. Le solde s'affiche
en rouge dans la colonne du membre.

---

## 20. Fonctionnement des récompenses

Une récompense possède un coût :

```text
rewards.cost
```

Elle peut être financée par un ou plusieurs membres.

Les contributions sont enregistrées dans :

```text
reward_contributions
```

Exemple :

```text
Marie   → 5 étoiles
Mimi    → 7 étoiles
Alex    → 8 étoiles
Total   → 20 étoiles
```

Une fois la récompense obtenue, les contributions utilisées sont associées à la redemption :

```text
reward_contributions.redemption_id
        ↓
redemptions.id
```

Les contributions non consommées conservent :

```text
redemption_id = NULL
```

### Modification du coût d'une récompense

Le coût d'une récompense ne peut pas être modifié en dessous du montant déjà contribué. Si le nouveau coût égale exactement le montant contribué, la récompense passe automatiquement en « obtenue ».

### Réactivation

Une récompense unique obtenue peut être réactivée dans les paramètres : elle redevient visible dans les disponibles, tout en conservant son historique.

---

## 21. Décisions de conception validées

Les décisions suivantes constituent la référence V1.

- La base de données est SQLite.
- Les membres sont appelés `members`, pas `children`.
- Les tâches proviennent exclusivement de l'ICS.
- Une ligne `tasks` représente une occurrence concrète.
- Une tâche possède un titre et éventuellement une description.
- Une occurrence possède une date (`task_date`) et une heure (`task_time`).
- Les événements ICS répétitifs produisent une nouvelle tâche pour chaque occurrence.
- Plusieurs membres dans un événement produisent plusieurs tâches indépendantes.
- Aucun membre dans un événement signifie que la tâche concerne tous les membres actifs.
- Les étoiles d'une tâche sont définies par l'ICS, ou par `config.default_stars` à défaut.
- La validation ajoute les étoiles au solde du membre.
- La dévalidation retire les étoiles.
- Les récompenses ne sont pas classées personnelles ou collectives.
- Plusieurs membres peuvent contribuer à une même récompense.
- Les contributions sont conservées.
- Une contribution non consommée possède `redemption_id = NULL`.
- Une contribution consommée est associée à la redemption correspondante.
- `redemptions` représente une récompense effectivement obtenue.
- Le coût payé est conservé dans `redemptions.stars`.
- L'historique général des tâches et des mouvements d'étoiles n'est pas implémenté dans la V1.
- `config` contient une seule ligne.
- Les avatars sont des identifiants d'images prédéfinies intégrées à l'application.
- Une occurrence ICS est unique pour un membre selon `(ics_uid, task_date, member_id)`.
- Une tâche non terminée peut être actualisée lors d'une synchronisation ICS.
- Une tâche terminée est considérée comme figée lors des synchronisations suivantes.
- Les clés étrangères SQLite sont activées avec `PRAGMA foreign_keys = ON`.
- Aucun système supplémentaire ne doit être ajouté sans besoin fonctionnel démontré.
- Une récompense peut être active ou masquée (`rewards.active`).
- Une récompense masquée n'apparaît pas dans les disponibles mais son historique est conservé.
- Le nombre de réjouissances affichées est configurable dans `config.max_obtenues`.
- La limite maximale de ce réglage est dans `config.max_obtenues_limit`.
- Cinq messages d'encouragement sont stockés dans `config.message_1` à `config.message_5`.
- Le nombre d'étoiles par défaut est stocké dans `config.default_stars`.
- L'état de configuration de la famille est stocké dans `config.family_configured`.
- L'historique de la dernière synchronisation est stocké dans `config.last_sync_*`.
- Les erreurs de la dernière synchronisation sont journalisées dans `sync_errors`.
- Le solde d'étoiles peut devenir négatif si un membre a dépensé plus qu'il n'a gagné.
- Le coût d'une récompense ne peut pas être modifié en dessous du montant déjà contribué.
- Deux moments ne peuvent pas avoir la même heure de fin.

---

## 22. Schéma SQL de référence

Le schéma SQLite V1 de référence est conservé dans :

```text
database/schema.sql
```

Il est actuellement :

```sql
CREATE TABLE members (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  avatar TEXT NOT NULL,
  stars INTEGER NOT NULL DEFAULT 0,
  color TEXT NOT NULL,
  pause INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE moments (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  heure_de_fin TEXT NOT NULL
);

CREATE TABLE tasks (
  id INTEGER PRIMARY KEY,
  ics_uid TEXT NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  member_id INTEGER NOT NULL,
  stars INTEGER NOT NULL DEFAULT 0,
  completed INTEGER NOT NULL DEFAULT 0,
  moment_id INTEGER NOT NULL,
  task_date TEXT NOT NULL,
  task_time TEXT,

  FOREIGN KEY (member_id) REFERENCES members(id),
  FOREIGN KEY (moment_id) REFERENCES moments(id),

  UNIQUE (ics_uid, task_date, member_id)
);

CREATE TABLE rewards (
  id INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  cost INTEGER NOT NULL,
  unique_reward INTEGER NOT NULL DEFAULT 0,
  requires_note INTEGER NOT NULL DEFAULT 0,
  active INTEGER NOT NULL DEFAULT 1
);

CREATE TABLE redemptions (
  id INTEGER PRIMARY KEY,
  reward_id INTEGER NOT NULL,
  stars INTEGER NOT NULL,
  note TEXT,
  created_at TEXT NOT NULL,

  FOREIGN KEY (reward_id) REFERENCES rewards(id)
);

CREATE TABLE reward_contributions (
  id INTEGER PRIMARY KEY,
  reward_id INTEGER NOT NULL,
  member_id INTEGER NOT NULL,
  stars INTEGER NOT NULL,
  redemption_id INTEGER,

  FOREIGN KEY (reward_id) REFERENCES rewards(id),
  FOREIGN KEY (member_id) REFERENCES members(id),
  FOREIGN KEY (redemption_id) REFERENCES redemptions(id)
);

CREATE TABLE config (
  id INTEGER PRIMARY KEY CHECK (id = 1),
  parent_pin TEXT NOT NULL,
  ics_url TEXT NOT NULL,
  max_obtenues INTEGER NOT NULL DEFAULT 3,
  max_obtenues_limit INTEGER NOT NULL DEFAULT 50,
  default_stars INTEGER NOT NULL DEFAULT 5,
  family_configured INTEGER NOT NULL DEFAULT 0,
  last_sync_at TEXT,
  last_sync_status TEXT,
  last_sync_message TEXT,
  message_1 TEXT NOT NULL DEFAULT 'Tu es un champion ! 🏆',
  message_2 TEXT NOT NULL DEFAULT 'Quelle journée productive ! 🌟',
  message_3 TEXT NOT NULL DEFAULT 'Tu peux être fier de toi ! 💪',
  message_4 TEXT NOT NULL DEFAULT 'Bravo, continue comme ça ! 🎉',
  message_5 TEXT NOT NULL DEFAULT 'Tu as assuré aujourd''hui ! ⭐'
);

CREATE TABLE sync_errors (
  id INTEGER PRIMARY KEY,
  event_title TEXT NOT NULL,
  error_message TEXT NOT NULL,
  created_at TEXT NOT NULL
);
```

> Les clés étrangères sont activées à l'ouverture de chaque connexion
> via `PRAGMA foreign_keys = ON` (voir `DatabaseHelper`).

---

## 23. Création et peuplement de la base

La base est créée **vide** au tout premier lancement de l'application
sur un appareil, à partir de `database/schema.sql`.

Une seule ligne est insérée automatiquement dans `config` :

```text
id                = 1
parent_pin        = '0000'
ics_url           = ''
```

**Aucune donnée de démonstration n'est injectée.**

Le peuplement réel de la base se fait **par la synchronisation ICS**,
après que l'utilisateur a :

1. ajouté les membres de la famille ;
2. défini les moments de la journée ;
3. renseigné l'adresse du fichier ICS ;
4. activé le switch « Configuration terminée ».

Tant que ces étapes ne sont pas franchies, la base ne contient
aucun membre, aucun moment, aucune tâche.

> Pour le détail du parcours de configuration, voir la page
> **Premier lancement & configuration**.

---

## 24. Vérification des données

Après une synchronisation, le contenu peut être vérifié avec SQLite.

### Comptage par table

```bash
sqlite3 family-tasks.db "
  SELECT 'members',              COUNT(*) FROM members              UNION ALL
  SELECT 'moments',              COUNT(*) FROM moments              UNION ALL
  SELECT 'tasks',                COUNT(*) FROM tasks                UNION ALL
  SELECT 'rewards',              COUNT(*) FROM rewards              UNION ALL
  SELECT 'redemptions',          COUNT(*) FROM redemptions          UNION ALL
  SELECT 'reward_contributions', COUNT(*) FROM reward_contributions UNION ALL
  SELECT 'config',               COUNT(*) FROM config               UNION ALL
  SELECT 'sync_errors',          COUNT(*) FROM sync_errors;
"
```

### Vérification des tâches

```bash
sqlite3 family-tasks.db "
  SELECT id, ics_uid, title, member_id, completed, task_date, task_time
  FROM tasks
  ORDER BY id;
"
```

Cette vérification permet de contrôler :

- les membres destinataires ;
- l'état terminé / non terminé ;
- les dates et heures ;
- les différentes occurrences ICS ;
- l'absence de doublons.

### Vérification du statut de synchronisation

```bash
sqlite3 family-tasks.db "
  SELECT last_sync_at, last_sync_status, last_sync_message
  FROM config
  WHERE id = 1;
"
```

---

## 25. État du modèle

Le modèle de données est considéré comme la référence de la V1.

```text
members
moments
tasks
rewards
reward_contributions
redemptions
config
sync_errors
```

Le modèle reste volontairement minimal.

Les éléments techniques actuellement en place sont :

```text
database/schema.sql   ↓   Schéma SQLite de référence
lib/services/*        ↓   Accès aux tables via services dédiés
lib/services/ics_service.dart
                      ↓   Alimentation de tasks et sync_errors
lib/services/database_helper.dart
                      ↓   Création de la base au premier lancement
family-tasks.db       ↓   Base SQLite générée sur l'appareil
```

La base de données V1 est en place et son peuplement est assuré par la
synchronisation ICS et le réglage des paramètres au premier lancement de l'application.