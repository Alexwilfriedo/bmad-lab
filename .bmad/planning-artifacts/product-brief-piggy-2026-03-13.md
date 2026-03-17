---
stepsCompleted: [1, 2, 3, 4, 5]
inputDocuments:
  - brainstorming/brainstorming-session-2026-03-13-1828.md
date: 2026-03-13
author: Alexwilfriedo
project_name: Piggy
---

# Product Brief: Piggy

## Executive Summary

**Piggy** est un assistant financier familial qui transforme la gestion des dépenses en jeu collectif. Contrairement aux apps de finance personnelle existantes (Bankin', YNAB, Tricount), Piggy est conçu dès le départ pour la famille : chaque membre — parent gestionnaire, co-parent passif, ado, ou grand-parent contributeur — dispose d'une expérience adaptée à ses besoins.

La proposition de valeur unique : _"La seule app où les enfants VEULENT tracker leurs dépenses et où les parents ne stressent plus sur le budget."_

---

## Core Vision

### Problem Statement

Les familles n'ont pas d'outil adapté pour gérer leurs finances ensemble. Les solutions existantes sont conçues pour l'individu, créent de l'anxiété avec des chiffres bruts, et n'engagent pas les membres non-gestionnaires (ados, co-parents passifs).

### Problem Impact

- Stress de fin de mois pour les parents gestionnaires
- Conflits familiaux sur l'argent ("qui a dépensé quoi ?")
- Enfants non éduqués à la gestion financière
- Contributeurs externes (grands-parents) exclus du système familial

### Why Existing Solutions Fall Short

| Solution      | Limite principale                                              |
| ------------- | -------------------------------------------------------------- |
| Bankin'/Linxo | Individuel, connexion bancaire obligatoire, interface complexe |
| YNAB          | Courbe d'apprentissage élevée, pas conçu pour la famille       |
| Tricount      | Partage de dépenses ponctuelles, pas suivi de budget           |
| Excel/Notion  | Manuel, pas engageant, pas mobile-friendly                     |

### Proposed Solution

Piggy réinvente le suivi financier familial avec :

- **Interface conversationnelle** avec personnalité adaptée (fun pour ados, sérieux pour parents)
- **Dashboard "ce qu'il reste"** plutôt que "ce qu'on a dépensé" — moins anxiogène
- **Gamification familiale** : défis économie, équipes, récompenses réelles
- **Zéro friction** : mode invité sans compte, scan ticket OCR, 3 catégories seulement

### Key Differentiators

| Pilier           | Description                                  | Avantage compétitif                 |
| ---------------- | -------------------------------------------- | ----------------------------------- |
| Famille-first    | Architecture et UX conçues pour le collectif | ≠ Apps individuelles adaptées       |
| Personnage Piggy | Assistant avec personnalité et ton adapté    | ≠ Interfaces froides et génériques  |
| Anti-anxiété     | Philosophie produit, pas simple feature      | ≠ Dashboards de chiffres stressants |
| Gamification     | Économiser = jouer ensemble                  | ≠ Tracking passif et culpabilisant  |

---

## Target Users

### Primary Users

**Sophie (42 ans) — Parent Gestionnaire**

- **Contexte** : Mère de 2 enfants, gère le budget familial, travaille à temps plein
- **Problème vécu** : Manque de visibilité, dépenses "invisibles", stress fin de mois
- **Workaround actuel** : Excel + relevés bancaires manuels
- **Besoin** : Vue temps réel de TOUTES les dépenses familiales
- **Moment "aha"** : "Enfin je vois où passe l'argent sans demander à tout le monde"

**Marc (45 ans) — Co-parent Passif**

- **Contexte** : Père, laisse Sophie gérer, "pas envie de se prendre la tête"
- **Problème vécu** : Apps trop complexes, abandonne après 3 jours
- **Workaround actuel** : Aucun — délègue tout
- **Besoin** : Zéro effort, contribution sans friction
- **Moment "aha"** : "Je scanne, c'est fait. C'est tout."

**Lucas (16 ans) — Ado avec argent de poche**

- **Contexte** : Lycéen, reçoit 50€/mois, veut plus d'autonomie
- **Problème vécu** : Argent qui file sans savoir où, apps "pour vieux"
- **Workaround actuel** : Aucun — dépense et voit après
- **Besoin** : Fun, objectifs visuels, prouver qu'il gère
- **Moment "aha"** : "J'ai économisé 30€ ce mois, mes parents me font confiance"

### Secondary Users

**Mamie Françoise (70 ans) — Contributrice Occasionnelle**

- **Contexte** : Grand-mère, contribue aux cadeaux/vacances
- **Problème vécu** : Peur de la technologie, apps trop complexes
- **Besoin** : Contribuer sans créer de compte
- **Moment "aha"** : "J'ai cliqué sur le lien et c'est fait"

### User Journey

| Étape           | Sophie                          | Marc                      | Lucas                         |
| --------------- | ------------------------------- | ------------------------- | ----------------------------- |
| Découverte      | Recherche "budget familial app" | Sophie lui montre         | Parents l'invitent            |
| Onboarding      | Crée la famille, invite membres | Accepte invitation 1 clic | Accepte + choisit avatar      |
| Premier usage   | Configure les budgets           | Scanne son premier ticket | Voit sa jauge argent de poche |
| Moment aha      | Voit le dashboard complet       | "C'était rapide"          | Gagne son premier badge       |
| Usage quotidien | Check dashboard, ajuste         | Scanne quand il paie      | Suit objectifs, défis         |

---

## Success Metrics

### North Star Metric

- **V1** : Familles avec ≥ 2 membres actifs/semaine
- **V2** : Familles avec ≥ 3 membres actifs/semaine (après validation gamification)

### User Success Metrics

| Persona | Indicateur                | Cible    |
| ------- | ------------------------- | -------- |
| Sophie  | Premier dashboard complet | < 10 min |
| Marc    | Première dépense scannée  | < 2 min  |
| Lucas   | Premier badge gagné       | < 5 min  |

### Business Objectives

| Horizon | Métrique                      | Cible |
| ------- | ----------------------------- | ----- |
| 3 mois  | Familles actives (2+ membres) | 500   |
| 12 mois | Familles actives              | 5 000 |
| 12 mois | Conversion premium            | 3%    |

### Key Performance Indicators

| KPI                     | Définition                               | Cible V1  |
| ----------------------- | ---------------------------------------- | --------- |
| Familles actives        | ≥ 2 membres actifs/semaine               | 500       |
| Taux adoption famille   | % membres invités qui rejoignent         | > 70%     |
| Family Engagement Score | (membres actifs × interactions) / taille | À définir |
| Cross-generation Usage  | % familles parent + ado actifs           | > 30%     |
| Rétention D7/D30        | % familles actives après X jours         | 60% / 40% |
| K-factor (viralité)     | Invitations × taux conversion            | > 0.5     |

---

## MVP Scope

### Core Features

| Feature                        | Description                                     | Persona cible |
| ------------------------------ | ----------------------------------------------- | ------------- |
| Création famille + invitations | Créer un espace familial et inviter les membres | Sophie        |
| Dashboard "ce qu'il reste"     | Vue centrale du budget restant, pas dépensé     | Sophie        |
| Scan ticket OCR + fallback     | Scanner tickets avec saisie rapide si échec     | Marc          |
| 3 catégories                   | Essentiel / Plaisir / Épargne                   | Tous          |
| Mode invité par lien           | Contribuer sans créer de compte                 | Mamie         |
| Objectif visuel ado            | Barre de progression vers un achat souhaité     | Lucas         |
| Premier badge économie         | Récompense pour premier objectif atteint        | Lucas         |
| Onboarding guidé multi-membres | Bloqué tant que 2+ membres n'ont pas contribué  | Tous          |
| Rappels membres inactifs       | Notifications intelligentes pour réengager      | Tous          |

### Out of Scope MVP

| Feature                          | Raison                                   | Version cible |
| -------------------------------- | ---------------------------------------- | ------------- |
| Connexion bancaire               | Complexité réglementaire, frein adoption | V2            |
| Défis familiaux complets         | Valider gamification basique d'abord     | V2            |
| Personnage Piggy conversationnel | Complexité IA                            | V2            |
| Spotify Wrapped annuel           | Besoin de data historique                | V3            |
| Mode WhatsApp/SMS                | Canal alternatif, pas core               | V3            |
| Prédiction proactive             | Besoin de ML + data                      | V3            |

### MVP Success Criteria

| Critère                 | Seuil | Décision               |
| ----------------------- | ----- | ---------------------- |
| Familles actives 3 mois | ≥ 500 | Go V2                  |
| Rétention D30           | > 30% | Produit viable         |
| Cross-generation        | > 20% | Différenciateur validé |
| NPS                     | > 30  | Satisfaction minimale  |

### Risques techniques identifiés

| Risque                     | Probabilité | Mitigation                         |
| -------------------------- | ----------- | ---------------------------------- |
| OCR défaillant             | Moyenne     | Fallback saisie rapide obligatoire |
| Adoption partielle famille | Élevée      | Onboarding multi-membres bloquant  |
| Ado n'accroche pas         | Élevée      | Objectif visuel concret + badge    |

### Future Vision

**V2 (6-12 mois)**

- Personnage Piggy avec ton adapté par profil
- Défis économie familiale complets
- Profils avancés avec permissions parentales
- Connexion bancaire optionnelle

**V3 (12-24 mois)**

- Prédiction proactive IA
- Mode conversationnel WhatsApp
- Wrapped annuel financier
- Marketplace de défis communautaires
