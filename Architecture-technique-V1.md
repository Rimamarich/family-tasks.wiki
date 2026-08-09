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
<h2>2. Architecture retenue</h2>
<p>L'architecture V1 repose sur les éléments suivants :</p>

Élément | Choix
-- | --
Application | Android via Flutter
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
<blockquote>
<p><strong>Principe architectural : stabilité des données, flexibilité de l'architecture.</strong></p>
</blockquote>
<p>L'environnement de développement est maintenant suffisamment validé pour passer du prototype technique au développement de <strong>Family Tasks V1</strong>.</p>
