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
- les paramètres globaux nécessaires au fonctionnement de l'application.

La base de données est locale et utilise SQLite.

Principe général :

Construire la plus petite base de données réellement nécessaire au fonctionnement de la V1.

Aucune structure supplémentaire ne doit être créée uniquement pour anticiper des besoins futurs.

# 2. Schéma général

```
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
└── task_date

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
├── message_1
├── message_2
├── message_3
├── message_4
└── message_5
```

La base comporte actuellement 7 tables :

- members
- moments
- tasks
- rewards
- reward_contributions
- redemptions
- config

# 3. Table `members`

Représente les membres de la famille.

```
members
├── id
├── name
├── avatar
├── stars
├── color
└── pause
```

## Champs

| Champ | Rôle |
|---|---|
| id | Identifiant unique du membre |
| name | Nom affiché |
| avatar | Identifiant d'un avatar prédéfini |
| stars | Solde actuel d'étoiles |
| color | Couleur associée au membre |
| pause | Indique si le membre est actuellement en pause / vacances |

# 4. Table `moments`

Représente les différents moments de la journée.

```
moments
├── id
├── name
└── heure_de_fin
```

Les moments sont utilisés pour organiser les tâches dans la journée.

Jeu de données V1 :

```
Matin          → 10:30
Temps de midi  → 13:00
Après-midi     → 18:00
Soirée         → 19:30
Fin de soirée  → 21:30
```

Chaque moment doit avoir une heure de fin unique.

# 5. Table `tasks`

Représente les occurrences concrètes des tâches provenant de l'ICS.

```
tasks
├── id
├── ics_uid
├── title
├── description
├── member_id
├── stars
├── completed
├── moment_id
└── task_date
```

Une ligne `tasks` représente une tâche pour un membre et une date donnée.

Les tâches ne sont pas créées comme des modèles récurrents dans SQLite.

Les répétitions sont gérées par l'ICS.

# 6. Table `rewards`

Représente les récompenses disponibles.

```
rewards
├── id
├── title
├── cost
├── unique_reward
├── requires_note
└── active
```

## Champs particuliers

### unique_reward

Indique si la récompense ne peut être obtenue qu'une seule fois.

### requires_note

Indique si une note doit être fournie lorsque la récompense est obtenue.

### active

Indique si la récompense est active (visible dans les disponibles) ou masquée. Une récompense masquée n'apparaît plus dans l'écran Réjouissances, mais son historique est conservé. Cela permet de réactiver une récompense unique déjà obtenue sans perdre les données.

# 7. Table `reward_contributions`

Représente les étoiles apportées par les membres au financement d'une récompense.

```
reward_contributions
├── id
├── reward_id
├── member_id
├── stars
└── redemption_id
```

Une récompense peut être financée par un ou plusieurs membres.

Une contribution non consommée possède :

```
redemption_id = NULL
```

Une contribution utilisée pour obtenir une récompense possède l'identifiant de la redemption correspondante.

# 8. Table `redemptions`

Représente une récompense effectivement obtenue.

```
redemptions
├── id
├── reward_id
├── stars
├── note
└── created_at
```

Le champ `stars` conserve le coût effectivement payé au moment de l'obtention.

# 9. Table `config`

Contient les paramètres globaux nécessaires au fonctionnement de l'application.

```
config
├── id
├── parent_pin
├── ics_url
├── max_obtenues
├── max_obtenues_limit
├── message_1
├── message_2
├── message_3
├── message_4
└── message_5
```

La table `config` ne peut contenir qu'une seule ligne.

La contrainte utilisée est :

```sql
id INTEGER PRIMARY KEY CHECK (id = 1)
```

## Champs particuliers

### max_obtenues

Nombre de réjouissances obtenues à afficher dans l'écran Réjouissances. Valeur par défaut : 3. Réglable dans les paramètres.

### max_obtenues_limit

Limite maximale du réglage `max_obtenues`. Valeur par défaut : 50. Non modifiable dans la V1.

### message_1 à message_5

Cinq messages d'encouragement affichés aléatoirement quand un membre termine toutes ses tâches. Modifiables dans les paramètres.

# 10. Paramètres de l'application

La page Paramètres ne nécessite pas une table spécifique.

## Membres

Les membres peuvent modifier :

- leur avatar ;
- leur couleur.

Ces informations sont stockées dans `members`.

## Parents

Les parents peuvent :

- modifier les moments de la journée ;
- ajouter des récompenses ;
- modifier des récompenses ;
- supprimer des récompenses ;
- mettre les membres en pause / vacances ;
- modifier le code PIN ;
- modifier l'adresse du fichier ICS ;
- lancer une synchronisation manuelle.

Le bouton Synchroniser maintenant est une action et non une donnée.

# 11. Relations entre les tables

```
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
                  ┌─────────────┴─────────────┐
                  │                           │
                  ▼                           ▼
          ┌──────────────┐          ┌──────────────────────┐
          │    tasks     │          │ reward_contributions │
          └──────┬───────┘          └──────────┬───────────┘
                 │                             │
                 ▼                             ▼
          ┌──────────────┐              ┌──────────────┐
          │   moments    │              │   rewards    │
          └──────────────┘              └──────┬───────┘
                                               │
                                               ▼
                                        ┌──────────────┐
                                        │ redemptions  │
                                        └──────────────┘
      ┌──────────────┐
      │    config    │
      └──────────────┘
```

## Clés étrangères

```
tasks.member_id
    → members.id

tasks.moment_id
    → moments.id

reward_contributions.member_id
    → members.id

reward_contributions.reward_id
    → rewards.id

reward_contributions.redemption_id
    → redemptions.id

redemptions.reward_id
    → rewards.id
```

# 12. Principes d'intégrité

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

# 13. Ce qui n'existe volontairement pas en V1

Les structures suivantes ne font pas partie du modèle actuel :

```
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

## Pourquoi ?

Parce que :

- les tâches récurrentes sont gérées par l'ICS ;
- les tâches sont des occurrences importées ;
- les récompenses ne sont pas catégorisées personnel / collectif ;
- le solde d'étoiles est directement dans `members` ;
- l'historique général des tâches et des mouvements d'étoiles n'est pas implémenté dans la V1 ;
- les redemptions et contributions nécessaires au fonctionnement des récompenses sont toutefois conservées ;
- les paramètres sont répartis dans les tables concernées ou dans `config`.

Aucune structure supplémentaire ne doit être ajoutée sans besoin fonctionnel démontré.

# 14. Données de test V1

Les données de test sont définies dans :

```
database/seed.sql
```

Elles reproduisent les principaux cas fonctionnels nécessaires à la validation de la V1.

## Membres

```
Marie
Antoine
Mimi
Alex
```

## Moments

```
Matin          → 10:30
Temps de midi  → 13:00
Après-midi     → 18:00
Soirée         → 19:30
Fin de soirée  → 21:30
```

## Cas de tâches testés

Le jeu de données contient notamment :

- une tâche attribuée à un seul membre ;
- une tâche attribuée à plusieurs membres ;
- une tâche sans membre explicite, transformée en une tâche par membre ;
- une tâche avec description ;
- une tâche sans description ;
- des tâches terminées ;
- des tâches non terminées ;
- deux occurrences du même événement ICS à des dates différentes ;
- différentes valeurs d'étoiles.

Les tâches principales utilisent la date du jour au moment de la génération des données, afin que le jeu de données reste pertinent lorsque la base est reconstruite.

Une occurrence supplémentaire est conservée à la date suivante afin de permettre de tester le comportement des occurrences ICS sur plusieurs dates.

## Cas de récompenses testés

Le jeu de données contient notamment :

- une récompense unique ;
- une récompense réutilisable ;
- une récompense nécessitant une note ;
- une récompense ne nécessitant pas de note ;
- une récompense financée par plusieurs membres ;
- une récompense déjà obtenue ;
- une récompense partiellement financée ;
- des contributions encore disponibles ;
- des contributions déjà consommées par une redemption.

Le jeu de données constitue un jeu de test fonctionnel, et non des données réelles de la famille.

# 15. Architecture fonctionnelle de la synchronisation

La synchronisation est responsable de transformer les événements ICS en données `tasks`.

```
                FICHIER ICS
                     │
                     ▼
              Lecture des événements
                     │
                     ▼
           Lecture des informations
           propres à Family Tasks
                     │
          ┌──────────┼──────────┐
          │          │          │
          ▼          ▼          ▼
       membres    étoiles    autres données
          │
          ▼
    détermination
    des destinataires
          │
          ▼
     création / mise à jour
     des occurrences
          │
          ▼
         tasks
```

## Règle des destinataires

```
@Marie

→ une tâche pour Marie.
```

```
@Marie @Mimi

→ deux tâches indépendantes.
```

```
Aucun @membre :

→ une tâche pour chaque membre de la famille.
```

# 16. Règle des répétitions

Un événement répété dans l'ICS produit une occurrence distincte pour chaque date.

Exemple :

```
ics_uid = abc123

2026-08-10 → occurrence 1
2026-08-11 → occurrence 2
2026-08-12 → occurrence 3
```

Chaque occurrence possède sa propre ligne dans `tasks`.

# 17. Règle anti-doublon

Une même occurrence ICS ne doit être importée qu'une seule fois pour un même membre, même si la synchronisation est lancée plusieurs fois.

L'identification unique d'une tâche repose sur :

```
ics_uid + task_date + member_id
```

Cette règle est également protégée directement par SQLite :

```sql
UNIQUE (ics_uid, task_date, member_id)
```

Ainsi, un événement destiné à plusieurs membres peut produire plusieurs lignes sans être considéré comme un doublon.

# 18. Règle de resynchronisation

La synchronisation peut rencontrer une tâche qui existe déjà dans SQLite.

## Tâche non terminée

Si la tâche n'est pas terminée :

```
completed = 0
```

les informations provenant de l'ICS peuvent être actualisées.

Cela permet notamment de prendre en compte une modification du :

- titre ;
- descriptif ;
- nombre d'étoiles ;
- moment ;
- ou autre donnée issue de l'événement ICS.

## Tâche terminée

Si la tâche est déjà terminée :

```
completed = 1
```

elle est considérée comme figée.

Une synchronisation ultérieure ne doit pas modifier cette tâche.

Cette règle évite qu'une modification ultérieure du fichier ICS ne modifie rétroactivement :

- une tâche déjà validée ;
- les étoiles déjà attribuées ;
- l'état historique de la tâche.

# 19. Validation des tâches et étoiles

Lorsqu'une tâche est validée :

```
tasks.completed
    ↓
passe à 1
    ↓
tasks.stars
    ↓
ajoutées au solde du membre
    ↓
members.stars
```

Lorsqu'une tâche est dévalidée, les étoiles correspondantes sont retirées du solde du membre.

La V1 ne possède pas de table `star_transactions`.

Le solde courant est directement conservé dans :

```
members.stars
```

## Solde négatif

Un membre peut avoir un solde négatif s'il a dépensé plus d'étoiles qu'il n'en a gagné, puis dévalidé une tâche. Dans ce cas, un message lui explique qu'il doit regagner les étoiles empruntées. Le solde s'affiche en rouge dans la colonne du membre.

# 20. Fonctionnement des récompenses

Une récompense possède un coût :

```
rewards.cost
```

Elle peut être financée par un ou plusieurs membres.

Les contributions sont enregistrées dans :

```
reward_contributions
```

Exemple :

```
Marie → 5 étoiles
Mimi  → 7 étoiles
Alex  → 8 étoiles

Total → 20 étoiles
```

Une fois la récompense obtenue, les contributions utilisées sont associées à la redemption :

```
reward_contributions.redemption_id
    ↓
redemptions.id
```

Les contributions non consommées conservent :

```
redemption_id = NULL
```

## Modification du coût d'une récompense

Le coût d'une récompense ne peut pas être modifié en dessous du montant déjà contribué. Si le nouveau coût égale exactement le montant contribué, la récompense passe automatiquement en « obtenue ».

## Réactivation

Une récompense unique obtenue peut être réactivée dans les paramètres : elle redevient visible dans les disponibles, tout en conservant son historique.

# 21. Décisions de conception validées

Les décisions suivantes constituent la référence V1.

- La base de données est SQLite.
- Les membres sont appelés `members`, pas `children`.
- Les tâches proviennent exclusivement de l'ICS.
- Une ligne `tasks` représente une occurrence concrète.
- Une tâche possède un titre et éventuellement une description.
- Une occurrence possède une date.
- Les événements ICS répétitifs produisent une nouvelle tâche pour chaque occurrence.
- Plusieurs membres dans un événement produisent plusieurs tâches indépendantes.
- Aucun membre dans un événement signifie que la tâche concerne tous les membres.
- Les étoiles d'une tâche sont définies par l'ICS.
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
- Le jeu de données de test est reproductible à partir de `database/seed.sql`.
- Les données de test utilisant la date de travail sont générées avec la date du jour.
- La base SQLite peut être entièrement reconstruite avec `scripts/reset-db.sh`.
- Une récompense peut être active ou masquée (`rewards.active`).
- Une récompense masquée n'apparaît pas dans les disponibles mais son historique est conservé.
- Le nombre de réjouissances affichées est configurable dans `config.max_obtenues`.
- La limite maximale de ce réglage est dans `config.max_obtenues_limit`.
- Cinq messages d'encouragement sont stockés dans `config.message_1` à `config.message_5`.
- Le solde d'étoiles peut devenir négatif si un membre a dépensé plus qu'il n'a gagné.
- Le coût d'une récompense ne peut pas être modifié en dessous du montant déjà contribué.
- Deux moments ne peuvent pas avoir la même heure de fin.

# 22. Schéma SQL de référence

Le schéma SQLite V1 de référence est conservé dans :

```
database/schema.sql
```

Il est actuellement :

```sql
PRAGMA foreign_keys = ON;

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
  message_1 TEXT NOT NULL DEFAULT 'Tu es un champion ! 🏆',
  message_2 TEXT NOT NULL DEFAULT 'Quelle journée productive ! 🌟',
  message_3 TEXT NOT NULL DEFAULT 'Tu peux être fier de toi ! 💪',
  message_4 TEXT NOT NULL DEFAULT 'Bravo, continue comme ça ! 🎉',
  message_5 TEXT NOT NULL DEFAULT 'Tu as assuré aujourd''hui ! ⭐'
);
```

# 23. Régénération de la base de données

La base SQLite peut être entièrement reconstruite à partir des fichiers sources du projet.

Les deux fichiers de référence sont :

```
database/schema.sql
database/seed.sql
```

Le script de reconstruction est :

```
scripts/reset-db.sh
```

## Fonctionnement

L'exécution de :

```bash
bash scripts/reset-db.sh
```

effectue automatiquement les opérations suivantes :

- suppression de la base SQLite existante ;
- création d'une nouvelle base ;
- exécution de `database/schema.sql` ;
- injection de `database/seed.sql` ;
- vérification que les 7 tables attendues ont été créées.

La base générée est :

```
family-tasks.db
```

Aucune suppression manuelle de fichier ou autre opération SQLite n'est nécessaire.

## Exemple

```
$ bash scripts/reset-db.sh

========================================
Family Tasks — Reset Database
========================================

→ Suppression de la base existante...
✓ Base supprimée

→ Création du schéma SQLite...
✓ Schéma créé

→ Injection des données de test...
✓ Données de test injectées

→ Vérification...
✓ Tables créées : 7

========================================
✓ BASE DE DONNÉES RECONSTRUITE
========================================

Base : /workspaces/family-tasks/family-tasks.db
```

La commande peut donc être utilisée chaque fois que l'on souhaite repartir d'une base de test propre.

## Automatisation via release.sh

Le script `scripts/release.sh` régénère automatiquement la base avant chaque build. Il n'est donc plus nécessaire de lancer manuellement `reset-db.sh` avant un build Android.

## Vérification des données

Après reconstruction, le contenu peut être vérifié avec SQLite :

```bash
sqlite3 family-tasks.db "
SELECT 'members', COUNT(*) FROM members
UNION ALL
SELECT 'moments', COUNT(*) FROM moments
UNION ALL
SELECT 'tasks', COUNT(*) FROM tasks
UNION ALL
SELECT 'rewards', COUNT(*) FROM rewards
UNION ALL
SELECT 'redemptions', COUNT(*) FROM redemptions
UNION ALL
SELECT 'reward_contributions', COUNT(*) FROM reward_contributions
UNION ALL
SELECT 'config', COUNT(*) FROM config;
"
```

Le jeu de données V1 actuel produit :

```
members|4
moments|5
tasks|10
rewards|4
redemptions|1
reward_contributions|8
config|1
```

## Vérification des tâches

Les tâches peuvent notamment être vérifiées avec :

```bash
sqlite3 family-tasks.db "
SELECT id, ics_uid, title, member_id, completed, task_date
FROM tasks
ORDER BY id;
"
```

Cette vérification permet notamment de contrôler :

- les membres destinataires ;
- l'état terminé / non terminé ;
- les dates ;
- les différentes occurrences ICS ;
- l'absence de doublons.

# 24. Reproductibilité de l'environnement de données

La combinaison suivante constitue la procédure de référence pour reconstruire les données de test :

```
database/schema.sql
database/seed.sql
scripts/reset-db.sh
```

Le fichier :

```
family-tasks.db
```

est la base SQLite générée à partir de ces éléments.

Ainsi, même si la base locale est supprimée ou corrompue, elle peut être recréée à partir du dépôt sans intervention manuelle.

La procédure est volontairement simple :

```bash
bash scripts/reset-db.sh
```

Le script est donc le point d'entrée recommandé pour repartir d'une base propre.

# 25. État du modèle

Le modèle de données est considéré comme la référence de la V1.

```
members
moments
tasks
rewards
reward_contributions
redemptions
config
```

Le modèle reste volontairement minimal.

Les éléments techniques actuellement en place sont :

```
database/schema.sql
    ↓
Schéma SQLite de référence

database/seed.sql
    ↓
Jeu de données de test reproductible

scripts/reset-db.sh
    ↓
Reconstruction automatique de la base

scripts/release.sh
    ↓
Régénération automatique + compilation APK

family-tasks.db
    ↓
Base SQLite générée
```

La base de données V1 et son jeu de données de test sont maintenant en place.