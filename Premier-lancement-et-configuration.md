# Premier lancement & configuration

Cette page décrit le parcours utilisateur au tout premier lancement de
l'application, quand la base de données est **vide**.

Elle explique aussi comment l'application décide d'activer ou non la
synchronisation automatique de l'agenda ICS.

---

## 1. Principe général

L'application ne contient **aucune donnée au départ**.

La base est créée **vide**, à l'exception d'une unique ligne de
configuration par défaut.

C'est **l'utilisateur** qui, lors du premier lancement, remplit les
éléments indispensables au fonctionnement de la famille. Une fois ces
éléments en place, il active la configuration, ce qui déclenche la
première synchronisation : c'est **la synchronisation ICS qui peuple la
base** avec les tâches.

Autrement dit :

> Base vide → configuration → synchronisation → tâches.

---

## 2. Création de la base

### Quand ?

À la toute première ouverture de l'application sur un appareil.
`DatabaseHelper._onCreate` est appelée une seule fois.

### Ce qui est créé

Les **8 tables** décrites dans `database/schema.sql` :

- `members`
- `moments`
- `tasks`
- `rewards`
- `redemptions`
- `reward_contributions`
- `config`
- `sync_errors`

### La ligne `config` par défaut

Une seule ligne est insérée dans `config` (id = 1) :

| Champ | Valeur par défaut |
|---|---|
| `parent_pin` | `0000` |
| `ics_url` | `''` (vide) |
| `max_obtenues` | `3` (valeur du schéma) |
| `max_obtenues_limit` | `50` (valeur du schéma) |
| `default_stars` | `5` (valeur du schéma) |
| `family_configured` | `0` |
| `last_sync_*` | `NULL` |
| `message_1` .. `message_5` | messages par défaut du schéma |

> ⚠️ Le **code PIN par défaut est `0000`**. Il est vivement recommandé
> de le changer dès la première configuration (voir section 5).

---

## 3. Redirection automatique vers les Paramètres

Au lancement, `FamilyTasksApp._loadInitialState()` vérifie le nombre
de membres :

- Si **aucun membre** n'existe → l'application ouvre directement
  l'onglet **Paramètres** (index 2).
- Sinon → l'application reste sur l'onglet **Tâches** (index 0).

L'utilisateur est donc naturellement guidé vers la page de
configuration au premier lancement.

---

## 4. Les 4 éléments obligatoires

En haut de la page Paramètres, la section **« État de la famille »**
affiche un bandeau **orange** tant que la configuration n'est pas
terminée, et rappelle les 4 éléments à renseigner :

1. **Les membres de la famille**
2. **Les moments de la journée**
3. **L'adresse du fichier ICS**
4. **Le code PIN parental**

> Les réjouissances et les messages d'encouragement sont
> **optionnels** : l'application fonctionne sans eux.

### 4.1 Membres

- Section **« 👨‍👩‍👧‍👦 Membres »** dans Paramètres.
- Ajout via le bouton **+**.
- Chaque membre a : un prénom, un avatar (emoji), une couleur.
- Un membre peut être **mis en pause** (il n'apparaît plus dans les
  tâches du jour et n'est plus ciblé par la synchronisation).

### 4.2 Moments de la journée

- Section **« ⏰ Moments de la journée »** dans Paramètres.
- Chaque moment a un **nom** et une **heure de fin** unique.
- L'heure de fin sert à déterminer dans quel moment tombe une tâche
  (en fonction de l'heure de l'événement ICS).
- Les moments sont triés par heure de fin croissante.

> ⚠️ **Ajouter un moment entre deux existants** : il faut d'abord
> modifier l'heure de fin du moment précédent pour libérer un créneau,
> car les heures de fin doivent être uniques.

### 4.3 Adresse ICS

- Section **« 🔄 Synchronisation ICS »** dans Paramètres.
- Coller l'URL du fichier ICS (voir la section d'aide intégrée à
  l'application, « Comment configurer l'agenda ? », pour le détail
  pas-à-pas).
- Cliquer sur **Enregistrer**.
- Si l'URL commence par `webcal://`, la remplacer par `https://`.

### 4.4 Code PIN parental

- Section **« 🔒 Code PIN parental »** dans Paramètres.
- Saisir un nouveau code à **4 chiffres** via le pavé numérique.
- Le PIN est demandé à chaque tentative d'accès à l'onglet Paramètres.

---

## 5. Activer la configuration

Une fois les 4 éléments renseignés, activer le switch
**« Configuration terminée »** dans la section « État de la famille ».

| État du switch | `family_configured` | Effet |
|---|---|---|
| Désactivé (orange) | `0` | Synchronisation automatique **désactivée** |
| Activé (vert) | `1` | Synchronisation automatique **activée** |

> 💡 Ce switch est **l'interrupteur principal** de la synchronisation
> automatique. Le désactiver n'efface aucune donnée : il empêche
> simplement la synchro de se lancer au démarrage de l'application.

---

## 6. La synchronisation automatique

### Quand se déclenche-t-elle ?

À chaque **lancement de l'application**, dans `_runAutoSync()`.

### Conditions

1. `family_configured = 1`
2. Une URL ICS est renseignée

Si l'une de ces conditions n'est pas remplie, aucune synchro n'est
tentée.

### Ce qu'elle fait

1. Affiche un message **« Synchronisation en cours... »**
2. Télécharge le fichier ICS
3. Le parse (événements simples **et** récurrents via `RRULE`)
4. Supprime les tâches **non terminées** du jour
5. Recrée les tâches du jour depuis les événements ICS
6. Enregistre le statut (`success` / `partial` / `failed`) dans
   `config.last_sync_*`
7. Affiche un message de résultat

Pour forcer une synchro sans relancer l'application, utiliser le bouton
**Synchroniser** dans Paramètres → section « Synchronisation ICS ».

---

## 7. Après la première synchronisation

Une fois la synchro réussie :

- L'écran **Tâches** affiche les tâches du jour, regroupées par membre
  et par moment.
- L'écran **Réjouissances** est vide (les réjouissances sont
  optionnelles).
- Le bandeau « État de la famille » passe au **vert**.
- La section « Dernière synchronisation » affiche la date et le statut.

---

## 8. En cas d'erreur de synchronisation

Le statut est enregistré dans `config` et affiché dans Paramètres avec
un code couleur :

| Statut | Couleur | Signification |
|---|---|---|
| `success` | 🟢 vert | Aucune erreur |
| `partial` | 🟠 orange | Certains événements ont échoué |
| `failed` | 🔴 rouge | Échec global (réseau, URL invalide...) |

Les erreurs par événement (membre inconnu, étoiles invalides, aucun
moment correspondant...) sont enregistrées dans la table
**`sync_errors`** et consultables via le bouton **« Voir le détail »**.

> Le journal des erreurs est vidé à chaque synchronisation : il ne
> contient que les erreurs de la **dernière** tentative.

---

## 9. Résumé du parcours

```text
1. Premier lancement
   → base vide créée (8 tables + ligne config par défaut)
   → redirection automatique vers Paramètres

2. Configuration
   → ajout des membres
   → ajout des moments
   → saisie de l'URL ICS
   → changement du PIN parental
   → activation du switch « Configuration terminée »

3. Synchronisation
   → téléchargement du fichier ICS
   → création des tâches du jour
   → statut enregistré et affiché

4. Utilisation
   → écran Tâches peuplé
   → l'utilisateur valide les tâches
   → les étoiles s'accumulent
   → les réjouissances peuvent être financées
```

---

## 10. À implémenter

Pistes d'amélioration identifiées, non encore réalisées :

- **Pull-to-refresh sur l'écran Tâches** : permettre à l'utilisateur de
  relancer une synchronisation d'un simple geste, sans passer par les
  Paramètres.
- **Bouton de synchronisation sur l'écran Tâches** (ou dans le header) :
  alternative au pull-to-refresh si le geste n'est pas naturel pour
  l'utilisateur.
- **Synchronisation périodique** : relancer automatiquement la synchro
  à intervalle régulier (par exemple toutes les heures, ou à l'entrée
  dans un nouveau moment de la journée), pour que les tâches restent à
  jour même si l'application reste ouverte.