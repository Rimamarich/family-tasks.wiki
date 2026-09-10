# Synchronisation ICS — Family Tasks V1

## 1. Objectif

Ce document décrit le fonctionnement de la synchronisation entre le fichier ICS de l'agenda familial et la base de données SQLite de Family Tasks.

L'objectif est simple :

> L'agenda est la source de vérité pour les tâches. L'application lit cet agenda et reconstruit les tâches du jour à chaque synchronisation.

La synchronisation est manuelle (bouton dans les paramètres) ou automatique (à l'ouverture de l'application, si la configuration familiale est terminée).

## 2. Principe général

À chaque synchronisation, l'application :

1. Télécharge le fichier ICS depuis une URL
2. Lit les événements du jour
3. Supprime toutes les tâches non terminées du jour dans la base
4. Recrée les tâches du jour à partir des événements valides

L'agenda est la source de vérité. À chaque synchro, l'état de l'application est aligné sur l'état de l'agenda.

```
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

## 3. Source du fichier ICS

Le fichier ICS est accessible via une **URL**.

Cette URL est configurée dans les paramètres, dans la section Synchronisation ICS, et stockée dans :

```
config.ics_url
```

Exemple d'URL : une adresse Google Agenda partagée, un lien Nextcloud, etc.

## 4. Format des événements ICS

Chaque événement ICS contient :

- un **titre** (`SUMMARY`) ;
- une **description** (`DESCRIPTION`) ;
- une **date de début** (`DTSTART`) ;
- une **date de fin** (`DTEND`) ;
- un **identifiant unique** (`UID`).

### Format attendu du titre

Le titre doit respecter la syntaxe suivante :

```
[Description de la tâche] [@membres] [#étoiles]
```

### Exemples

**Tâche pour un seul membre avec étoiles :**
```
Ranger la chambre @Mimi #3
```

**Tâche pour plusieurs membres avec étoiles :**
```
Mettre la table @Marie @Antoine #2
```

**Tâche pour tous les membres avec étoiles :**
```
Sortir les poubelles #5
```

**Tâche pour tous les membres sans étoiles (utilise default_stars) :**
```
Ranger le salon
```

## 5. Destinataires (@membres)

Les destinataires sont indiqués par `@nom` dans le titre de l'événement.

| Cas | Comportement |
|---|---|
| `@Marie` | Une tâche pour Marie |
| `@Marie @Antoine` | Deux tâches indépendantes (une pour chaque) |
| Aucun `@` | Une tâche pour chaque membre actif |

**Membres actifs** : tous les membres dont `pause = 0`. Les membres en pause sont exclus.

### Membre inconnu

Si un `@membre` ne correspond à aucun membre en base, l'événement est considéré comme invalide. Aucune tâche n'est créée pour cet événement, et une erreur est consignée dans le journal.

## 6. Étoiles (#N)

Le nombre d'étoiles est indiqué par `#N` dans le titre de l'événement.

| Cas | Comportement |
|---|---|
| `#3` | La tâche rapporte 3 étoiles |
| Aucun `#N` | Utilise la valeur `config.default_stars` |
| `#trois`, `#abc`, `#-1` | Erreur, aucune tâche créée |
| Plusieurs `#N` | Erreur, aucune tâche créée |

### Étoiles par défaut

Un paramètre `default_stars` est stocké dans `config` et modifiable dans les paramètres. Valeur initiale proposée : 5.

Il est utilisé quand le titre de l'événement ne contient aucun `#N`.

## 7. Moment de la journée

Le moment n'est **pas** indiqué dans le fichier ICS.

Il est déterminé automatiquement par l'application à partir de l'**heure de début** de l'événement (`DTSTART`).

**Règle** : le moment est le premier dont l'heure de fin est postérieure à l'heure de début de l'événement.

**Exemple** avec les moments par défaut :

| Moment | Heure de fin |
|---|---|
| Matin | 10:30 |
| Temps de midi | 13:00 |
| Après-midi | 18:00 |
| Soirée | 19:30 |
| Fin de soirée | 21:30 |

- Un événement débutant à 08:00 → moment « Matin » (08:00 < 10:30)
- Un événement débutant à 12:30 → moment « Temps de midi » (12:30 < 13:00)
- Un événement débutant à 22:00 → moment « Fin de soirée » (par défaut, dernier moment)

## 8. Description

La description de la tâche provient du champ `DESCRIPTION` de l'événement ICS.

Si le champ est vide ou absent, la tâche n'a pas de description.

## 9. Périmètre temporel

**On ne synchronise que le jour même.**

- Les événements passés sont ignorés.
- Les événements futurs ne créent pas de tâches à l'avance.
- Les événements répétés (`RRULE`) produisent une tâche par jour, mais uniquement pour aujourd'hui.

C'est l'agenda qui gère les répétitions et les occurrences futures. L'application ne lit que ce qui se passe aujourd'hui.

## 10. Reconstruction des tâches du jour

À chaque synchronisation, l'application :

1. Supprime toutes les tâches non terminées d'aujourd'hui
2. Recrée toutes les tâches du jour à partir du fichier ICS

### Pourquoi cette approche

L'agenda est la source de vérité. Plutôt que de comparer chaque tâche existante avec chaque événement de l'agenda (ce qui serait coûteux pour des événements répétés sur plusieurs mois), on efface simplement les tâches non terminées du jour et on les recrée.

Cette approche :

- **Simplifie** : pas besoin de comparer les tâches une par une
- **Uniformise** : un changement de destinataire, d'heure, de date ou de contenu est traité de la même façon
- **Est robuste** : l'état de l'application correspond toujours à l'état de l'agenda
- **Est performante** : quelques opérations SQL au lieu de centaines de comparaisons

### Ce qui est préservé

- **Les tâches terminées** : jamais touchées, elles restent en base comme historique
- **Les tâches des autres jours** : passées ou futures, elles ne sont pas concernées
- **Toutes les autres données** : membres, réjouissances, contributions, moments

### Ce qui est supprimé

- **Uniquement** les tâches du jour dont `completed = 0`

### Ce qui est créé

- Les nouvelles tâches, une par membre destinataire, à partir des événements valides du jour

### Conséquences

| Situation | Résultat |
|---|---|
| Événement modifié (titre, description, étoiles, heure) | La tâche non terminée est recréée avec les nouvelles valeurs |
| Destinataire modifié (`@Marie` → `@Antoine`) | La tâche de Marie est supprimée, celle d'Antoine est créée |
| Date modifiée | L'événement n'est plus dans les événements du jour → aucune tâche créée pour cette occurrence. Les jours suivants, si l'événement est dans les événements du jour, la tâche sera créée normalement |
| Événement répété | Aucun problème : à chaque jour, on recrée les tâches du jour à partir de l'agenda |
| Événement supprimé de l'agenda | La tâche non terminée est supprimée à la prochaine synchro |

## 11. Règle anti-doublon

Chaque tâche est identifiée par le triplet :

```
ics_uid + task_date + member_id
```

Contrainte SQLite :

```sql
UNIQUE (ics_uid, task_date, member_id)
```

**Conséquences :**

- Un événement pour plusieurs membres produit plusieurs lignes (une par membre), sans conflit
- Une même synchronisation lancée deux fois ne crée pas de doublon (mais la deuxième synchro supprime et recrée, donc au final il n'y a toujours qu'une tâche par membre)
- Un événement répété produit une ligne par jour (une seule par date)

## 12. Tâches terminées

Une tâche terminée (`completed = 1`) n'est **jamais** supprimée ni modifiée par la synchronisation.

Elle reste en base comme historique, même si l'événement correspondant a été supprimé ou modifié dans l'agenda.

**Raison** : cela évite qu'une modification ultérieure du fichier ICS ne modifie rétroactivement une tâche déjà validée et les étoiles déjà attribuées.

## 13. Conditions de synchronisation

Pour que la synchronisation puisse se lancer, il faut :

1. **`config.family_configured = 1`** (l'utilisateur a validé sa configuration)
2. **Une URL ICS** renseignée et non vide

Si ces conditions ne sont pas remplies, la synchronisation ne se lance pas.

### Au premier lancement

Tant que `family_configured = 0`, la synchronisation automatique ne se lance jamais.

L'utilisateur configure ses 5 éléments essentiels (membres, moments, étoiles par défaut, URL ICS, code PIN), puis bascule l'interrupteur « Configuration terminée » dans les paramètres.

Une fois basculé, la synchronisation automatique s'active.

## 14. Déclenchement de la synchronisation

### Synchronisation automatique

À chaque ouverture de l'application, si `family_configured = 1` :

1. Téléchargement du fichier ICS
2. Suppression des tâches non terminées du jour
3. Création des nouvelles tâches
4. Mise à jour du journal des erreurs

### Synchronisation manuelle

Un bouton « Synchroniser » dans les paramètres, dans la section Synchronisation ICS.

Ce bouton est actif si l'URL est renseignée, même si `family_configured = 0` (utile pour tester avant de valider la configuration).

## 15. Journal des erreurs

À chaque synchronisation, le journal des erreurs est **entièrement vidé** puis rempli avec les nouvelles erreurs.

**Résultat :**

- **Journal vide** → tout s'est bien passé
- **Journal non vide** → il y a des erreurs à corriger

### Contenu du journal

Pour chaque événement en erreur :

- Le titre de l'événement
- La ou les raisons de l'erreur

**Exemple :**

```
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

Dans la section Synchronisation ICS des paramètres :

**Aucune erreur :**

```
✓ Dernière synchronisation : 10 septembre 2026 à 14h32
   Aucune erreur détectée.
```

**Erreurs détectées :**

```
⚠️ Dernière synchronisation : 10 septembre 2026 à 14h32
   2 événements n'ont pas pu être importés.
   [Voir les détails]
```

**Échec de synchronisation :**

```
✗ Dernière synchronisation : 10 septembre 2026 à 14h32
   Échec : impossible de télécharger le fichier ICS.
   Vérifiez votre connexion et l'adresse du fichier.
   [Réessayer]
```

### Table `sync_errors`

```sql
CREATE TABLE sync_errors (
  id INTEGER PRIMARY KEY,
  event_title TEXT NOT NULL,
  error_message TEXT NOT NULL,
  created_at TEXT NOT NULL
);
```

La table est vidée au début de chaque synchronisation.

## 16. Échecs de synchronisation

Plusieurs cas d'échec possibles :

| Cause | Comportement |
|---|---|
| Pas d'Internet | Message d'erreur, tâches existantes conservées |
| URL non configurée | Message d'erreur |
| Fichier ICS invalide ou illisible | Message d'erreur |
| Erreur HTTP (404, 403...) | Message d'erreur avec le code |

Dans tous les cas :

- Les tâches existantes restent visibles
- L'application reste utilisable
- Le statut de la dernière synchro est mis à jour avec un message explicatif
- Aucune suppression n'est effectuée (la suppression a lieu après le téléchargement réussi)

## 17. Statut de la dernière synchronisation

Le statut est stocké dans `config` :

| Colonne | Rôle |
|---|---|
| `last_sync_at` | Date et heure de la dernière tentative (format ISO) |
| `last_sync_status` | `success`, `partial` ou `failed` |
| `last_sync_message` | Message explicatif (vide si succès) |

Valeurs possibles :

- `success` : synchro réussie, aucune erreur
- `partial` : synchro réussie, mais des événements en erreur
- `failed` : synchro échouée (téléchargement, lecture, etc.)

## 18. Exemples complets

### Exemple 1 — Événement simple

**ICS :**
```
SUMMARY:Ranger la chambre @Mimi #3
DESCRIPTION:Mettre les vêtements dans le panier
DTSTART:20260910T080000
```

**Résultat :**
- Une tâche pour Mimi
- Titre : « Ranger la chambre »
- Description : « Mettre les vêtements dans le panier »
- Étoiles : 3
- Moment : Matin
- Date : 2026-09-10

### Exemple 2 — Événement pour tous

**ICS :**
```
SUMMARY:Sortir les poubelles #5
DESCRIPTION:
DTSTART:20260910T190000
```

**Résultat :**
- Une tâche pour chaque membre actif
- Titre : « Sortir les poubelles »
- Étoiles : 5
- Moment : Soirée
- Date : 2026-09-10

### Exemple 3 — Événement sans étoiles

**ICS :**
```
SUMMARY:Ranger le salon
DESCRIPTION:
DTSTART:20260910T100000
```

**Résultat :**
- Une tâche pour chaque membre actif
- Étoiles : `default_stars` (ex: 5)
- Moment : Matin
- Date : 2026-09-10

### Exemple 4 — Événement invalide

**ICS :**
```
SUMMARY:Ranger la chambre @Lucie #trois
DESCRIPTION:
DTSTART:20260910T080000
```

**Résultat :**
- Aucune tâche créée
- Une entrée dans `sync_errors` :
  - Titre : « Ranger la chambre @Lucie #trois »
  - Erreur : « Membre "Lucie" inconnu ; Nombre d'étoiles "trois" invalide »

### Exemple 5 — Modification de l'agenda

**Matin :**
```
SUMMARY:Ranger la chambre @Marie #3
DTSTART:20260910T080000
```
→ Tâche créée pour Marie

**Après-midi :** L'utilisateur modifie l'agenda :
```
SUMMARY:Ranger la chambre @Antoine #3
DTSTART:20260910T080000
```

**Synchronisation suivante :**
1. Suppression des tâches non terminées du jour (la tâche de Marie est supprimée)
2. Création des nouvelles tâches (une tâche pour Antoine)

**Résultat :** seule la tâche d'Antoine existe

## 19. Ce qui n'est pas fait en V1

- **Pas de synchronisation multi-appareils** : chaque appareil a sa propre base locale
- **Pas d'historique** des synchronisations passées
- **Pas de notifications** en cas d'erreur
- **Pas de résolution automatique** des erreurs (l'utilisateur corrige son agenda)
- **Pas de fusion automatique** entre deux agendas
- **Pas de lecture de fichier ICS local** (uniquement URL)
- **Pas de gestion du changement de date** : un événement déplacé ne crée pas de tâche pour l'ancienne date (elle est simplement absente des événements du jour)

## 20. Décisions de conception validées

- La source est une URL (pas de fichier local en V1).
- Le format du titre est `[description] [@membres] [#étoiles]`.
- Les destinataires sont indiqués par `@nom`.
- Sans destinataire, la tâche concerne tous les membres actifs.
- Le nombre d'étoiles est indiqué par `#N`.
- Sans indication, la valeur `default_stars` est utilisée.
- Le moment est déterminé par l'heure de début de l'événement.
- La description provient du champ `DESCRIPTION`.
- On ne synchronise que le jour même.
- **À chaque synchronisation, les tâches non terminées du jour sont supprimées puis recréées à partir de l'agenda.**
- **Les tâches terminées ne sont jamais touchées.**
- **Les tâches des autres jours ne sont jamais touchées.**
- Un événement invalide ne crée aucune tâche et génère une entrée dans `sync_errors`.
- Le journal des erreurs est vidé à chaque synchronisation.
- La synchronisation ne se lance que si `family_configured = 1`.
- L'utilisateur contrôle l'activation via un interrupteur dans les paramètres.
- Les erreurs sont consultables dans un journal accessible depuis les paramètres.

## 21. Structure du code

À créer dans le cadre de la synchronisation :

```
lib/
├── services/
│   └── ics_service.dart       Téléchargement, parsing et création des tâches
└── models/
    └── sync_error.dart        Modèle pour les erreurs de synchronisation
```

Le service `ics_service.dart` sera responsable de :

1. Télécharger le fichier ICS depuis l'URL
2. Parser les événements
3. Filtrer ceux du jour
4. Supprimer les tâches non terminées du jour
5. Convertir les événements valides en tâches
6. Insérer les tâches en base
7. Enregistrer les erreurs dans `sync_errors`
8. Mettre à jour le statut de la dernière synchro

## 22. Colonnes à ajouter dans `config`

```sql
ALTER TABLE config ADD COLUMN default_stars INTEGER NOT NULL DEFAULT 5;
ALTER TABLE config ADD COLUMN family_configured INTEGER NOT NULL DEFAULT 0;
ALTER TABLE config ADD COLUMN last_sync_at TEXT;
ALTER TABLE config ADD COLUMN last_sync_status TEXT;
ALTER TABLE config ADD COLUMN last_sync_message TEXT;
```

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
| Table `sync_errors` | 🟡 À créer |
| Colonnes `config` (5 nouvelles) | 🟡 À créer |
| Service `ics_service.dart` | 🟡 À créer |
| Interrupteur `family_configured` | 🟡 À créer |
| Bouton Synchroniser (actif) | 🟡 À implémenter |
| Synchronisation automatique | 🟡 À implémenter |