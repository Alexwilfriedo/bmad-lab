---
stepsCompleted:
  [
    step-01-init,
    step-02-discovery,
    step-03-core-experience,
    step-04-emotional,
    step-05-inspiration,
    step-06-design-system,
    step-07-defining-experience,
    step-08-visual-foundation,
    step-09-design-directions,
    step-10-user-journeys,
    step-11-component-strategy,
    step-12-ux-patterns,
    step-13-responsive-accessibility,
    step-14-complete,
  ]
inputDocuments:
  - prd.md
  - product-brief-piggy-2026-03-13.md
  - brainstorming/brainstorming-session-2026-03-13-1828.md
---

# UX Design Specification — Piggy

**Author:** Alexwilfriedo
**Date:** 2026-03-13

---

## Executive Summary

### Project Vision

Piggy digitalise les tontines et cercles économiques familiaux en Côte d'Ivoire. L'app remplace le cahier par un historique transparent, élimine les conflits "qui a payé", et permet de gérer plusieurs cercles dans une interface unique.

### Target Users

| Persona              | Contexte                  | Besoin clé             |
| -------------------- | ------------------------- | ---------------------- |
| Adjoua (38 ans)      | Gérante tontine 12 femmes | Tracker sans conflits  |
| Kouamé (42 ans)      | 3 cercles simultanés      | Vue consolidée         |
| Aya (22 ans)         | Étudiante, oublie souvent | Rappels automatiques   |
| Tantie Rose (58 ans) | 15 ans de gestion cahier  | Interface ultra-simple |

### Key Design Challenges

- **Offline-first** obligatoire (réseaux CI)
- **Accessibilité** pour utilisateurs low-tech
- **Clarté** pour éviter les erreurs sur l'argent
- **Performance** sur appareils entrée de gamme

### Design Opportunities

- UX de "preuve" (montrer l'historique = résoudre conflit)
- Onboarding viral via WhatsApp
- Dashboard multi-cercles différenciateur

## Core User Experience

### Defining Experience

| Action                       | Fréquence     | Criticité |
| ---------------------------- | ------------- | --------- |
| Enregistrer contribution     | Quotidienne   | Critique  |
| Voir historique cercle       | Hebdomadaire  | Haute     |
| Créer/rejoindre cercle       | Occasionnelle | Moyenne   |
| Voir dashboard multi-cercles | Hebdomadaire  | Haute     |

**Core Loop** : Contribution → Confirmation → Historique → Confiance

### Platform Strategy

| Aspect        | Décision     |
| ------------- | ------------ |
| Primary       | Mobile (PWA) |
| Secondary     | Web desktop  |
| Input         | Touch-first  |
| Offline       | Obligatoire  |
| Notifications | Push + SMS   |

### Effortless Interactions

| Interaction              | Objectif            |
| ------------------------ | ------------------- |
| Enregistrer contribution | < 3 taps            |
| Rejoindre cercle         | 30s via lien        |
| Voir "qui a payé"        | 1 tap               |
| Résoudre conflit         | Historique = preuve |

### Critical Success Moments

| Moment      | Description                 |
| ----------- | --------------------------- |
| First value | Premier tour complet tracké |
| Aha moment  | Historique résout conflit   |
| Retention   | Check dashboard hebdo       |
| Viral       | Invitation WhatsApp         |

### Experience Principles

1. **Transparence = Confiance** — Tout visible pour tous
2. **Offline-first** — Jamais bloqué par réseau
3. **Mobile-native** — Conçu pour le pouce
4. **Zéro friction** — Moins de taps = adoption

## Desired Emotional Response

### Primary Emotional Goals

| Émotion   | Déclencheur             | Importance |
| --------- | ----------------------- | ---------- |
| Confiance | Historique transparent  | Critique   |
| Sérénité  | Rappels, plus d'oublis  | Critique   |
| Contrôle  | Dashboard multi-cercles | Haute      |
| Fierté    | "Je suis à jour"        | Moyenne    |

### Emotional Journey Mapping

| Phase          | Émotion cible |
| -------------- | ------------- |
| Découverte     | Curiosité     |
| Onboarding     | Facilité      |
| Premier usage  | Satisfaction  |
| Moment preuve  | Victoire      |
| Usage régulier | Habitude      |

### Micro-Emotions

| À créer         | À éviter    |
| --------------- | ----------- |
| Confiance       | Méfiance    |
| Clarté          | Confusion   |
| Accomplissement | Frustration |
| Appartenance    | Exclusion   |

### Emotional Design Principles

1. **Argent = Stress** → Tonalité rassurante
2. **Preuve = Pouvoir** → Historique en 1 tap
3. **Groupe = Appartenance** → Montrer les membres
4. **Rappel = Service** → "On t'aide" pas "Tu as oublié"

## UX Pattern Analysis & Inspiration

### Inspiring Products

| App          | Pattern clé            |
| ------------ | ---------------------- |
| Wave         | Simplicité 3 taps      |
| Orange Money | Accessibilité low-tech |
| WhatsApp     | Invitation sociale     |
| Splitwise    | Clarté des soldes      |
| M-Pesa       | Offline-first          |

### Transferable Patterns

| Type        | Pattern               | Application                    |
| ----------- | --------------------- | ------------------------------ |
| Navigation  | Bottom nav 3-4 items  | Dashboard/Cercles/Notif/Profil |
| Interaction | Swipe action          | Marquer contribution           |
| Social      | Lien invitation       | Rejoindre cercle               |
| Feedback    | Confirmation visuelle | Checkmark animé                |

### Anti-Patterns to Avoid

| Anti-pattern      | Alternative           |
| ----------------- | --------------------- |
| Formulaires longs | Étapes progressives   |
| Email obligatoire | Téléphone uniquement  |
| Rouge = erreur    | Couleurs neutres      |
| Tutoriel forcé    | Onboarding contextuel |

### Design Strategy

- **Adopter** : Simplicité Wave, liens WhatsApp, confirmation Splitwise
- **Adapter** : M-Pesa offline → PWA, Orange Money SMS → notifications
- **Éviter** : Complexité bancaire, dépendance email

## Design System Foundation

### Design System Choice

**Tailwind CSS + shadcn/ui**

| Aspect     | Choix              |
| ---------- | ------------------ |
| CSS        | Tailwind CSS       |
| Components | shadcn/ui          |
| Font       | Poppins (variable) |
| Icons      | Lucide             |

### Design Tokens

| Token         | Valeur         |
| ------------- | -------------- |
| Font          | Poppins        |
| Primary       | Vert confiance |
| Secondary     | Orange chaleur |
| Background    | Blanc/Crème    |
| Text          | Gris foncé     |
| Border-radius | 8px (arrondi)  |

### Font Strategy

| Weight | Usage     |
| ------ | --------- |
| 400    | Body text |
| 500    | Labels    |
| 600    | Headings  |
| 700    | CTAs      |

### Priority Components

1. Button (contribution)
2. Card (cercle)
3. Avatar (membre)
4. Badge (statut)
5. Modal (confirmation)

## Defining Experience

### The Core Interaction

"Enregistre qui a payé, montre la preuve"

| Élément  | Description              |
| -------- | ------------------------ |
| Action   | Enregistrer contribution |
| Résultat | Preuve visible pour tous |
| Émotion  | Confiance                |

### User Mental Model

| Actuel (cahier)  | Piggy              |
| ---------------- | ------------------ |
| Écrire cahier    | Tap app            |
| Mémoire          | Historique visible |
| Dispute → parole | Dispute → écran    |

### Success Criteria

| Critère  | Mesure                |
| -------- | --------------------- |
| Rapidité | < 3 taps              |
| Clarté   | Qui, combien, quand   |
| Preuve   | Horodatage immuable   |
| Feedback | Confirmation visuelle |

### Experience Mechanics

1. **Initiation** : FAB "+" ou swipe membre
2. **Interaction** : Membre → Montant → Confirmer
3. **Feedback** : Checkmark animé + vibration
4. **Completion** : Liste mise à jour, notification groupe

## Visual Design Foundation

### Color System (Party Mode)

| Token      | Hex     | Usage        |
| ---------- | ------- | ------------ |
| Primary    | #16A34A | CTAs, succès |
| Secondary  | #EA580C | Accents      |
| Background | #FAFAF9 | Fond         |
| Surface    | #FFFFFF | Cards        |
| Text       | #1C1917 | Principal    |
| Text Muted | #78716C | Secondaire   |
| Warning    | #F59E0B | Rappels      |
| Error      | #DC2626 | Erreurs tech |

### Typography System

| Élément | Weight | Size |
| ------- | ------ | ---- |
| H1      | 700    | 28px |
| H2      | 600    | 22px |
| H3      | 600    | 18px |
| Body    | 400    | 16px |
| Small   | 400    | 14px |

Font: Poppins (subset 400, 500, 600, 700)

### Spacing

Base: 4px — Tokens: 4, 8, 12, 16, 24, 32px

Border-radius: 8px (cards), 12px (buttons)

### Accessibility

- Contraste: 5:1 (supérieur WCAG AA)
- Touch targets: 44x44px min
- Testé UC Browser

## Design Direction

### Direction choisie

**Direction 3: Cards Focus** avec éléments de **Direction 5: Dashboard**

### Rationale

| Élément           | Source | Raison                |
| ----------------- | ------ | --------------------- |
| Header simple     | D3     | Moins de distraction  |
| Summary card noir | D3     | Hiérarchie claire     |
| Icônes cercles    | D3     | Reconnaissance rapide |
| Vue échéances     | D5     | Multi-cercles         |
| Bottom nav        | D1     | Standard mobile       |

### Composants clés

1. **Summary Card** — Total engagé en noir
2. **Circle Card** — Icône + nom + badge statut
3. **Upcoming List** — Prochaines échéances
4. **FAB** — Action principale (contribution)
5. **Bottom Nav** — 4 items max

## User Journey Flows

### J1: Créer un cercle

Gestionnaire: Dashboard → FAB → Nom → Paramètres → Créer → Lien WhatsApp → Partager

### J2: Rejoindre + Contribuer

Membre: Lien WhatsApp → App → Compte (tel+OTP) → Voir cercle → Accepter → Dashboard → Contribuer

### J3: Rappel → Contribution

Notification push → Tap → Cercle → Montant pré-rempli → Confirmer → Historique MAJ

### J4: Résoudre conflit

Dispute → Ouvrir cercle → Tap membre → Historique (date+montant) → Montrer écran = Preuve

### Journey Patterns

| Pattern       | Usage                      |
| ------------- | -------------------------- |
| Deep link     | WhatsApp → App             |
| Pre-fill      | Montant contribution       |
| Confirmation  | Checkmark + vibration      |
| Push → Action | Notification → Écran cible |

### Flow Optimization

| Principe        | Cible                 |
| --------------- | --------------------- |
| Contribution    | < 3 taps              |
| Onboarding      | < 30s                 |
| Voir historique | 1 tap                 |
| Montant         | Pré-rempli (0 saisie) |

## Component Strategy

### Design System (shadcn/ui)

Button, Card, Badge, Avatar, Dialog, Input, Sheet, Toast

### Custom Components

| Composant         | Purpose              | Priority |
| ----------------- | -------------------- | -------- |
| CircleCard        | Afficher cercle      | P1       |
| ContributionModal | Enregistrer paiement | P1       |
| MemberRow         | Ligne historique     | P2       |
| SummaryCard       | Total engagé         | P2       |
| UpcomingItem      | Échéance             | P3       |

### Implementation Roadmap

- **P1 (MVP)** : CircleCard, ContributionModal
- **P2 (Core)** : MemberRow, SummaryCard
- **P3 (Enhancement)** : UpcomingItem

## UX Consistency Patterns

### Button Hierarchy

| Type      | Usage            | Style         |
| --------- | ---------------- | ------------- |
| Primary   | Contribuer       | Vert filled   |
| Secondary | Inviter          | Orange filled |
| Tertiary  | Actions mineures | Ghost         |

### Feedback Patterns

| Type    | Visuel      | Durée          |
| ------- | ----------- | -------------- |
| Success | Toast vert  | 2s auto        |
| Error   | Toast rouge | Manuel         |
| Loading | Spinner     | Jusqu'à résolu |

### Form Patterns

- Validation temps réel après blur
- Erreur inline sous champ
- Montant: clavier numérique, pré-rempli

### Navigation Patterns

- Bottom Nav: 4 items, icône + label
- Deep link: WhatsApp → écran cible
- Back: Flèche header

### Empty States

| État          | Action      |
| ------------- | ----------- |
| Pas de cercle | CTA Créer   |
| Pas de membre | CTA Inviter |

## Responsive Design & Accessibility

### Responsive Strategy

| Device              | Strategy              |
| ------------------- | --------------------- |
| Mobile (320-767px)  | Primary, bottom nav   |
| Tablet (768-1023px) | 2 colonnes            |
| Desktop (1024px+)   | 3 colonnes, dashboard |

Approche: Mobile-first (PWA)

### Breakpoints (Tailwind)

sm: 640px, md: 768px, lg: 1024px, xl: 1280px

### Accessibility (WCAG AA)

| Critère       | Cible       |
| ------------- | ----------- |
| Contraste     | 5:1         |
| Touch targets | 44x44px     |
| Font min      | 16px        |
| Focus         | Outline 2px |

### Testing

- Responsive: Chrome DevTools + réels
- A11y: axe, Lighthouse
- Screen reader: VoiceOver, TalkBack

---

## Document Status

**UX Design Specification Version:** 1.0  
**Status:** ✅ COMPLETE  
**Date:** 2026-03-13  
**Author:** Alexwilfriedo

### Next Steps

1. **Create Architecture** — `bmad-create-architecture`
2. **Create Epics & Stories** — `bmad-create-epics-and-stories`
3. **Wireframes / Prototypes** — Figma ou code
