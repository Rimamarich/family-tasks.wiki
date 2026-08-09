<h1>Architecture technique V1 — Family Tasks</h1>
<blockquote>
<p><strong>Statut : 🟡 Proposition — à valider par prototype</strong></p>
</blockquote>
<h2>1. Objectif</h2>
<p>Family Tasks V1 doit être une <strong>véritable application Android</strong>, simple, rapide et utilisable hors ligne.</p>
<p>L'objectif est de construire la plus petite application réellement utile, sans ajouter de services ou de couches techniques qui ne sont pas nécessaires à la V1.</p>
<p>L'architecture doit néanmoins permettre une évolution ultérieure vers :</p>
<ul>
<li>plusieurs appareils pour une même famille ;</li>
<li>une synchronisation des données ;</li>
<li>une base de données en ligne ;</li>
<li>une distribution de l'application, notamment via F-Droid.</li>
</ul>
<hr />
<h2>2. Choix technologique proposé</h2>
<h3>Technologie principale</h3>
<p><strong>Flutter + Dart</strong></p>
<p>Flutter permettra de construire l'interface et la logique de l'application Android à partir d'un même projet.</p>
<h3>Base de données</h3>
<p><strong>SQLite</strong></p>
<p>SQLite sera la base de données locale de Family Tasks.</p>
<p>La structure de la base est définie dans le wiki dédié à la base de données V1.</p>
<h3>Plateforme cible</h3>
<p><strong>Android</strong></p>
<p>La V1 est conçue prioritairement pour smartphone et tablette Android.</p>
<h3>Développement</h3>
<p>Le développement sera réalisé depuis :</p>
<ul>
<li>GitHub ;</li>
<li>GitHub Codespaces.</li>
</ul>
<p>L'utilisation de Codespaces est un choix concernant <strong>l'environnement de développement</strong>, et non l'architecture de l'application.</p>
<hr />
<h2>3. Pourquoi Flutter ?</h2>
<p>Flutter est retenu comme proposition plutôt que Kotlin ou une technologie web/PWA.</p>
<h3>Raisons principales</h3>
<ul>
<li>adapté à la création d'applications mobiles ;</li>
<li>permet de construire une véritable application Android ;</li>
<li>permet d'utiliser SQLite localement ;</li>
<li>adapté à une application fonctionnant hors ligne ;</li>
<li>permet de gérer naturellement les fonctionnalités propres au téléphone ;</li>
<li>permet une évolution future vers une application plus complète ;</li>
<li>compatible avec une distribution future de l'application via F-Droid.</li>
</ul>
<h3>Pourquoi ne pas retenir Kotlin pour la V1 ?</h3>
<p>Kotlin et Android natif restent techniquement pertinents.</p>
<p>Cependant, Kotlin est plus directement spécialisé dans le développement Android. Pour Family Tasks V1, Flutter constitue un compromis intéressant entre :</p>
<ul>
<li>simplicité de développement ;</li>
<li>interface mobile ;</li>
<li>possibilité d'évolution ;</li>
<li>utilisation d'un seul projet.</li>
</ul>
<p>Le choix n'est pas présenté comme une supériorité générale de Flutter sur Kotlin.</p>
<hr />
<h2>4. Pourquoi ne pas partir sur une PWA ?</h2>
<p>Une PWA aurait permis de développer rapidement une application web utilisable sur téléphone.</p>
<p>Cependant, plusieurs besoins de Family Tasks rendent une véritable application Android plus cohérente :</p>
<ul>
<li>utilisation de SQLite comme véritable base locale ;</li>
<li>stockage local des données ;</li>
<li>export et import de sauvegardes ;</li>
<li>possibilité de sauvegardes automatiques ;</li>
<li>fonctionnement hors ligne ;</li>
<li>possibilité future de tâches exécutées en arrière-plan ;</li>
<li>possibilité future de notifications ;</li>
<li>possibilité de distribution comme application Android.</li>
</ul>
<p>La PWA reste techniquement possible, mais elle n'est plus retenue comme architecture principale de la V1.</p>
<hr />
<h2>5. Stockage local</h2>
<p>La base de données SQLite est stockée localement sur l'appareil.</p>
<p>Architecture envisagée :</p>
<pre><code class="language-text">Family Tasks
     │
     ▼
   SQLite
     │
     ▼
Stockage local
     │
     ▼
📱 Téléphone / tablette
</code></pre>
<p>L'application doit pouvoir fonctionner sans connexion Internet.</p>
<h3>Conséquence</h3>
<p>Chaque appareil possède initialement sa propre base locale.</p>
<p>Par exemple :</p>
<pre><code class="language-text">📱 Tablette
   └── SQLite A

📱 Téléphone
   └── SQLite B
</code></pre>
<p>Les deux bases ne sont pas automatiquement synchronisées.</p>
<hr />
<h2>6. ICS comme source des tâches</h2>
<p>Les tâches de Family Tasks V1 proviennent exclusivement des fichiers ICS.</p>
<p>Le fonctionnement prévu est :</p>
<pre><code class="language-text">ICS
 │
 ▼
Lecture des événements
 │
 ▼
Interprétation
 │
 ├── membre(s)
 ├── étoiles
 ├── moment
 ├── date
 └── ICS UID
 │
 ▼
SQLite
 │
 ▼
Application
</code></pre>
<p>La base SQLite contient les tâches générées à partir des événements ICS.</p>
<p>L'ICS reste donc la source des tâches, tandis que SQLite permet à l'application de travailler localement avec ces tâches.</p>
<hr />
<h2>7. Fonctionnement hors ligne</h2>
<p>La V1 doit pouvoir être utilisée sans connexion Internet pour les opérations quotidiennes.</p>
<p>Exemples :</p>
<ul>
<li>consulter les tâches ;</li>
<li>valider une tâche ;</li>
<li>dévalider une tâche ;</li>
<li>ajouter ou retirer des étoiles ;</li>
<li>consulter les récompenses ;</li>
<li>contribuer à une récompense ;</li>
<li>obtenir une récompense ;</li>
<li>consulter les paramètres déjà enregistrés.</li>
</ul>
<p>La connexion Internet est nécessaire notamment pour récupérer le fichier ICS lorsqu'une synchronisation est demandée.</p>
<hr />
<h2>8. Sauvegarde et restauration</h2>
<p>La V1 doit prévoir un système d'<strong>export/import des données</strong>.</p>
<h3>Export</h3>
<p>L'application pourra créer un fichier de sauvegarde contenant les données Family Tasks.</p>
<pre><code class="language-text">Family Tasks
     │
     ▼
Exporter les données
     │
     ▼
Fichier de sauvegarde
     │
     ▼
📱 stockage du téléphone
</code></pre>
<p>Le fichier pourra ensuite être déplacé ou copié vers un service de stockage tel que :</p>
<ul>
<li>Google Drive ;</li>
<li>kDrive ;</li>
<li>Shadow Drive ;</li>
<li>autre emplacement choisi par l'utilisateur.</li>
</ul>
<h3>Import</h3>
<p>L'utilisateur pourra sélectionner un fichier de sauvegarde afin de restaurer les données.</p>
<pre><code class="language-text">Fichier de sauvegarde
        │
        ▼
Importer
        │
        ▼
SQLite
</code></pre>
<h3>Principe</h3>
<p>Le cloud n'est <strong>pas obligatoire</strong> pour la V1.</p>
<p>Le stockage cloud peut simplement servir de lieu de conservation d'une sauvegarde exportée.</p>
<hr />
<h2>9. Sauvegarde automatique</h2>
<p>Une sauvegarde automatique locale pourra être envisagée.</p>
<p>L'objectif serait par exemple :</p>
<ul>
<li>effectuer une sauvegarde quotidienne ;</li>
<li>idéalement autour de 22 h ;</li>
<li>conserver plusieurs sauvegardes récentes ;</li>
<li>vérifier au démarrage de l'application qu'une sauvegarde récente est disponible et lisible.</li>
</ul>
<h3>Limitation à prendre en compte</h3>
<p>Une application Android ne doit pas être conçue en supposant qu'elle pourra nécessairement exécuter une opération exactement à 22 h lorsqu'elle est complètement fermée.</p>
<p>Le comportement devra donc être testé avec Flutter et Android.</p>
<p>Une stratégie possible est :</p>
<pre><code class="language-text">Application ouverte autour de 22 h
        ↓
Sauvegarde automatique

OU

Application rouverte le lendemain
        ↓
Vérification de la dernière sauvegarde
        ↓
Sauvegarde si nécessaire
</code></pre>
<p>Cette fonctionnalité n'est pas nécessaire pour valider la structure de base de la V1.</p>
<hr />
<h2>10. Évolution vers plusieurs appareils</h2>
<p>La V1 ne nécessite pas de serveur.</p>
<p>Chaque appareil possède sa base SQLite locale.</p>
<p>Plus tard, si la famille souhaite utiliser Family Tasks sur plusieurs smartphones, une synchronisation pourra être ajoutée.</p>
<p>Architecture future possible :</p>
<pre><code class="language-text">             ☁️ Base familiale
              /     |     \
             /      |      \
            ▼       ▼       ▼
       📱 Marie  📱 Mimi  📱 Alex
          │         │        │
       SQLite    SQLite   SQLite
       local     local    local
</code></pre>
<p>Cette évolution n'est <strong>pas implémentée dans la V1</strong>.</p>
<p>Le modèle relationnel de SQLite est cependant conservé afin de faciliter une éventuelle migration vers une base centrale.</p>
<hr />
<h2>11. Évolution vers F-Droid</h2>
<p>L'application est conçue comme une véritable application Android.</p>
<p>Une distribution future via F-Droid est donc envisageable.</p>
<p>La publication sur F-Droid n'est cependant pas une fonctionnalité de la V1.</p>
<p>Elle constitue une possibilité d'évolution du projet.</p>
<hr />
<h2>12. Environnement de développement</h2>
<p>Le développement sera réalisé depuis GitHub Codespaces.</p>
<p>Codespaces sert uniquement d'atelier de développement :</p>
<pre><code class="language-text">GitHub
   │
   ▼
Codespaces
   │
   ▼
Projet Flutter
   │
   ▼
APK Android
   │
   ▼
📱 Téléphone
</code></pre>
<h3>Point à vérifier</h3>
<p>Le fait de pouvoir écrire le code dans Codespaces est acquis.</p>
<p>Il reste à vérifier concrètement que nous pouvons :</p>
<ol>
<li>installer/configurer Flutter dans le Codespace ;</li>
<li>construire une application Android ;</li>
<li>produire un APK ;</li>
<li>récupérer l'APK ;</li>
<li>l'installer sur le téléphone ;</li>
<li>faire fonctionner SQLite sur le téléphone.</li>
</ol>
<hr />
<h1>13. Plan de validation</h1>
<p>Avant de créer Family Tasks V1, un petit projet de test sera réalisé.</p>
<h2>Test 1 — Flutter</h2>
<p>Vérifier que Flutter fonctionne dans le Codespace.</p>
<pre><code class="language-text">Codespace
   ↓
Flutter
   ↓
petite application
</code></pre>
<h2>Test 2 — APK</h2>
<p>Vérifier que le Codespace peut produire une application Android.</p>
<pre><code class="language-text">Codespace
   ↓
flutter build apk
   ↓
APK
   ↓
📱 téléphone
</code></pre>
<h2>Test 3 — SQLite</h2>
<p>Créer une petite application de test qui :</p>
<ol>
<li>ouvre SQLite ;</li>
<li>crée une table ;</li>
<li>insère une donnée ;</li>
<li>ferme l'application ;</li>
<li>la rouvre ;</li>
<li>vérifie que la donnée est toujours présente.</li>
</ol>
<p>Ce test permettra de valider le point le plus important de l'architecture.</p>
<hr />
<h1>14. Ce qui n'est pas prévu dans la V1</h1>
<p>Afin de préserver la simplicité du projet, les éléments suivants ne sont pas prévus initialement :</p>
<ul>
<li>serveur ;</li>
<li>compte utilisateur ;</li>
<li>authentification ;</li>
<li>synchronisation entre plusieurs appareils ;</li>
<li>base de données cloud ;</li>
<li>Firebase ;</li>
<li>historique complet ;</li>
<li>notifications ;</li>
<li>statistiques ;</li>
<li>fonctionnalités sociales ;</li>
<li>architecture complexe de services ;</li>
<li>synchronisation automatique avec un serveur.</li>
</ul>
<p>Ces fonctionnalités pourront être ajoutées uniquement si un besoin réel apparaît.</p>
<hr />
<h1>15. Principe architectural</h1>
<p>Le principe directeur de Family Tasks V1 est :</p>
<blockquote>
<p><strong>Stabilité des données, flexibilité de l'architecture.</strong></p>
</blockquote>
<p>L'application doit être suffisamment simple pour être développée et utilisée rapidement, tout en évitant de créer une dépendance technique qui empêcherait son évolution.</p>
<p>Nous acceptons que l'architecture puisse évoluer.</p>
<p>Nous ne voulons pas accepter que les données soient fragiles ou impossibles à récupérer.</p>
<p>C'est pourquoi :</p>
<ul>
<li>SQLite constitue le stockage local ;</li>
<li>l'export/import constitue le mécanisme de sauvegarde ;</li>
<li>le cloud n'est pas obligatoire ;</li>
<li>la synchronisation multi-appareils est reportée ;</li>
<li>les choix futurs pourront être faits à partir des besoins réels.</li>
</ul>
<hr />
<h1>16. Statut de la décision</h1>

Élément | Statut
-- | --
Application Android | 🟢 Orientation retenue
Flutter | 🟡 Proposition à valider
Dart | 🟡 Proposition à valider
SQLite local | 🟢 Choix fonctionnel retenu
Fonctionnement hors ligne | 🟢 Exigence V1
ICS comme source des tâches | 🟢 Choix retenu
Export / import | 🟢 Prévu
Sauvegarde automatique | 🟡 À tester
Cloud | ⚪ Reporté
Synchronisation multi-appareils | ⚪ Reportée
F-Droid | ⚪ Évolution future
GitHub Codespaces | 🟢 Environnement de développement retenu


<p><strong>La prochaine étape est le prototype technique Flutter + SQLite.</strong></p>
<p>Tant que ce prototype n'est pas validé, l'architecture reste une proposition et non une décision définitive.</p>
