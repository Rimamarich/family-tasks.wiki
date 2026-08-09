<h1>Architecture technique V1 — Family Tasks</h1>
<blockquote>
<p><strong>Statut : 🟢 Validée par prototype technique</strong></p>
</blockquote>
<hr />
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
<p>Ces évolutions ne font pas partie de la V1.</p>
<hr />
<h1>2. Architecture retenue</h1>
<p>L'architecture V1 repose sur les éléments suivants :</p>

Élément | Choix
-- | --
Application | Android native via Flutter
Langage | Dart
Interface | Flutter
Base de données locale | SQLite
Source des tâches | Fichiers ICS
Fonctionnement | Hors ligne
Synchronisation | Manuelle via ICS
Sauvegarde | Export / import local
Développement | GitHub Codespaces
Distribution V1 | APK Android
Serveur | Aucun
Base de données cloud | Aucune


<hr />
<h1>22. Décision finale</h1>
<p>Le prototype technique <code>Test</code> a permis de valider l'architecture de développement nécessaire à Family Tasks V1.</p>
<p>Nous pouvons désormais considérer comme <strong>validés</strong> :</p>
<ul>
<li>Flutter ;</li>
<li>Dart ;</li>
<li>Android ;</li>
<li>GitHub Codespaces ;</li>
<li>compilation APK ;</li>
<li>installation sur smartphone ;</li>
<li>installation sur tablette.</li>
</ul>
<p>La prochaine étape n'est donc plus de valider l'environnement technique.</p>
<p><strong>La prochaine étape est de commencer Family Tasks V1 dans le dépôt dédié, avec SQLite et les données de test définies dans le cahier de conception.</strong></p>
<p>L'objectif reste inchangé :</p>
<blockquote>
<p><strong>Construire la plus petite application réellement utile, puis n'ajouter que ce qui se révèle nécessaire.</strong></p>
</blockquote>
