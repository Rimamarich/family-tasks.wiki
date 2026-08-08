Structure de la base V1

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
└── moment_id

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

Logique générale

members
Contient les membres de la famille et leur solde actuel d'étoiles.

moments
Définit les moments de la journée auxquels les tâches sont associées. Une tâche référence un moment plutôt qu'une heure directement.

tasks
Définit les tâches à réaliser. Une tâche appartient à un membre et rapporte un nombre défini d'étoiles lorsqu'elle est accomplie.

rewards
Définit les récompenses disponibles. cost indique le nombre d'étoiles nécessaires. unique indique si elle ne peut être obtenue qu'une seule fois. requires_note indique si une note doit être demandée lors de son obtention.

reward_contributions
Enregistre les étoiles que chaque membre apporte à une récompense. Plusieurs membres peuvent donc financer ensemble la même récompense.

redemptions
Enregistre les récompenses effectivement obtenues. stars conserve le coût réellement payé au moment de l'obtention, afin de garder une trace historique indépendante des contributions en cours.

Exemple

Une récompense coûte 20 ⭐ :

reward_contributions

Léa   → 8 ⭐
Paul  → 7 ⭐
Léa   → 5 ⭐

Total actuel : 20 ⭐

La récompense est alors obtenue et une redemption est créée :

redemptions

reward_id : 3
stars     : 20
note      : "Léa choisit le film"
created_at: ...

La distinction est importante :

reward_contributions
        ↓
   financement
     en cours

redemptions
        ↓
   obtention
      terminée
