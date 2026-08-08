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
└── stars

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
<h1>20. Paramètres de l'application</h1>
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
<h1>21. Relations entre les tables</h1>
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

redemptions.reward_id
    → rewards.id
</code></pre>
<hr />
<h1>22. Principes d'intégrité</h1>
<p>La base doit empêcher autant que possible les données incohérentes.</p>
<p>Exemples :</p>
<ul>
<li>une tâche ne peut pas référencer un membre inexistant ;</li>
<li>une tâche ne peut pas référencer un moment inexistant ;</li>
<li>une contribution ne peut pas référencer une récompense inexistante ;</li>
<li>une contribution ne peut pas référencer un membre inexistant ;</li>
<li>une redemption ne peut pas référencer une récompense inexistante ;</li>
<li>la configuration est limitée à une seule ligne.</li>
</ul>
<p>Les contraintes SQLite doivent être utilisées pour protéger ces règles lorsque cela est possible.</p>
<hr />
<h1>23. Ce qui n'existe volontairement pas en V1</h1>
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
<h3>Pourquoi ?</h3>
<p>Parce que :</p>
<ul>
<li>les tâches récurrentes sont gérées par l'ICS ;</li>
<li>les tâches sont des occurrences importées ;</li>
<li>les récompenses ne sont pas catégorisées personnel / collectif ;</li>
<li>le solde d'étoiles est directement dans <code>members</code> ;</li>
<li>l'historique sera traité plus tard ;</li>
<li>les paramètres sont répartis dans les tables concernées ou dans <code>config</code>.</li>
</ul>
<hr />
<h1>24. Données de test V1</h1>
<p>Les données de test doivent reproduire les cas fonctionnels importants.</p>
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
<h2>Cas de tâches à tester</h2>
<p>Les données de test devront notamment contenir :</p>
<ul>
<li>une tâche attribuée à un seul membre ;</li>
<li>une tâche attribuée à plusieurs membres ;</li>
<li>une tâche sans membre explicite ;</li>
<li>une tâche avec description ;</li>
<li>une tâche sans description ;</li>
<li>une tâche terminée ;</li>
<li>une tâche non terminée ;</li>
<li>deux occurrences du même événement ICS à des dates différentes ;</li>
<li>différentes valeurs d'étoiles.</li>
</ul>
<h2>Cas de récompenses à tester</h2>
<p>Les données de test devront notamment contenir :</p>
<ul>
<li>une récompense unique ;</li>
<li>une récompense réutilisable ;</li>
<li>une récompense nécessitant une note ;</li>
<li>une récompense ne nécessitant pas de note ;</li>
<li>une récompense financée par plusieurs membres ;</li>
<li>une récompense déjà obtenue.</li>
</ul>
<hr />
<h1>25. Architecture fonctionnelle de la synchronisation</h1>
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
     création des
     occurrences
          │
          ▼
         tasks
</code></pre>
<h3>Règle des destinataires</h3>
<pre><code class="language-text">@Marie
</code></pre>
<p>→ une tâche pour Marie.</p>
<pre><code class="language-text">@Marie @Mimi
</code></pre>
<p>→ deux tâches indépendantes.</p>
<p>Aucun <code>@membre</code> :</p>
<p>→ une tâche pour chaque membre de la famille.</p>
<h3>Règle des répétitions</h3>
<p>Un événement répété dans l'ICS produit une occurrence distincte pour chaque date.</p>
<h3>Règle anti-doublon</h3>
<p>Une même occurrence ICS ne doit être importée qu'une seule fois, même si la synchronisation est lancée plusieurs fois.</p>
<p>La combinaison de l'identifiant ICS et de la date d'occurrence permet d'identifier l'occurrence.</p>
<hr />
<h1>26. Décisions de conception validées</h1>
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
<li>Les contributions sont conservées pour le moment.</li>
<li><code>redemptions</code> représente une récompense effectivement obtenue.</li>
<li>L'historique complet n'est pas implémenté dans la V1.</li>
<li><code>config</code> contient une seule ligne.</li>
<li>Les avatars sont des identifiants d'images prédéfinies intégrées à l'application.</li>
<li>Aucun système supplémentaire ne doit être ajouté sans besoin fonctionnel démontré.</li>
</ol>
<hr />
<h1>27. État du modèle</h1>
<p>Le modèle de données est considéré comme <strong>la référence de la V1</strong>.</p>
<pre><code class="language-text">members
moments
tasks
rewards
reward_contributions
redemptions
config
</code></pre>
<p>La prochaine étape technique consiste à créer le jeu de données de test (<code>seed.sql</code>), puis à tester les opérations fondamentales sur cette base avant de commencer l'interface utilisateur.</p>
