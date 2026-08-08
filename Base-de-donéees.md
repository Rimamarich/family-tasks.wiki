Base de données V1

1. Objectif

La base de données de Family Tasks V1 doit rester volontairement simple.

Elle doit permettre de gérer :

- les membres de la famille ;
- les tâches quotidiennes ;
- les moments de la journée ;
- les étoiles gagnées ;
- les récompenses ;
- les contributions de plusieurs membres à une récompense ;
- les récompenses effectivement obtenues ;
- les paramètres globaux nécessaires au fonctionnement de l'application.

La base est locale et utilise SQLite.

Le principe général est :

«Ne créer une donnée ou une table que lorsqu'un besoin réel de la V1 le justifie.»

---

2. Schéma général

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
├── title
├── member_id
├── stars
├── completed
├── moment_id
└── task_date

rewards
├── id
├── title
├── cost
├── unique
└── requires_note

reward_contributions
├── id
├── reward_id
├── member_id
└── stars

redemptions
├── id
├── reward_id
├── stars
├── note
└── created_at

config
├── parent_pin
└── ics_url

---

3. Table "members"

Représente les membres de la famille.

members
├── id
├── name
├── avatar
├── stars
├── color
└── pause

Champs

Champ| Rôle
"id"| Identifiant unique du membre
"name"| Nom affiché
"avatar"| Avatar choisi par le membre
"stars"| Solde actuel d'étoiles
"color"| Couleur associée au membre
"pause"| Indique si le membre est temporairement en pause / vacances

Règles

Les membres peuvent modifier :

- leur avatar ;
- leur couleur.

Les parents peuvent modifier :

- la mise en pause / vacances d'un membre.

"stars" représente uniquement le solde actuel.

La V1 ne possède pas encore de table retraçant toutes les opérations sur les étoiles.

---

4. Table "moments"

Représente les moments de la journée utilisés pour organiser les tâches.

moments
├── id
├── name
└── heure_de_fin

Champs

Champ| Rôle
"id"| Identifiant unique
"name"| Nom du moment
"heure_de_fin"| Heure de fin du moment

Exemples :

Matin       → 09:00
Midi        → 14:00
Après-midi  → 18:00
Soir        → 21:00

Une tâche appartient à un moment grâce à "tasks.moment_id".

Les parents peuvent :

- ajouter un moment ;
- modifier un moment ;
- supprimer un moment.

---

5. Table "tasks"

Représente les occurrences concrètes des tâches.

tasks
├── id
├── title
├── member_id
├── stars
├── completed
├── moment_id
└── task_date

Principe fondamental

Une ligne de "tasks" correspond à une tâche pour une date donnée.

Une tâche répétée dans l'agenda doit donc générer une nouvelle ligne pour chaque occurrence.

Exemple

Si l'agenda contient :

Ranger la chambre
Tous les jours

la synchronisation doit produire :

12 août → Ranger la chambre
13 août → Ranger la chambre
14 août → Ranger la chambre
15 août → Ranger la chambre
...

Il ne faut pas réutiliser une seule ligne en changeant son état.

Chaque occurrence est indépendante.

Champs

Champ| Rôle
"id"| Identifiant unique de l'occurrence
"title"| Titre de la tâche
"member_id"| Membre auquel la tâche est attribuée
"stars"| Nombre d'étoiles gagnées lors de la validation
"completed"| Indique si cette occurrence a été validée
"moment_id"| Moment de la journée associé
"task_date"| Date à laquelle la tâche est prévue

Validation

Lorsqu'une tâche est validée :

completed : false → true

et :

members.stars += tasks.stars

Dévalidation

Si l'utilisateur s'est trompé et décoche une tâche :

completed : true → false

et :

members.stars -= tasks.stars

La validation et la dévalidation sont donc des opérations inverses.

Une tâche ne doit jamais pouvoir ajouter plusieurs fois ses étoiles à cause de clics répétés.

---

6. Synchronisation avec l'ICS

Les tâches sont alimentées par un fichier ICS.

La synchronisation doit transformer les événements de l'agenda en occurrences de tâches.

Une répétition dans l'agenda doit produire une occurrence distincte pour chaque date.

Exemple

Un événement ICS :

Ranger la chambre
RRULE = tous les jours

doit produire :

task 101 → 12 août
task 102 → 13 août
task 103 → 14 août
...

Synchronisation multiple

L'utilisateur peut appuyer plusieurs fois sur :

«Synchroniser maintenant»

La synchronisation ne doit pas créer de doublons.

Elle doit donc être capable d'identifier qu'une occurrence ICS donnée a déjà été importée.

La stratégie exacte d'identification des occurrences ICS sera définie lors de l'implémentation de la synchronisation.

Cette question ne doit pas conduire à ajouter prématurément des champs supplémentaires à "tasks".

---

7. Table "rewards"

Représente les récompenses disponibles.

rewards
├── id
├── title
├── cost
├── unique
└── requires_note

Champs

Champ| Rôle
"id"| Identifiant unique
"title"| Nom de la récompense
"cost"| Nombre d'étoiles nécessaires
"unique"| Indique si la récompense ne peut être obtenue qu'une seule fois
"requires_note"| Indique si une note doit être demandée lors de l'obtention

"unique"

unique = true

La récompense ne peut être obtenue qu'une seule fois.

unique = false

La récompense peut être obtenue plusieurs fois.

"requires_note"

requires_note = true

Une note est demandée lors de l'obtention.

Exemple :

«Léa choisit le film.»

requires_note = false

Aucune note n'est demandée.

Récompenses personnelles ou collectives

La V1 ne distingue pas dans la structure de données les récompenses personnelles et familiales.

Une récompense peut simplement être financée par plusieurs membres.

Exemple :

Choisir le film
Coût : 20 ⭐

Léa   → 8 ⭐
Paul  → 7 ⭐
Léa   → 5 ⭐

Une fois les 20 ⭐ réunies, la récompense est obtenue.

Cette approche permet également des récompenses collectives :

Pizza familiale
Coût : 20 ⭐

sans avoir besoin de créer un système complexe de bénéficiaires.

---

8. Table "reward_contributions"

Enregistre les contributions des membres au financement d'une récompense.

reward_contributions
├── id
├── reward_id
├── member_id
└── stars

Cette table permet une relation plusieurs-à-plusieurs entre "members" et "rewards".

Exemple

Léa  → récompense 3 → 8 ⭐
Paul → récompense 3 → 7 ⭐
Léa  → récompense 3 → 5 ⭐

Le total des contributions est :

8 + 7 + 5 = 20 ⭐

Si la récompense coûte 20 ⭐, elle peut être obtenue.

Rôle de la table

"reward_contributions" représente le financement en cours d'une récompense.

Elle permet de savoir :

- qui a contribué ;
- combien d'étoiles ont été apportées ;
- combien d'étoiles ont déjà été réunies.

Les étoiles correspondantes sont retirées du solde du membre lors de la contribution.

---

9. Table "redemptions"

Représente une récompense effectivement obtenue.

redemptions
├── id
├── reward_id
├── stars
├── note
└── created_at

Champs

Champ| Rôle
"id"| Identifiant unique de l'obtention
"reward_id"| Récompense obtenue
"stars"| Coût effectivement payé lors de cette obtention
"note"| Note éventuellement saisie
"created_at"| Date et heure de l'obtention

Pourquoi conserver "stars" ?

Le montant des contributions est utilisé pour calculer la progression avant l'obtention.

Une fois la récompense obtenue, "redemptions.stars" conserve une trace historique du coût de cette obtention.

On distingue donc :

reward_contributions
        ↓
financement en cours
        ↓
récompense complétée
        ↓
redemption
        ↓
obtention terminée

Exemple

Récompense :

Choisir le film
Coût : 20 ⭐

Contributions :

Léa   → 8 ⭐
Paul  → 7 ⭐
Léa   → 5 ⭐

Puis :

redemptions

reward_id : 3
stars     : 20
note      : "Léa choisit Le Roi Lion"
created_at: ...

Les contributions sont conservées pour le moment.

La conception de l'historique détaillé sera traitée ultérieurement, lorsque la fonction Historique sera réellement implémentée.

---

10. Table "config"

Contient les paramètres globaux de l'application.

config
├── parent_pin
└── ics_url

Champs

Champ| Rôle
"parent_pin"| Code permettant d'accéder aux paramètres réservés aux parents
"ics_url"| Adresse du fichier ICS utilisé pour la synchronisation

Il n'est pas nécessaire de créer une table générale de paramètres.

Les autres réglages trouvent naturellement leur place dans les tables existantes.

---

11. Page Paramètres

La page Paramètres ne nécessite donc pas une structure de données spécifique.

Accessible aux membres

Chaque membre peut modifier :

- son avatar ;
- sa couleur.

Ces données sont enregistrées dans "members".

Réservé aux parents

Les parents peuvent :

- modifier les moments de la journée ;
- ajouter des récompenses ;
- modifier des récompenses ;
- supprimer des récompenses ;
- mettre un membre en pause / vacances ;
- modifier le code PIN parent ;
- modifier l'adresse du fichier ICS ;
- lancer manuellement une synchronisation.

Le bouton Synchroniser maintenant est une action et non une donnée à stocker.

---

12. Relations entre les tables

members
   │
   ├──────────────< tasks
   │
   └──────────────< reward_contributions
                         │
                         │
                         ▼
                      rewards
                         │
                         └──────────────< redemptions

moments
   │
   └──────────────< tasks

config
   │
   └── paramètres globaux

Relations principales

tasks.member_id
    → members.id

tasks.moment_id
    → moments.id

reward_contributions.member_id
    → members.id

reward_contributions.reward_id
    → rewards.id

redemptions.reward_id
    → rewards.id

---

13. Principes de conception

Simplicité

La V1 ne doit pas contenir de tables anticipant des besoins futurs.

Par exemple, il n'y a volontairement pas encore de :

star_transactions
history
archives
users
settings complexes
services métier

Ces structures pourront être ajoutées uniquement si un besoin réel apparaît.

Solde d'étoiles

"members.stars" représente le solde actuel.

Une validation de tâche :

stars += task.stars

Une dévalidation :

stars -= task.stars

Une contribution à une récompense :

stars -= contribution.stars

Le système d'historisation des mouvements d'étoiles n'est pas prévu pour la V1.

Tâches = occurrences

Une ligne de "tasks" correspond à une occurrence concrète pour une date donnée.

Les tâches répétitives de l'ICS doivent donc être transformées en plusieurs occurrences.

Récompenses = objets disponibles

"rewards" décrit les récompenses possibles.

Les contributions et les obtentions sont gérées séparément.

---

14. Décisions importantes à préserver

Décision 1 — "children" devient "members"

Le terme "members" est utilisé car l'application concerne les membres de la famille et pas uniquement les enfants.

Décision 2 — pas de système de bénéficiaires complexe

Une récompense peut être financée par plusieurs membres.

La V1 ne crée pas de système spécifique pour déterminer automatiquement un bénéficiaire individuel ou familial.

Une note peut être demandée lors de l'obtention si une précision est nécessaire.

Décision 3 — conservation des contributions

Les "reward_contributions" ne sont pas supprimées immédiatement après l'obtention d'une récompense.

La gestion précise de leur archivage sera décidée lors de l'implémentation de la fonction Historique.

Décision 4 — pas d'historique complet des étoiles

Le solde actuel est conservé directement dans "members.stars".

Un historique détaillé des mouvements sera ajouté uniquement si et quand la fonctionnalité Historique le nécessite.

Décision 5 — SQLite

SQLite est utilisé comme base locale car il correspond au besoin d'une application simple, locale et hors ligne.

---

15. État du modèle

Le modèle est considéré comme structure de référence pour la V1, sous réserve des détails techniques d'implémentation de la synchronisation ICS.

7 tables

members
moments
tasks
rewards
reward_contributions
redemptions
config

Aucune table supplémentaire ne doit être créée sans qu'un besoin fonctionnel concret de la V1 le justifie.

La prochaine étape consiste à transformer ce modèle conceptuel en schéma SQLite concret, en définissant notamment :

- les types SQLite ;
- les clés primaires ;
- les clés étrangères ;
- les valeurs par défaut ;
- les contraintes ;
- les index nécessaires ;
- les règles d'intégrité.