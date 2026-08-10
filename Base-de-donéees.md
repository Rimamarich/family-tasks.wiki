<h1>Base de données V1 — Family Tasks</h1>
<h2>1. Objectif</h2>
<p>La base de données de <strong>Family Tasks V1</strong> doit rester volontairement simple.</p>
<p>Elle doit permettre de gérer :</p>
<ul>
<li>les membres de la famille ;</li>
<li>les tâches quotidiennes provenant du fichier ICS ;</li>
<li>les moments de la journée ;</li>
<li>les étoiles gagnées ;</li>
<li>les récompenses ;</li>
<li>les contributions de plusieurs membres à une récompense ;</li>
<li>les récompenses effectivement obtenues ;</li>
<li>les paramètres globaux nécessaires au fonctionnement de l'application.</li>
</ul>
<p>La base de données est <strong>locale</strong> et utilise <strong>SQLite</strong>.</p>
<p>Principe général :</p>
<blockquote>
<p><strong>Construire la plus petite base de données réellement nécessaire au fonctionnement de la V1.</strong></p>
</blockquote>
<p>Aucune structure supplémentaire ne doit être créée uniquement pour anticiper des besoins futurs.</p>
<hr />
<h1>2. Schéma général</h1>
<pre><code class="language-text">members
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
└── requires_note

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
└── ics_url
</code></pre>
<p>La base comporte actuellement <strong>7 tables</strong> :</p>
<ol>
<li><code>members</code></li>
<li><code>moments</code></li>
<li><code>tasks</code></li>
<li><code>rewards</code></li>
<li><code>reward_contributions</code></li>
<li><code>redemptions</code></li>
<li><code>config</code></li>
</ol>
<hr />
<h1>3. Table <code>members</code></h1>
<p>Représente les membres de la famille.</p>
<pre><code class="language-text">members
├── id
├── name
├── avatar
├── stars
├── color
└── pause
</code></pre>
<h2>Champs</h2>

Champ | Rôle
-- | --
id | Identifiant unique du membre
name | Nom affiché
avatar | Identifiant d'un avatar prédéfini
stars | Solde actuel d'étoiles
color | Couleur associée au membre
pause | Indique si le membre est actuellement en pause / vacances


<hr />
<h1>4. Table <code>moments</code></h1>
<p>Représente les différents moments de la journée.</p>
<pre><code class="language-text">moments
├── id
├── name
└── heure_de_fin
</code></pre>
<p>Les moments sont utilisés pour organiser les tâches dans la journée.</p>
<p>Jeu de données V1 :</p>
<pre><code class="language-text">Matin          → 10:30
Temps de midi  → 13:00
Après-midi     → 18:00
Soirée         → 19:30
Fin de soirée  → 21:30
</code></pre>
<hr />
<h1>5. Table <code>tasks</code></h1>
<p>Représente les occurrences concrètes des tâches provenant de l'ICS.</p>
<pre><code class="language-text">tasks
├── id
├── ics_uid
├── title
├── description
├── member_id
├── stars
├── completed
├── moment_id
└── task_date
</code></pre>
<p>Une ligne <code>tasks</code> représente <strong>une tâche pour un membre et une date donnée</strong>.</p>
<p>Les tâches ne sont pas créées comme des modèles récurrents dans SQLite.</p>
<p>Les répétitions sont gérées par l'ICS.</p>
<hr />
<h1>6. Table <code>rewards</code></h1>
<p>Représente les récompenses disponibles.</p>
<pre><code class="language-text">rewards
├── id
├── title
├── cost
├── unique_reward
└── requires_note
</code></pre>
<h2>Champs particuliers</h2>
<h3><code>unique_reward</code></h3>
<p>Indique si la récompense ne peut être obtenue qu'une seule fois.</p>
<h3><code>requires_note</code></h3>
<p>Indique si une note doit être fournie lorsque la récompense est obtenue.</p>
<hr />
<h1>7. Table <code>reward_contributions</code></h1>
<p>Représente les étoiles apportées par les membres au financement d'une récompense.</p>
<pre><code class="language-text">reward_contributions
├── id
├── reward_id
├── member_id
├── stars
└── redemption_id
</code></pre>
<p>Une récompense peut être financée par un ou plusieurs membres.</p>
<p>Une contribution non consommée possède :</p>
<pre><code class="language-text">redemption_id = NULL
</code></pre>
<p>Une contribution utilisée pour obtenir une récompense possède l'identifiant de la <code>redemption</code> correspondante.</p>
<hr />
<h1>8. Table <code>redemptions</code></h1>
<p>Représente une récompense effectivement obtenue.</p>
<pre><code class="language-text">redemptions
├── id
├── reward_id
├── stars
├── note
└── created_at
</code></pre>
<p>Le champ <code>stars</code> conserve le coût effectivement payé au moment de l'obtention.</p>
<hr />
<h1>9. Table <code>config</code></h1>
<p>Contient les paramètres globaux nécessaires au fonctionnement de l'application.</p>
<pre><code class="language-text">config
├── id
├── parent_pin
└── ics_url
</code></pre>
<p>La table <code>config</code> ne peut contenir qu'une seule ligne.</p>
<p>La contrainte utilisée est :</p>
<pre><code class="language-sql">id INTEGER PRIMARY KEY CHECK (id = 1)
</code></pre>
<hr />
<h1>10. Paramètres de l'application</h1>
<p>La page Paramètres ne nécessite pas une table spécifique.</p>
<h2>Membres</h2>
<p>Les membres peuvent modifier :</p>
<ul>
<li>leur avatar ;</li>
<li>leur couleur.</li>
</ul>
<p>Ces informations sont stockées dans <code>members</code>.</p>
<h2>Parents</h2>
<p>Les parents peuvent :</p>
<ul>
<li>modifier les moments de la journée ;</li>
<li>ajouter des récompenses ;</li>
<li>modifier des récompenses ;</li>
<li>supprimer des récompenses ;</li>
<li>mettre les membres en pause / vacances ;</li>
<li>modifier le code PIN ;</li>
<li>modifier l'adresse du fichier ICS ;</li>
<li>lancer une synchronisation manuelle.</li>
</ul>
<p>Le bouton <strong>Synchroniser maintenant</strong> est une action et non une donnée.</p>
<hr />
<h1>11. Relations entre les tables</h1>
<pre><code class="language-text">                         ┌──────────────┐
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
</code></pre>
<h2>Clés étrangères</h2>
<pre><code class="language-text">tasks.member_id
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
</code></pre>
<hr />
<h1>12. Principes d'intégrité</h1>
<p>La base doit empêcher autant que possible les données incohérentes.</p>
<p>Exemples :</p>
<ul>
<li>une tâche ne peut pas référencer un membre inexistant ;</li>
<li>une tâche ne peut pas référencer un moment inexistant ;</li>
<li>une contribution ne peut pas référencer une récompense inexistante ;</li>
<li>une contribution ne peut pas référencer un membre inexistant ;</li>
<li>une contribution ne peut pas référencer une redemption inexistante ;</li>
<li>une redemption ne peut pas référencer une récompense inexistante ;</li>
<li>la configuration est limitée à une seule ligne ;</li>
<li>une occurrence ICS ne peut pas créer deux tâches pour le même membre.</li>
</ul>
<p>Les contraintes SQLite doivent être utilisées pour protéger ces règles lorsque cela est possible.</p>
<p>Les clés étrangères doivent être activées sur chaque connexion SQLite :</p>
<pre><code class="language-sql">PRAGMA foreign_keys = ON;
</code></pre>
<hr />
<h1>13. Ce qui n'existe volontairement pas en V1</h1>
<p>Les structures suivantes ne font pas partie du modèle actuel :</p>
<pre><code class="language-text">star_transactions
history
task_templates
recurring_tasks
beneficiaries
reward_types
family_rewards
user_accounts
settings
</code></pre>
<h2>Pourquoi ?</h2>
<p>Parce que :</p>
<ul>
<li>les tâches récurrentes sont gérées par l'ICS ;</li>
<li>les tâches sont des occurrences importées ;</li>
<li>les récompenses ne sont pas catégorisées personnel / collectif ;</li>
<li>le solde d'étoiles est directement dans <code>members</code> ;</li>
<li>l'historique général des tâches et des mouvements d'étoiles n'est pas implémenté dans la V1 ;</li>
<li>les redemptions et contributions nécessaires au fonctionnement des récompenses sont toutefois conservées ;</li>
<li>les paramètres sont répartis dans les tables concernées ou dans <code>config</code>.</li>
</ul>
<p>Aucune structure supplémentaire ne doit être ajoutée sans besoin fonctionnel démontré.</p>
<hr />
<h1>14. Données de test V1</h1>
<p>Les données de test sont définies dans :</p>
<pre><code class="language-text">database/seed.sql
</code></pre>
<p>Elles reproduisent les principaux cas fonctionnels nécessaires à la validation de la V1.</p>
<h2>Membres</h2>
<pre><code class="language-text">Marie
Antoine
Mimi
Alex
</code></pre>
<h2>Moments</h2>
<pre><code class="language-text">Matin          → 10:30
Temps de midi  → 13:00
Après-midi     → 18:00
Soirée         → 19:30
Fin de soirée  → 21:30
</code></pre>
<h2>Cas de tâches testés</h2>
<p>Le jeu de données contient notamment :</p>
<ul>
<li>une tâche attribuée à un seul membre ;</li>
<li>une tâche attribuée à plusieurs membres ;</li>
<li>une tâche sans membre explicite, transformée en une tâche par membre ;</li>
<li>une tâche avec description ;</li>
<li>une tâche sans description ;</li>
<li>des tâches terminées ;</li>
<li>des tâches non terminées ;</li>
<li>deux occurrences du même événement ICS à des dates différentes ;</li>
<li>différentes valeurs d'étoiles.</li>
</ul>
<p>Les tâches principales utilisent <strong>la date du jour au moment de la génération des données</strong>, afin que le jeu de données reste pertinent lorsque la base est reconstruite.</p>
<p>Une occurrence supplémentaire est conservée à la date suivante afin de permettre de tester le comportement des occurrences ICS sur plusieurs dates.</p>
<h2>Cas de récompenses testés</h2>
<p>Le jeu de données contient notamment :</p>
<ul>
<li>une récompense unique ;</li>
<li>une récompense réutilisable ;</li>
<li>une récompense nécessitant une note ;</li>
<li>une récompense ne nécessitant pas de note ;</li>
<li>une récompense financée par plusieurs membres ;</li>
<li>une récompense déjà obtenue ;</li>
<li>des contributions encore disponibles ;</li>
<li>des contributions déjà consommées par une redemption.</li>
</ul>
<p>Le jeu de données constitue un <strong>jeu de test fonctionnel</strong>, et non des données réelles de la famille.</p>
<hr />
<h1>15. Architecture fonctionnelle de la synchronisation</h1>
<p>La synchronisation est responsable de transformer les événements ICS en données <code>tasks</code>.</p>
<pre><code class="language-text">                FICHIER ICS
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
</code></pre>
<h2>Règle des destinataires</h2>
<pre><code class="language-text">@Marie
</code></pre>
<p>→ une tâche pour Marie.</p>
<pre><code class="language-text">@Marie @Mimi
</code></pre>
<p>→ deux tâches indépendantes.</p>
<p>Aucun <code>@membre</code> :</p>
<p>→ une tâche pour chaque membre de la famille.</p>
<hr />
<h1>16. Règle des répétitions</h1>
<p>Un événement répété dans l'ICS produit une occurrence distincte pour chaque date.</p>
<p>Exemple :</p>
<pre><code class="language-text">ics_uid = abc123

2026-08-10 → occurrence 1
2026-08-11 → occurrence 2
2026-08-12 → occurrence 3
</code></pre>
<p>Chaque occurrence possède sa propre ligne dans <code>tasks</code>.</p>
<hr />
<h1>17. Règle anti-doublon</h1>
<p>Une même occurrence ICS ne doit être importée qu'une seule fois pour un même membre, même si la synchronisation est lancée plusieurs fois.</p>
<p>L'identification unique d'une tâche repose sur :</p>
<pre><code class="language-text">ics_uid + task_date + member_id
</code></pre>
<p>Cette règle est également protégée directement par SQLite :</p>
<pre><code class="language-sql">UNIQUE (ics_uid, task_date, member_id)
</code></pre>
<p>Ainsi, un événement destiné à plusieurs membres peut produire plusieurs lignes sans être considéré comme un doublon.</p>
<hr />
<h1>18. Règle de resynchronisation</h1>
<p>La synchronisation peut rencontrer une tâche qui existe déjà dans SQLite.</p>
<h2>Tâche non terminée</h2>
<p>Si la tâche n'est pas terminée :</p>
<pre><code class="language-text">completed = 0
</code></pre>
<p>les informations provenant de l'ICS peuvent être actualisées.</p>
<p>Cela permet notamment de prendre en compte une modification du :</p>
<ul>
<li>titre ;</li>
<li>descriptif ;</li>
<li>nombre d'étoiles ;</li>
<li>moment ;</li>
<li>ou autre donnée issue de l'événement ICS.</li>
</ul>
<h2>Tâche terminée</h2>
<p>Si la tâche est déjà terminée :</p>
<pre><code class="language-text">completed = 1
</code></pre>
<p>elle est considérée comme <strong>figée</strong>.</p>
<p>Une synchronisation ultérieure ne doit pas modifier cette tâche.</p>
<p>Cette règle évite qu'une modification ultérieure du fichier ICS ne modifie rétroactivement :</p>
<ul>
<li>une tâche déjà validée ;</li>
<li>les étoiles déjà attribuées ;</li>
<li>l'état historique de la tâche.</li>
</ul>
<hr />
<h1>19. Validation des tâches et étoiles</h1>
<p>Lorsqu'une tâche est validée :</p>
<pre><code class="language-text">tasks.completed
    ↓
passe à 1
    ↓
tasks.stars
    ↓
ajoutées au solde du membre
    ↓
members.stars
</code></pre>
<p>Lorsqu'une tâche est dévalidée, les étoiles correspondantes sont retirées du solde du membre.</p>
<p>La V1 ne possède pas de table <code>star_transactions</code>.</p>
<p>Le solde courant est directement conservé dans :</p>
<pre><code class="language-text">members.stars
</code></pre>
<hr />
<h1>20. Fonctionnement des récompenses</h1>
<p>Une récompense possède un coût :</p>
<pre><code class="language-text">rewards.cost
</code></pre>
<p>Elle peut être financée par un ou plusieurs membres.</p>
<p>Les contributions sont enregistrées dans :</p>
<pre><code class="language-text">reward_contributions
</code></pre>
<p>Exemple :</p>
<pre><code class="language-text">Marie → 5 étoiles
Mimi  → 7 étoiles
Alex  → 8 étoiles
------------------
Total → 20 étoiles
</code></pre>
<p>Une fois la récompense obtenue, les contributions utilisées sont associées à la redemption :</p>
<pre><code class="language-text">reward_contributions.redemption_id
    ↓
redemptions.id
</code></pre>
<p>Les contributions non consommées conservent :</p>
<pre><code class="language-text">redemption_id = NULL
</code></pre>
<hr />
<h1>21. Décisions de conception validées</h1>
<p>Les décisions suivantes constituent la référence V1.</p>
<ol>
<li>La base de données est SQLite.</li>
<li>Les membres sont appelés <code>members</code>, pas <code>children</code>.</li>
<li>Les tâches proviennent exclusivement de l'ICS.</li>
<li>Une ligne <code>tasks</code> représente une occurrence concrète.</li>
<li>Une tâche possède un titre et éventuellement une description.</li>
<li>Une occurrence possède une date.</li>
<li>Les événements ICS répétitifs produisent une nouvelle tâche pour chaque occurrence.</li>
<li>Plusieurs membres dans un événement produisent plusieurs tâches indépendantes.</li>
<li>Aucun membre dans un événement signifie que la tâche concerne tous les membres.</li>
<li>Les étoiles d'une tâche sont définies par l'ICS.</li>
<li>La validation ajoute les étoiles au solde du membre.</li>
<li>La dévalidation retire les étoiles.</li>
<li>Les récompenses ne sont pas classées personnelles ou collectives.</li>
<li>Plusieurs membres peuvent contribuer à une même récompense.</li>
<li>Les contributions sont conservées.</li>
<li>Une contribution non consommée possède <code>redemption_id = NULL</code>.</li>
<li>Une contribution consommée est associée à la redemption correspondante.</li>
<li><code>redemptions</code> représente une récompense effectivement obtenue.</li>
<li>Le coût payé est conservé dans <code>redemptions.stars</code>.</li>
<li>L'historique général des tâches et des mouvements d'étoiles n'est pas implémenté dans la V1.</li>
<li><code>config</code> contient une seule ligne.</li>
<li>Les avatars sont des identifiants d'images prédéfinies intégrées à l'application.</li>
<li>Une occurrence ICS est unique pour un membre selon <code>(ics_uid, task_date, member_id)</code>.</li>
<li>Une tâche non terminée peut être actualisée lors d'une synchronisation ICS.</li>
<li>Une tâche terminée est considérée comme figée lors des synchronisations suivantes.</li>
<li>Les clés étrangères SQLite sont activées avec <code>PRAGMA foreign_keys = ON</code>.</li>
<li>Aucun système supplémentaire ne doit être ajouté sans besoin fonctionnel démontré.</li>
<li>Le jeu de données de test est reproductible à partir de <code>database/seed.sql</code>.</li>
<li>Les données de test utilisant la date de travail sont générées avec la date du jour.</li>
<li>La base SQLite peut être entièrement reconstruite avec <code>scripts/reset-db.sh</code>.</li>
</ol>
<hr />
<h1>22. Schéma SQL de référence</h1>
<p>Le schéma SQLite V1 de référence est conservé dans :</p>
<pre><code class="language-text">database/schema.sql
</code></pre>
<p>Il est actuellement :</p>
<pre><code class="language-sql">PRAGMA foreign_keys = ON;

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
    requires_note INTEGER NOT NULL DEFAULT 0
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
    ics_url TEXT NOT NULL
);
</code></pre>
<hr />
<h1>23. Régénération de la base de données</h1>
<p>La base SQLite peut être entièrement reconstruite à partir des fichiers sources du projet.</p>
<p>Les deux fichiers de référence sont :</p>
<pre><code class="language-text">database/schema.sql
database/seed.sql
</code></pre>
<p>Le script de reconstruction est :</p>
<pre><code class="language-text">scripts/reset-db.sh
</code></pre>
<h2>Fonctionnement</h2>
<p>L'exécution de :</p>
<pre><code class="language-bash">bash scripts/reset-db.sh
</code></pre>
<p>effectue automatiquement les opérations suivantes :</p>
<ol>
<li>suppression de la base SQLite existante ;</li>
<li>création d'une nouvelle base ;</li>
<li>exécution de <code>database/schema.sql</code> ;</li>
<li>injection de <code>database/seed.sql</code> ;</li>
<li>vérification que les 7 tables attendues ont été créées.</li>
</ol>
<p>La base générée est :</p>
<pre><code class="language-text">family-tasks.db
</code></pre>
<p>Aucune suppression manuelle de fichier ou autre opération SQLite n'est nécessaire.</p>
<h2>Exemple</h2>
<pre><code class="language-text">$ bash scripts/reset-db.sh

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
</code></pre>
<p>La commande peut donc être utilisée chaque fois que l'on souhaite repartir d'une base de test propre.</p>
<h2>Vérification des données</h2>
<p>Après reconstruction, le contenu peut être vérifié avec SQLite :</p>
<pre><code class="language-bash">sqlite3 family-tasks.db &quot;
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
&quot;
</code></pre>
<p>Le jeu de données V1 actuel produit :</p>
<pre><code class="language-text">members|4
moments|5
tasks|10
rewards|4
redemptions|1
reward_contributions|8
config|1
</code></pre>
<h2>Vérification des tâches</h2>
<p>Les tâches peuvent notamment être vérifiées avec :</p>
<pre><code class="language-bash">sqlite3 family-tasks.db &quot;
SELECT id, ics_uid, title, member_id, completed, task_date
FROM tasks
ORDER BY id;
&quot;
</code></pre>
<p>Cette vérification permet notamment de contrôler :</p>
<ul>
<li>les membres destinataires ;</li>
<li>l'état terminé / non terminé ;</li>
<li>les dates ;</li>
<li>les différentes occurrences ICS ;</li>
<li>l'absence de doublons.</li>
</ul>
<hr />
<h1>24. Reproductibilité de l'environnement de données</h1>
<p>La combinaison suivante constitue la procédure de référence pour reconstruire les données de test :</p>
<pre><code class="language-text">database/schema.sql
database/seed.sql
scripts/reset-db.sh
</code></pre>
<p>Le fichier :</p>
<pre><code class="language-text">family-tasks.db
</code></pre>
<p>est la base SQLite générée à partir de ces éléments.</p>
<p>Ainsi, même si la base locale est supprimée ou corrompue, elle peut être recréée à partir du dépôt sans intervention manuelle.</p>
<p>La procédure est volontairement simple :</p>
<pre><code class="language-bash">bash scripts/reset-db.sh
</code></pre>
<p>Le script est donc le point d'entrée recommandé pour repartir d'une base propre.</p>
<hr />
<h1>25. État du modèle</h1>
<p>Le modèle de données est considéré comme <strong>la référence de la V1</strong>.</p>
<pre><code class="language-text">members
moments
tasks
rewards
reward_contributions
redemptions
config
</code></pre>
<p>Le modèle reste volontairement minimal.</p>
<p>Les éléments techniques actuellement en place sont :</p>
<pre><code class="language-text">database/schema.sql
    ↓
Schéma SQLite de référence

database/seed.sql
    ↓
Jeu de données de test reproductible

scripts/reset-db.sh
    ↓
Reconstruction automatique de la base

family-tasks.db
    ↓
Base SQLite générée
</code></pre>
<p>La base de données V1 et son jeu de données de test sont maintenant en place.</p>
<p>La prochaine étape consiste à <strong>tester les opérations fondamentales sur cette base</strong> avant de poursuivre le développement de l'interface utilisateur.</p>
