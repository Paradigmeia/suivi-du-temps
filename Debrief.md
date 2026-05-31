# Projet — Application de suivi de temps & refacturation interne
> Document de reprise de session — état au 31 mai 2026

---

## Contexte métier

**Profil utilisateur** : Responsable de dépôt dans une entreprise.  
Gestion d'un magasin de consommables, de véhicules, d'outils — au service des autres services de l'entreprise.

**Double objectif du projet** :

1. **Opérationnel** — Tracer précisément son temps au quotidien.
2. **Politique** — Produire un reporting qui justifie le poste et permet de répartir son coût entre les services bénéficiaires (*chargeback* interne). Reporting destiné uniquement au N+1.

---

## Décisions prises

### Saisie
- Tâches **pré-remplies** (liste fixe, ~20 tâches à définir).
- Saisie **en différé**, par blocs de temps (pas de chrono en temps réel).
- Blocs proposés : 15 min, 30 min, 1h, 2h + saisie libre.
- **Objectif UX absolu : moins de 15 secondes par entrée.** C'est la clé d'adoption.

### Services
- Liste **fixe**, gérée dans les paramètres (ajout / suppression possible).
- Toute tâche est attribuée à un centre facturable.
- Si non attribuable à un service précis → centre **"Commun"**.

### Répartition du "Commun"
- Les tâches "Commun" sont redistribuées dans le reporting **en post-traitement**, jamais modifiées à la source (traçabilité brute préservée).
- Méthode de répartition au choix (paramétrable) : **chiffre d'affaires** ou **résultat net** de chaque service.
- Exemple : 2h "Commun" à 35 €/h = 70 €, redistribués selon les parts de CA de chaque service.

### Coût
- **Coût monétaire réel** (pas juste des heures).
- Basé sur le **taux horaire chargé** du responsable de dépôt (issu de la dernière fiche de paie).
- Taux horaire chargé : paramétrable dans l'application (non codé en dur).
- Formule : `coût = durée × taux_horaire_chargé`.

### Accès & hébergement
- Application **web** hébergée sur un **serveur dédié** (géré par Claude Code).
- Usage **solo** (une seule personne utilise l'appli).
- Authentification : **mot de passe simple** (suffisant pour usage solo sur réseau interne).
- Reporting visible uniquement par l'utilisateur et son N+1.

---

## Architecture technique

### Stack
| Composant | Choix | Justification |
|---|---|---|
| Backend | **Node.js + Express** | Simple, léger, déployable partout |
| Base de données | **SQLite** | Zéro config, un fichier, sauvegarde triviale |
| Frontend | **HTML + JS** (ou React léger) | Chargement instantané, pas de lourdeur |
| Auth | Mot de passe en config | Suffisant pour usage solo |

### Structure de fichiers
```
mon-serveur/
│
├── server.js              ← API REST (Node.js + Express)
├── database.sqlite        ← Toutes les données
├── config.json            ← Taux horaire, mot de passe, méthode répartition
│
└── public/
    ├── mobile/            ← Interface saisie (vue mobile)
    │   └── index.html
    └── desktop/           ← Interface reporting + paramètres (vue desktop)
        └── index.html
```

**Déploiement** : un seul processus Node. Sauvegarde = `cp database.sqlite backup/`.

---

## Architecture fonctionnelle : Mobile ≠ Desktop

Ce ne sont pas deux tailles d'écran — ce sont **deux outils différents** qui partagent la même base de données. La même URL détecte l'écran et sert la bonne vue.

### Mobile — Saisie rapide
> Contexte : tu es dans le dépôt, tu viens de finir une tâche, tu as 20 secondes.

- Écran unique orienté **saisie**.
- Tâches en **gros boutons** tapables.
- Service pré-rempli selon la tâche sélectionnée (modifiable).
- Blocs de temps en gros boutons.
- Date modifiable (saisie en différé).
- Résumé du jour visible : *"Aujourd'hui : 5h30 saisies sur 8h"*.
- **Rien de plus** — pas de reporting, pas de paramètres.

**Maquette conceptuelle :**
```
┌─────────────────────────────────────────┐
│  AUJOURD'HUI  ←  Jeu 29 mai  →         │
│                                         │
│  [ Inventaire ]  [ Livraison ]          │
│  [ Véhicules  ]  [ Administratif ] [+] │
│                                         │
│  Service : [ Maintenance ▼ ]            │
│                                         │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐  │
│  │ 15mn │ │ 30mn │ │  1h  │ │  2h  │  │
│  └──────┘ └──────┘ └──────┘ └──────┘  │
│                          [Saisie libre] │
│                                         │
│  Note : ______________________          │
│                                         │
│            [ ✓ Enregistrer ]            │
└─────────────────────────────────────────┘
```

### Desktop — Analyse et reporting
> Contexte : tu es à ton bureau, tu fais ton bilan.

- Interface **complète et détaillée**.
- 3 onglets principaux + 1 onglet paramètres caché.

---

## Les 4 écrans de l'application

| Écran | Plateforme | Rôle |
|---|---|---|
| **Saisie** | Mobile (+ desktop) | Entrée rapide des tâches |
| **Historique** | Desktop | Liste filtrée, édition, suppression |
| **Reporting** | Desktop | Mensuel, répartition par service, coût total, export |
| **Paramètres** | Desktop | Services, tâches prédéfinies, taux horaire, méthode répartition |

---

## Modèle de données

```
SERVICES
─────────────────
id
nom
chiffre_affaires
résultat_net
actif (bool)

TÂCHES PRÉDÉFINIES
──────────────────────────
id
libellé
service_par_défaut (nullable)
catégorie
saisonnière (bool)          ← à confirmer

SAISIES
──────────────────
id
date
tâche_id (ou libellé libre)
service_id
durée_minutes
note (optionnel)
coût_calculé

PARAMÈTRES
──────────────────
taux_horaire_chargé
méthode_répartition (CA | RN)
mot_de_passe (hashé)
```

---

## Format du reporting mensuel (desktop)

```
RAPPORT — Mai 2025
═══════════════════════════════════════════════════════

Temps total saisi    : 142h sur 168h ouvrées (85%)
Coût total chargé    : 4 260 €

┌─────────────────┬────────┬──────────┬────────────────┐
│ Service         │ Heures │  % temps │  Coût imputé   │
├─────────────────┼────────┼──────────┼────────────────┤
│ Maintenance     │  48h   │   34%    │   1 440 €      │
│ Informatique    │  22h   │   15%    │     660 €      │
│ RH              │  18h   │   13%    │     540 €      │
│ Direction       │  12h   │    8%    │     360 €      │
│ (Commun réparti)│  42h   │   30%    │   1 260 €ᵣ     │
└─────────────────┴────────┴──────────┴────────────────┘
         ᵣ réparti selon part de CA de chaque service

+ Détail des tâches les plus chronophages ce mois-ci
+ Export PDF / impression
```

---

## Tâches prédéfinies — état actuel (incomplet)

Confirmées lors de la discussion :

| Catégorie | Tâche |
|---|---|
| Garage / Véhicules | Établir un bon de commande garage |
| Commandes / Stock | Réceptionner une commande et la traiter |
| Commandes / Stock | Faire une commande de consommables |

Catégories identifiées (à compléter) :

| Catégorie | Exemples à valider |
|---|---|
| **Garage / Véhicules** | Bon de commande garage, Suivi entretien véhicule, Contrôle kilométrage |
| **Commandes / Stock** | Commande consommables, Réception et traitement commande, Inventaire |
| **Administratif** | Rapport hebdomadaire, Réunion, Classement / archivage |
| **Interventions** | Prêt d'outillage, Livraison interne, Dépannage |

> **⚠ Action requise** : Compléter la liste pour atteindre ~20 tâches couvrant 90% des journées. C'est le carburant principal de l'appli.

---

## Points ouverts — à trancher avant de coder

| # | Question | Impact |
|---|---|---|
| 1 | **"Adaptée à la saison"** sur mobile : ergonomie saisie, ou tâches saisonnières qui remontent selon le mois ? | UX mobile |
| 2 | **Compléter la liste des tâches** (~20 au total) | Données initiales |
| 3 | **Liste des services** avec leurs noms exacts | Données initiales |
| 4 | **Taux horaire chargé** (approximatif, issu de la fiche de paie) | Calcul des coûts |

---

## Ce qui est acté et ne change plus

- ✅ Stack : Node.js + Express + SQLite
- ✅ Hébergement : serveur dédié, géré par Claude Code
- ✅ Auth : mot de passe simple
- ✅ Mobile = saisie uniquement / Desktop = reporting complet
- ✅ Répartition "Commun" en post-traitement, données brutes inchangées
- ✅ Méthode de répartition paramétrable (CA ou RN)
- ✅ Taux horaire chargé dans les paramètres (non codé en dur)
- ✅ Export / impression du reporting mensuel

---

*Reprise : répondre aux 4 points ouverts ci-dessus, puis démarrer le code.*
