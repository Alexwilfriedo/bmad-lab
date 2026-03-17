---
stepsCompleted:
  [
    step-01-init,
    step-02-discovery,
    step-02b-vision,
    step-02c-executive-summary,
    step-03-success,
    step-04-journeys,
    step-05-domain,
    step-06-innovation,
    step-07-project-type,
    step-08-scoping,
    step-09-functional,
    step-10-nonfunctional,
    step-11-polish,
    step-12-complete,
  ]
inputDocuments:
  - product-brief-piggy-2026-03-13.md
  - brainstorming/brainstorming-session-2026-03-13-1828.md
workflowType: 'prd'
documentCounts:
  briefs: 1
  research: 0
  brainstorming: 1
  projectDocs: 0
classification:
  projectType: web_app + mobile_app (PWA)
  domain: fintech
  complexity: medium
  projectContext: greenfield
  pilotMarket: Côte d'Ivoire
  currency: XOF (FCFA)
  language: fr
vision:
  pivot: true
  pivotDate: 2026-03-13
  concept: 'Gestion de tontines + cercles économiques familiaux'
  tagline: "L'app qui digitalise et connecte tous tes cercles économiques"
  coreJob: 'Gérer mes multiples cercles économiques (tontines, famille, épargne collective)'
  differentiator: 'Multi-cercles dans UNE app vs apps mono-groupe'
  marketFit: 'Digitaliser comportements existants (tontines 85%+ économie informelle)'
---

# Product Requirements Document - Piggy

**Author:** Alexwilfriedo
**Date:** 2026-03-13

## Executive Summary

**Piggy** est une application mobile (PWA) qui digitalise et connecte les cercles économiques des familles ivoiriennes : tontines, contributions familiales, et épargne collective.

**Marché cible** : Côte d'Ivoire (pilote), où 85%+ de l'économie est informelle et les tontines constituent le principal mécanisme d'épargne et de crédit.

**Problème** : Les tontines sont gérées manuellement (cahiers, WhatsApp, mémoire), créant des conflits sur "qui a payé quoi" et limitant la visibilité sur ses multiples engagements financiers.

**Solution** : Une app unique pour gérer tous ses cercles économiques — tracker les tours de tontine, les contributions familiales, et l'épargne collective — avec rappels automatiques et historique transparent.

**Proposition de valeur** : _"L'app qui digitalise et connecte tous tes cercles économiques — tontines, famille, épargne collective."_

### What Makes This Special

| Différenciateur       | Description                                                    |
| --------------------- | -------------------------------------------------------------- |
| Multi-cercles         | Une app pour TOUS ses cercles (vs apps mono-groupe)            |
| Digitalise l'existant | Améliore les tontines plutôt que créer un nouveau comportement |
| Confiance             | Historique transparent, moins de conflits                      |
| Famille élargie-first | Conçu pour les réalités africaines                             |

**Core insight** : Les familles africaines ne gèrent pas "un budget" — elles gèrent des relations économiques à travers plusieurs cercles. Piggy connecte ces cercles.

## Project Classification

| Dimension     | Valeur             |
| ------------- | ------------------ |
| Type          | PWA (Web + Mobile) |
| Domaine       | Fintech            |
| Complexité    | Moyenne            |
| Contexte      | Greenfield         |
| Marché pilote | Côte d'Ivoire      |
| Devise        | XOF (FCFA)         |
| Langue        | Français           |

## Success Criteria

### User Success

| Critère                  | Indicateur mesurable                                 |
| ------------------------ | ---------------------------------------------------- |
| Adjoua (gérante tontine) | Temps pour tracker un tour complet < 2 min           |
| Adjoua                   | Zéro conflit "qui a payé" grâce à l'historique       |
| Kouamé (multi-cercles)   | Voit tous ses engagements en 1 écran                 |
| Aya (étudiante)          | Reçoit rappel avant échéance, ne rate plus de tour   |
| Tous                     | "Je sais exactement où j'en suis dans chaque cercle" |

**Moment aha** : "Enfin je vois tout au même endroit, plus besoin de fouiller WhatsApp"

### Business Success

| Horizon | Métrique                                     | Cible  |
| ------- | -------------------------------------------- | ------ |
| 3 mois  | Cercles actifs (≥3 membres, ≥2 transactions) | 200    |
| 3 mois  | Utilisateurs actifs                          | 1 000  |
| 6 mois  | Cercles actifs                               | 1 000  |
| 6 mois  | Rétention M3 (cercles)                       | > 50%  |
| 12 mois | Utilisateurs actifs                          | 10 000 |

### Technical Success

| Critère             | Cible                                            |
| ------------------- | ------------------------------------------------ |
| Disponibilité       | 99.5%                                            |
| Temps de chargement | < 3s sur 3G                                      |
| Offline-first       | Saisie possible sans connexion                   |
| Sync                | Données synchronisées en < 30s après reconnexion |

### Measurable Outcomes

- **NPS** > 40
- **Taux d'invitation** > 2 membres invités/utilisateur
- **Conflits résolus** : 80% disent "moins de disputes sur l'argent"

## Product Scope

### MVP - Minimum Viable Product

| Feature                      | Description                           |
| ---------------------------- | ------------------------------------- |
| Créer un cercle              | Tontine ou groupe d'épargne           |
| Inviter des membres          | Par lien ou numéro de téléphone       |
| Enregistrer une contribution | Qui a donné combien, quand            |
| Voir l'historique            | Transparent pour tous les membres     |
| Rappels automatiques         | Avant les échéances                   |
| Multi-cercles                | Un utilisateur dans plusieurs cercles |

### Growth Features (Post-MVP)

- Intégration Mobile Money (Orange Money, Wave)
- Gestion des tours automatique
- Statistiques et rapports
- Mode "famille" avec contributions privées

### Vision (Future)

- Crédit communautaire (scoring basé sur historique tontine)
- Marketplace de cercles
- API pour partenaires (microfinance, coopératives)

## User Journeys

### Adjoua — Gérante de Tontine

**Situation** : Adjoua (38 ans) gère une tontine de 12 femmes du marché. Collecte 25 000 FCFA/mois de chacune, remet le pot (300 000 FCFA) à une membre. Gère au cahier, disputes fréquentes.

| Étape          | Action                               | Émotion     |
| -------------- | ------------------------------------ | ----------- |
| Découverte     | Une amie lui montre Piggy            | Curieuse    |
| Onboarding     | Crée cercle "Tontine Marché"         | Concentrée  |
| Invitation     | Envoie lien WhatsApp aux 12 membres  | Espoir      |
| Premier tour   | Enregistre contributions             | Soulagée    |
| Moment aha     | Fatou conteste → montre l'historique | Victorieuse |
| Usage régulier | Rappels automatiques                 | Sereine     |

### Kouamé — Multi-cercles

**Situation** : Kouamé (42 ans) est dans 3 cercles : tontine bureau, contribution familiale, épargne mariage fille. Perd le fil.

| Étape          | Action                                         | Émotion             |
| -------------- | ---------------------------------------------- | ------------------- |
| Découverte     | Sa femme l'inscrit                             | Passif              |
| Onboarding     | Rejoint 3 cercles via liens                    | "Encore une app..." |
| Premier usage  | Voit dashboard : 3 cercles, échéances          | Surpris             |
| Moment aha     | Rappel : "15 000 FCFA à Tontine Bureau demain" | Reconnaissance      |
| Usage régulier | Check hebdomadaire                             | Confiance           |

### Aya — Étudiante

**Situation** : Aya (22 ans) participe à la tontine résidence universitaire. 10 étudiants, 5 000 FCFA/mois. Oublie souvent.

| Étape          | Action                             | Émotion              |
| -------------- | ---------------------------------- | -------------------- |
| Découverte     | Gestionnaire impose Piggy          | "OK si ça simplifie" |
| Onboarding     | Rejoint via lien, 30 secondes      | Facile               |
| Premier rappel | Notification avant échéance        | Utile                |
| Paiement       | Enregistre contribution            | Fière                |
| Moment aha     | Historique 6 mois de contributions | Responsable          |

### Tantie Rose — Coordinatrice Quartier

**Situation** : Tantie Rose (58 ans) coordonne tontine quartier depuis 15 ans. 20 membres, cahier. Peur technologie.

| Étape         | Action                                | Émotion   |
| ------------- | ------------------------------------- | --------- |
| Découverte    | Sa nièce configure tout               | Méfiante  |
| Onboarding    | Ne touche pas, nièce gère             | Passive   |
| Premier usage | Nièce montre : "Tout le monde a payé" | Intriguée |
| Adoption      | Vérifie elle-même                     | Curieuse  |
| Moment aha    | Montre l'app au lieu du cahier        | Fière     |

### Journey Requirements Summary

| Parcours    | Capabilities révélées                                                        |
| ----------- | ---------------------------------------------------------------------------- |
| Adjoua      | Création cercle, invitations, contributions, historique, résolution conflits |
| Kouamé      | Multi-cercles, dashboard unifié, rappels                                     |
| Aya         | Onboarding rapide, notifications, historique personnel                       |
| Tantie Rose | Délégation, interface simple, mode lecture                                   |

## Domain-Specific Requirements

### Compliance & Regulatory

| Exigence     | Détail                              | Priorité |
| ------------ | ----------------------------------- | -------- |
| BCEAO        | Réglementation zone UEMOA           | MVP      |
| RGPD-like    | Loi ivoirienne données personnelles | MVP      |
| KYC light    | Vérification identité > seuil       | Post-MVP |
| Agrément EME | Si intégration Mobile Money directe | V2       |

_Note : Piggy MVP track les contributions, ne les traite pas. Réglementation allégée._

### Technical Constraints

| Contrainte    | Exigence              | Raison               |
| ------------- | --------------------- | -------------------- |
| Offline-first | Saisie sans connexion | Réseaux instables CI |
| Low bandwidth | App < 5 MB            | 3G dominant          |
| SMS fallback  | Rappels par SMS       | Accessibilité        |
| Chiffrement   | Données chiffrées     | Sécurité             |

### Integration Requirements

| Intégration      | Phase |
| ---------------- | ----- |
| WhatsApp         | MVP   |
| Orange Money API | V2    |
| Wave API         | V2    |
| MTN MoMo         | V3    |

### Risk Mitigations

| Risque                     | Mitigation                                 |
| -------------------------- | ------------------------------------------ |
| Fraude (faux gestionnaire) | Vérification membres, historique auditable |
| Perte de données           | Backup cloud, sync auto                    |
| Usurpation d'identité      | OTP SMS pour actions sensibles             |
| Conflit contributions      | Horodatage + preuve photo optionnelle      |

## Innovation & Novel Patterns

### Detected Innovation Areas

| Innovation           | Type      | Risque |
| -------------------- | --------- | ------ |
| Multi-cercles unifié | Product   | Faible |
| Tontine-first UX     | Design    | Moyen  |
| Offline-first Africa | Technique | Faible |

### Market Context

- Concurrents tontines (MaTontine, Ejara) : mono-cercle
- Concurrents budget (Wave, Orange Money) : paiements, pas tracking
- Gap : Multi-cercles + famille élargie

### Validation Approach

| Hypothèse                             | Test               | Métrique           |
| ------------------------------------- | ------------------ | ------------------ |
| Multi-cercles voulu                   | Pilote 200 cercles | % users 2+ cercles |
| Tontines digitales réduisent conflits | Interviews         | NPS                |
| Offline-first critique                | Analytics          | % actions offline  |

### Innovation Risk Mitigation

| Risque                 | Fallback                |
| ---------------------- | ----------------------- |
| Multi-cercles complexe | Mono-cercle d'abord     |
| Marché niche           | Élargir groupes épargne |
| Adoption faible        | Pivot B2B               |

## PWA Specific Requirements

### Project-Type Overview

| Aspect       | Décision                       |
| ------------ | ------------------------------ |
| Architecture | PWA (Progressive Web App)      |
| Framework    | À définir (React/Vue/Svelte)   |
| Mobile       | PWA installable, pas native V1 |
| Responsive   | Mobile-first (80%+ mobile)     |

### Technical Architecture

| Composant | Choix                    | Raison                |
| --------- | ------------------------ | --------------------- |
| Frontend  | SPA + Service Worker     | Offline-first         |
| Backend   | API REST                 | Simplicité            |
| Database  | PostgreSQL + cache local | Sync offline          |
| Auth      | OTP SMS                  | Pas d'email fiable CI |
| Hosting   | Cloud (Vercel/Railway)   | Scalabilité           |

### PWA Requirements

| Requirement          | Cible                 |
| -------------------- | --------------------- |
| Lighthouse PWA score | > 90                  |
| Installable          | Add to Home Screen    |
| Offline mode         | Saisie + lecture      |
| Push notifications   | Rappels contributions |
| App size             | < 5 MB                |

### Browser Support

| Browser        | Support                     |
| -------------- | --------------------------- |
| Chrome Android | Prioritaire                 |
| Safari iOS     | Requis                      |
| UC Browser     | Nice-to-have (populaire CI) |

### Implementation Notes

- Service Worker pour cache offline
- IndexedDB pour stockage local
- Background Sync pour sync différée
- Web Push via FCM

## Project Scoping & Phased Development

### MVP Strategy & Philosophy

**Approche** : Problem-Solving MVP — résoudre UN problème clair (conflits "qui a payé")

**Resources** : 1 dev fullstack, 1 designer (temps partiel), 3 mois

### MVP Feature Set (Phase 1)

| Feature                  | Justification   |
| ------------------------ | --------------- |
| Créer cercle             | Core            |
| Inviter par lien         | Croissance      |
| Enregistrer contribution | Core            |
| Historique transparent   | Différenciateur |
| Rappels                  | Engagement      |
| Multi-cercles            | Différenciateur |
| Offline saisie           | Contexte CI     |

**Out of MVP** : Mobile Money, tours auto, stats avancées, mode famille privacy

### Post-MVP Features

**Phase 2 (M4-M6)** :

- Orange Money / Wave
- Tours automatiques
- Stats et rapports

**Phase 3 (M7-M12)** :

- Crédit scoring communautaire
- Marketplace cercles
- API partenaires

### Risk Mitigation

| Risque              | Mitigation                     |
| ------------------- | ------------------------------ |
| Tech (offline sync) | Lecture seule offline d'abord  |
| Marché (adoption)   | Cibler 5 super-gestionnaires   |
| Ressources          | MVP ultra-minimal, itérer vite |

## Functional Requirements

### Gestion des Cercles

- FR1: L'utilisateur peut créer un nouveau cercle
- FR2: L'utilisateur peut définir les paramètres du cercle
- FR3: L'utilisateur peut inviter des membres via lien
- FR4: L'utilisateur peut accepter une invitation
- FR5: Le gestionnaire peut modifier les paramètres
- FR6: Le gestionnaire peut retirer un membre

### Contributions

- FR7: Le membre peut enregistrer une contribution
- FR8: Le gestionnaire peut enregistrer pour un membre
- FR9: L'utilisateur peut voir l'historique complet
- FR10: L'utilisateur peut voir ses contributions
- FR11: L'utilisateur peut voir qui a contribué

### Multi-Cercles & Dashboard

- FR12: L'utilisateur peut appartenir à plusieurs cercles
- FR13: L'utilisateur peut voir tous ses cercles
- FR14: L'utilisateur peut voir ses prochaines échéances
- FR15: L'utilisateur peut voir ses engagements totaux

### Notifications & Rappels

- FR16: L'utilisateur peut recevoir des rappels
- FR17: Le gestionnaire reçoit notification de contribution
- FR18: L'utilisateur peut configurer notifications

### Authentification & Compte

- FR19: L'utilisateur peut créer compte avec téléphone
- FR20: L'utilisateur peut s'authentifier via OTP SMS
- FR21: L'utilisateur peut modifier son profil

### Offline & Sync

- FR22: L'utilisateur peut enregistrer contribution offline
- FR23: Le système synchronise après reconnexion
- FR24: L'utilisateur peut consulter historique offline

### Audit & Transparence

- FR25: Le système horodate chaque contribution
- FR26: L'utilisateur peut voir historique actions
- FR27: Le gestionnaire peut exporter historique

## Non-Functional Requirements

### Performance

| NFR                | Cible       |
| ------------------ | ----------- |
| Chargement initial | < 3s sur 3G |
| Réponse actions    | < 1s        |
| Taille app         | < 5 MB      |
| Sync reconnexion   | < 30s       |

### Security

| NFR               | Cible               |
| ----------------- | ------------------- |
| Auth              | OTP SMS obligatoire |
| Transit           | HTTPS TLS 1.3       |
| Repos             | Chiffrement AES-256 |
| Sessions          | Expiration 30 jours |
| Actions sensibles | Re-auth OTP         |

### Reliability

| NFR              | Cible           |
| ---------------- | --------------- |
| Disponibilité    | 99.5%           |
| Perte de données | 0               |
| Backup           | Quotidien       |
| Mode dégradé     | Lecture offline |

### Scalability (12 mois)

| NFR                | Cible  |
| ------------------ | ------ |
| Utilisateurs       | 10 000 |
| Cercles actifs     | 2 000  |
| Contributions/jour | 5 000  |

### Accessibility

| NFR          | Cible           |
| ------------ | --------------- |
| Contraste    | WCAG AA         |
| Taille texte | Min 16px        |
| Langue       | Français simple |

---

## Document Status

**PRD Version:** 1.0  
**Status:** ✅ COMPLETE  
**Date:** 2026-03-13  
**Author:** Alexwilfriedo

### Next Steps

1. **Create Architecture** — `bmad-create-architecture`
2. **Create Epics & Stories** — `bmad-create-epics-and-stories`
3. **UX Design** — `bmad-create-ux-design`
