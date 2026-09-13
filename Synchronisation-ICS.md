# Synchronisation ICS — Family Tasks V1

## 1. Objectif

Ce document décrit le fonctionnement de la synchronisation entre le fichier ICS de l'agenda familial et la base de données SQLite de Family Tasks.

L'objectif est simple :

> L'agenda est la source de vérité pour les tâches. L'application lit cet agenda et reconstruit les tâches du jour à chaque synchronisation.

La synchronisation est :

- **manuelle** — via un bouton dans les Paramètres ;
- **au lancement** — à l'ouverture de l'application, si la configuration familiale est terminée.

> ⚠️ Il n'y a **pas de synchronisation périodique**. L'application ne se resynchronise pas toute seule en cours d'utilisation.

---

## 2. Principe général

À chaque synchronisation, l'application :

1. Télécharge le fichier ICS depuis une URL ;
2. Lit les événements du jour ;
3. Supprime toutes les tâches non terminées du jour dans la base ;
4. Recrée les tâches du jour à partir des événements valides.

L'agenda est la source de vérité. À chaque synchro, l'état de l'application est aligné sur l'état de l'agenda.

```text
URL du fichier ICS
      ↓
Téléchargement
      ↓
Suppression des tâches non terminées du jour
      ↓
Lecture des événements du jour
      ↓
Analyse du titre (membres, étoiles)
      ↓
Création des nouvelles tâches
      ↓
Base SQLite
```

---

## 3. Source du fichier ICS

Le fichier ICS est accessible via une **URL**.

Cette URL est configurée dans les Paramètres, dans la section **Synchronisation ICS**, et stockée dans :

```text
config.ics_url
```

Exemple d'URL : une adresse Google Agenda partagée, un lien Nextcloud, etc.

> ⚠️ Si l'URL commence par `webcal://`, il faut la remplacer par `https://`.

---

## 4. Format des événements ICS

Chaque événement ICS peut contenir :

- un **titre** (`SUMMARY`) ;
- une **description** (`DESCRIPTION`) ;
- une **date de début** (`DTSTART`) ;
- un **identifiant unique** (`UID`) ;
- une **règle de récurrence** (`RRULE`), optionnelle.

> Les champs `DTEND`, `LOCATION`, `ATTENDEE`... sont ignorés.

### Format attendu du titre

Le titre doit respecter la syntaxe suivante :

```text
[Description de la tâche] [@membres] [#étoiles]
```

### Exemples

**Tâche pour un seul membre avec étoiles :**

```text
Ranger la chambre @Mimi #3
```

**Tâche pour plusieurs membres avec étoiles :**

```text
Mettre la table @Marie @Antoine #2
```

**Tâche pour tous les membres avec étoiles :**

```text
Sortir les poubelles #5
```

**Tâche pour tous les membres sans étoiles** (utilise `default_stars`) :

```text
Ranger le salon
```

### Gestion des récurrences (RRULE)

Les événements récurrents sont interprétés via le package Dart **`rrule`**.

Règles :

- Seule l'occurrence du **jour même** produit une tâche ;
- Les occurrences passées ou futures sont ignorées ;
- Un événement sans `RRULE` est traité comme un événement ponctuel ;
- Si une `RRULE` est invalide ou non interprétable, l'événement est **ignoré silencieusement** (aucune tâche créée, aucune erreur journalisée).

---

## 5. Destinataires (`@membres`)

Les destinataires sont indiqués par `@nom` dans le titre de l'événement.

| Cas | Comportement |
|---|---|
| `@Marie` | Une tâche pour Marie |
| `@Marie @Antoine` | Deux tâches indépendantes (une pour chaque) |
| Aucun `@` | Une tâche pour chaque membre actif |

**Membres actifs** : tous les membres dont `pause = 0`. Les membres en pause sont exclus.

### Membre inconnu

Si un `@membre` ne correspond à **aucun membre en base** (ou correspond à un membre en pause), l'événement est considéré comme invalide. Aucune tâche n'est créée pour cet événement, et une erreur est consignée dans le journal.

---

## 6. Étoiles (`#N`)

Le nombre d'étoiles est indiqué par `#N` dans le titre de l'événement.

| Cas | Comportement |
|---|---|
| `#3` | La tâche rapporte 3 étoiles |
| Aucun `#N` | Utilise la valeur `config.default_stars` |
| `#trois`, `#abc`, `#-1` | Erreur, aucune tâche créée |
| Plusieurs `#N` | Erreur, aucune tâche créée |

### Étoiles par défaut

Un paramètre `default_stars` est stocké dans `config` et modifiable dans les Paramètres. Valeur initiale : **5**.

Il est utilisé quand le titre de l'événement ne contient aucun `#N`.

---

## 7. Moment de la journée

Le moment n'est **pas** indiqué dans le fichier ICS.

Il est déterminé automatiquement par l'application à partir de **l'heure de début** de l'événement (`DTSTART`).

**Règle** : le moment est le premier dont l'heure de fin est **postérieure** à l'heure de début de l'événement.

Exemple avec les moments par défaut :

| Moment | Heure de fin |
|---|---|
| Matin | 10:30 |
| Temps de midi | 13:00 |
| Après-midi | 18:00 |
| Soirée | 19:30 |
| Fin de soirée | 21:30 |

- Un événement débutant à **08:00** → moment « Matin » (08:00 < 10:30)
- Un événement débutant à **12:30** → moment « Temps de midi » (12:30 < 13:00)
- Un événement débutant à **22:00** → moment « Fin de soirée » (par défaut, dernier moment)

### Heure de la tâche

L'heure de l'événement (`DTSTART`) est également conservée dans le champ `tasks.task_time`, au format `HH:MM`. Elle sert à trier les tâches dans la colonne du membre.

---

## 8. Description

La description de la tâche provient du champ `DESCRIPTION` de l'événement ICS.

Les séquences d'échappement ICS sont décodées :

- `\n` → saut de ligne ;
- `\,` → virgule ;
- `\;` → point-virgule ;
- `\\` → antislash.

Si le champ est vide ou absent, la tâche n'a pas de description.

---

## 9. Périmètre temporel

On ne synchronise que **le jour même**.

- Les événements passés sont ignorés.
- Les événements futurs ne créent pas de tâches à l'avance.
- Les événements répétés (`RRULE`) produisent une tâche par jour, mais uniquement pour aujourd'hui.

C'est l'agenda qui gère les répétitions et les occurrences futures. L'application ne lit que ce qui se passe aujourd'hui.

---

## 10. Reconstruction des tâches du jour

À chaque synchronisation, l'application :

1. **Supprime** toutes les tâches non terminées d'aujourd'hui ;
2. **Recrée** toutes les tâches du jour à partir du fichier ICS.

### Pourquoi cette approche

L'agenda est la source de vérité. Plutôt que de comparer chaque tâche existante avec chaque événement de l'agenda (ce qui serait coûteux pour des événements répétés sur plusieurs mois), on efface simplement les tâches non terminées du jour et on les recrée.

Cette approche :

- **Simplifie** : pas besoin de comparer les tâches une par une ;
- **Uniformise** : un changement de destinataire, d'heure, de date ou de contenu est traité de la même façon ;
- **Est robuste** : l'état de l'application correspond toujours à l'état de l'agenda ;
- **Est performante** : quelques opérations SQL au lieu de centaines de comparaisons.

### Ce qui est préservé

- **Les tâches terminées** : jamais touchées, elles restent en base comme historique ;
- **Les tâches des autres jours** : passées ou futures, elles ne sont pas concernées ;
- **Toutes les autres données** : membres, réjouissances, contributions, moments.

### Ce qui est supprimé

Uniquement les tâches du jour dont `completed = 0`.

### Ce qui est créé

Les nouvelles tâches, une par membre destinataire, à partir des événements valides du jour.

### Conséquences

| Situation | Résultat |
|---|---|
| Événement modifié (titre, description, étoiles, heure) | La tâche non terminée est recréée avec les nouvelles valeurs |
| Destinataire modifié (`@Marie` → `@Antoine`) | La tâche de Marie est supprimée, celle d'Antoine est créée |
| Date modifiée | L'événement n'est plus dans les événements du jour → aucune tâche créée pour cette occurrence. Les jours suivants, si l'événement est dans les événements du jour, la tâche sera créée normalement |
| Événement répété | Aucun problème : à chaque jour, on recrée les tâches du jour à partir de l'agenda |
| Événement supprimé de l'agenda | La tâche non terminée est supprimée à la prochaine synchro |

---

## 11. Règle anti-doublon

Chaque tâche est identifiée par le triplet :

```text
ics_uid + task_date + member_id
```

Contrainte SQLite :

```sql
UNIQUE (ics_uid, task_date, member_id)
```

Conséquences :

- Un événement pour plusieurs membres produit plusieurs lignes (une par membre), sans conflit ;
- Une même synchronisation lancée deux fois ne crée pas de doublon (mais la deuxième synchro supprime et recrée, donc au final il n'y a toujours qu'une tâche par membre) ;
- Un événement répété produit une ligne par jour (une seule par date).

---

## 12. Tâches terminées

Une tâche terminée (`completed = 1`) n'est **jamais** supprimée ni modifiée par la synchronisation.

Elle reste en base comme historique, même si l'événement correspondant a été supprimé ou modifié dans l'agenda.

**Raison** : cela évite qu'une modification ultérieure du fichier ICS ne modifie rétroactivement une tâche déjà validée et les étoiles déjà attribuées.

---

## 13. Conditions de synchronisation

Pour que la synchronisation **au lancement** puisse se lancer, il faut :

- `config.family_configured = 1` (l'utilisateur a validé sa configuration) ;
- Une URL ICS renseignée et non vide.

Si ces conditions ne sont pas remplies, la synchronisation **au lancement** ne se lance pas.

### Au premier lancement

Tant que `family_configured = 0`, la synchronisation au lancement ne se lance jamais.

L'utilisateur configure **4 éléments essentiels** :

1. Les **membres** de la famille ;
2. Les **moments** de la journée ;
3. L'**URL ICS** ;
4. Le **code PIN** parental.

Puis il bascule l'interrupteur **« Configuration terminée »** dans les Paramètres.

Une fois basculé, la synchronisation au lancement s'active.

> `default_stars` n'est **pas** un élément essentiel : sa valeur par défaut (5) convient pour un premier usage, et il reste modifiable à tout moment.

---

## 14. Déclenchement de la synchronisation

### Synchronisation au lancement

À chaque **ouverture de l'application**, si `family_configured = 1` et qu'une URL ICS est renseignée :

1. Téléchargement du fichier ICS ;
2. Suppression des tâches non terminées du jour ;
3. Création des nouvelles tâches ;
4. Mise à jour du journal des erreurs.

### Synchronisation manuelle

Un bouton **Synchroniser** dans les Paramètres, dans la section **Synchronisation ICS**.

Ce bouton est actif si l'URL est renseignée, **même si** `family_configured = 0` (utile pour tester avant de valider la configuration).

---

## 15. Journal des erreurs

À chaque synchronisation, le journal des erreurs est **entièrement vidé** puis rempli avec les nouvelles erreurs.

Résultat :

- **Journal vide** → tout s'est bien passé ;
- **Journal non vide** → il y a des erreurs à corriger.

### Contenu du journal

Pour chaque événement en erreur :

- Le titre de l'événement ;
- La ou les raisons de l'erreur.

Exemple :

```text
Journal de synchronisation — 10 septembre 2026

⚠️ Ranger la chambre @Lucie #trois
   → Membre "Lucie" inconnu
   → Nombre d'étoiles "trois" invalide

⚠️ Sortir les poubelles #abc
   → Nombre d'étoiles "abc" invalide

Pour corriger : modifiez ces événements dans votre agenda,
puis relancez la synchronisation depuis les Paramètres.
```

### Affichage

Dans la section Synchronisation ICS des Paramètres, un bloc coloré affiche le statut de la dernière synchro :

**Aucune erreur (`success`) :**

```text
✅ Dernière synchronisation : 10 septembre 2026 à 14h32
   Aucune erreur détectée.
```

**Erreurs détectées (`partial`) :**

```text
⚠️ Dernière synchronisation : 10 septembre 2026 à 14h32
   2 événement(s) en erreur.
                                       [Voir le détail]
```

**Échec de synchronisation (`failed`) :**

```text
❌ Dernière synchronisation : 10 septembre 2026 à 14h32
   Impossible de télécharger le fichier ICS.
```

Le bouton **Voir le détail** n'apparaît que s'il existe des entrées dans la table `sync_errors`.

### Table `sync_errors`

```sql
CREATE TABLE sync_errors (
  id INTEGER PRIMARY KEY,
  event_title TEXT NOT NULL,
  error_message TEXT NOT NULL,
  created_at TEXT NOT NULL
);
```

La table est vidée **au début** de chaque synchronisation (avant le traitement des événements).

---

## 16. Échecs de synchronisation

Plusieurs cas d'échec possibles :

| Cause | Comportement |
|---|---|
| Pas d'Internet | Message d'erreur, tâches existantes conservées |
| URL non configurée | Message d'erreur |
| Fichier ICS invalide ou illisible | Message d'erreur |
| Erreur HTTP (404, 403...) | Message d'erreur **avec le code HTTP** (`Erreur HTTP 404 lors du téléchargement.`) |

Dans tous les cas :

- Les tâches existantes restent visibles ;
- L'application reste utilisable ;
- Le statut de la dernière synchro est mis à jour avec un message explicatif ;
- **Aucune suppression n'est effectuée** (la suppression a lieu après le téléchargement réussi).

---

## 17. Statut de la dernière synchronisation

Le statut est stocké dans `config` :

| Colonne | Rôle |
|---|---|
| `last_sync_at` | Date et heure de la dernière tentative (format ISO) |
| `last_sync_status` | `success`, `partial` ou `failed` |
| `last_sync_message` | Message explicatif (vide si succès) |

Valeurs possibles :

- `success` : synchro réussie, aucune erreur ;
- `partial` : synchro réussie, mais des événements en erreur ;
- `failed` : synchro échouée (téléchargement, lecture, etc.).

---

## 18. Exemples complets

### Exemple 1 — Événement simple

**ICS :**

```text
SUMMARY:Ranger la chambre @Mimi #3
DESCRIPTION:Mettre les vêtements dans le panier
DTSTART:20260910T080000
```

**Résultat :**

- Une tâche pour Mimi ;
- Titre : « Ranger la chambre » ;
- Description : « Mettre les vêtements dans le panier » ;
- Étoiles : 3 ;
- Moment : Matin ;
- Date : 2026-09-10.

### Exemple 2 — Événement pour tous

**ICS :**

```text
SUMMARY:Sortir les poubelles #5
DESCRIPTION:
DTSTART:20260910T190000
```

**Résultat :**

- Une tâche pour chaque membre actif ;
- Titre : « Sortir les poubelles » ;
- Étoiles : 5 ;
- Moment : Soirée ;
- Date : 2026-09-10.

### Exemple 3 — Événement sans étoiles

**ICS :**

```text
SUMMARY:Ranger le salon
DESCRIPTION:
DTSTART:20260910T100000
```

**Résultat :**

- Une tâche pour chaque membre actif ;
- Étoiles : `default_stars` (ex : 5) ;
- Moment : Matin ;
- Date : 2026-09-10.

### Exemple 4 — Événement invalide

**ICS :**

```text
SUMMARY:Ranger la chambre @Lucie #trois
DESCRIPTION:
DTSTART:20260910T080000
```

**Résultat :**

- Aucune tâche créée ;
- Une entrée dans `sync_errors` :
  - Titre : « Ranger la chambre @Lucie #trois » ;
  - Erreur : « Membre "Lucie" inconnu ; Nombre d'étoiles "trois" invalide ».

### Exemple 5 — Modification de l'agenda

**Matin :**

```text
SUMMARY:Ranger la chambre @Marie #3
DTSTART:20260910T080000
```

→ Tâche créée pour Marie.

**Après-midi : l'utilisateur modifie l'agenda :**

```text
SUMMARY:Ranger la chambre @Antoine #3
DTSTART:20260910T080000
```

**Synchronisation suivante :**

1. Suppression des tâches non terminées du jour (la tâche de Marie est supprimée) ;
2. Création des nouvelles tâches (une tâche pour Antoine).

**Résultat :** seule la tâche d'Antoine existe.

---

## 19. Ce qui n'est pas fait en V1

- **Pas de synchronisation multi-appareils** : chaque appareil a sa propre base locale.
- **Pas de synchronisation périodique** : la synchro ne se lance qu'au démarrage de l'app ou manuellement.
- **Pas d'historique** des synchronisations passées.
- **Pas de notifications** en cas d'erreur.
- **Pas de résolution automatique** des erreurs (l'utilisateur corrige son agenda).
- **Pas de fusion automatique** entre deux agendas.
- **Pas de lecture de fichier ICS local** (uniquement URL).
- **Pas de gestion du changement de date** : un événement déplacé ne crée pas de tâche pour l'ancienne date (elle est simplement absente des événements du jour).

---

## 20. Décisions de conception validées

- La source est une **URL** (pas de fichier local en V1).
- Le format du titre est `[description] [@membres] [#étoiles]`.
- Les destinataires sont indiqués par `@nom`.
- Sans destinataire, la tâche concerne tous les membres **actifs** (hors pause).
- Le nombre d'étoiles est indiqué par `#N`.
- Sans indication, la valeur `default_stars` est utilisée.
- Le moment est déterminé par **l'heure de début** de l'événement.
- L'heure de l'événement est conservée dans `task_time`.
- La description provient du champ `DESCRIPTION` (avec décodage des échappements ICS).
- Les **récurrences** (`RRULE`) sont interprétées via le package `rrule`.
- On ne synchronise que **le jour même**.
- À chaque synchronisation, les tâches **non terminées** du jour sont supprimées puis recréées à partir de l'agenda.
- Les tâches **terminées** ne sont jamais touchées.
- Les tâches des **autres jours** ne sont jamais touchées.
- Un événement invalide ne crée aucune tâche et génère une entrée dans `sync_errors`.
- Le journal des erreurs est vidé à chaque synchronisation.
- La synchronisation **au lancement** ne se lance que si `family_configured = 1` et qu'une URL ICS est renseignée.
- La synchronisation **manuelle** peut être lancée même si `family_configured = 0`.
- Les erreurs sont consultables dans un journal accessible depuis les Paramètres.

---

## 21. Structure du code

Les fichiers suivants sont **en place** :

```text
lib/
├── services/
│   └── ics_service.dart       Téléchargement, parsing et création des tâches
└── models/
    └── sync_error.dart        Modèle pour les erreurs de synchronisation
```

Le service `ics_service.dart` est responsable de :

- Télécharger le fichier ICS depuis l'URL ;
- Parser les événements (y compris les récurrences `RRULE`) ;
- Filtrer ceux du jour ;
- Supprimer les tâches non terminées du jour ;
- Convertir les événements valides en tâches ;
- Insérer les tâches en base ;
- Enregistrer les erreurs dans `sync_errors` ;
- Mettre à jour le statut de la dernière synchro.

Il est appelé depuis :

- `app.dart` — au lancement de l'application (`_runAutoSync()`) ;
- `settings_screen.dart` — via le bouton **Synchroniser**.

---

## 22. Colonnes `config` utilisées par la synchronisation

Les colonnes suivantes font partie intégrante du schéma (`database/schema.sql`) :

```sql
default_stars      INTEGER NOT NULL DEFAULT 5,
family_configured  INTEGER NOT NULL DEFAULT 0,
last_sync_at       TEXT,
last_sync_status   TEXT,
last_sync_message  TEXT
```

Elles sont créées **en même temps que la table** `config` au premier lancement de l'application. Il n'y a **aucun `ALTER TABLE` à exécuter**.

---

## 23. État actuel

| Élément | Statut |
|---|---|
| Format du titre (membres, étoiles) | 🟢 Validé |
| URL comme source | 🟢 Validé |
| Détermination du moment | 🟢 Validée |
| Périmètre temporel (jour même) | 🟢 Validé |
| Reconstruction des tâches du jour | 🟢 Validé |
| Préservation des tâches terminées | 🟢 Validé |
| Journal des erreurs | 🟢 Validé |
| Statut de la dernière synchro | 🟢 Validé |
| Gestion des récurrences (`RRULE`) | 🟢 Implémentée |
| Table `sync_errors` | 🟢 Créée |
| Colonnes `config` (5 nouvelles) | 🟢 Créées |
| Service `ics_service.dart` | 🟢 Créé |
| Interrupteur `family_configured` | 🟢 Créé |
| Bouton Synchroniser (actif) | 🟢 Implémenté |
| Synchronisation au lancement | 🟢 Implémentée |
| Synchronisation périodique | ⚪ Non implémentée |