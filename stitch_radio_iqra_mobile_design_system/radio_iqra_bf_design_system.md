---
name: "RADIO IQRA BF — Design System"
description: "Système de design mobile bilingue (Français & Arabe RTL) pour RADIO IQRA BF, La Voix du saint Coran — esthétique islamique premium, sobre et moderne."
---

## Overview

**RADIO IQRA BF** (*La Voix du saint Coran*) est l'application mobile officielle (Android et iOS) de la radio islamique du Burkina Faso. Le système de design incarne une identité **islamique premium, moderne, élégante et professionnelle** : sereine, digne et immédiatement lisible sur smartphone.

L'esthétique s'appuie sur un minimalisme architectural chaleureux : le **Vert profond (`#073D32`)** domine l'identité, le **Blanc cassé (`#F5F4EF`)** et le **Blanc (`#FFFFFF`)** offrent une respiration apaisante en mode clair, tandis que le **Vert nuit (`#101C19`)** structure les surfaces sombres (mode nuit, lecteur audio immersif, en-têtes). L'**Or (`#C9A44C`)** est réservé avec parcimonie aux actions clés, états actifs et repères spirituels. Les motifs géométriques islamiques (étoile octogonale / *Rub el Hizb* stylisé en filigrane à très faible opacité) servent uniquement de texture discrète d'arrière-plan sans jamais concurrencer la lisibilité.

L'application est nativement conçue pour le **bilinguisme Français (LTR) et Arabe (RTL)**, avec miroir complet des dispositions, icônes directionnelles et typographie dédiée.

## Colors

La palette officielle est centrée sur le **Vert profond** et l'**Or**, complétés par des tons neutres minéraux issus de la même teinte émeraude sombre pour garantir une harmonie parfaite et un contraste WCAG AA (>= 4.5:1) en modes clair et sombre.

- **Vert profond (`#073D32`) :** Couleur identitaire dominante (en-têtes, boutons principaux, lecteur, repères actifs).
- **Vert nuit (`#101C19`) :** Surface principale du mode sombre et encre principale en mode clair.
- **Or (`#C9A44C`) :** Accent prestigieux réservé aux actions importantes, indicateurs actifs, heures de prière imminentes et détails géométriques discrets.
- **Blanc (`#FFFFFF`) & Blanc cassé (`#F5F4EF`) :** Surfaces claires hiérarchisées pour un confort de lecture prolongé.

```yaml
colors:
  vert-profond: "#073D32"
  vert-nuit: "#101C19"
  or: "#C9A44C"
  on-or: "#251A00"
  blanc: "#FFFFFF"
  blanc-casse: "#F5F4EF"
  live: "#BA1A1A"
  on-live: "#FFFFFF"
  success: "#1E4F43"
  on-success: "#FFFFFF"
  light:
    primary: "#073D32"
    on-primary: "#FFFFFF"
    primary-container: "#BBEDDD"
    on-primary-container: "#002019"
    secondary: "#775A01"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFEFD2"
    on-secondary-container: "#251A00"
    surface: "#F5F4EF"
    on-surface: "#101C19"
    surface-container: "#FFFFFF"
    surface-container-low: "#F6FEF9"
    surface-container-high: "#E6F4EE"
    on-surface-variant: "#3D4946"
    outline: "#6D7A76"
    outline-variant: "#DCE4E0"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#410002"
  dark:
    primary: "#84B5A6"
    on-primary: "#002019"
    primary-container: "#073D32"
    on-primary-container: "#C9FBEB"
    secondary: "#C9A44C"
    on-secondary: "#251A00"
    secondary-container: "#3F2E00"
    on-secondary-container: "#FFDF9A"
    surface: "#101C19"
    on-surface: "#F5F4EF"
    surface-container: "#152320"
    surface-container-low: "#0C1613"
    surface-container-high: "#1E2E2A"
    on-surface-variant: "#BCCAC4"
    outline: "#86948F"
    outline-variant: "#27332F"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
```

## Typography

La hiérarchie typographique associe **Crimson Pro** (titres éditoriaux solennels), **PT Sans** (interface, paragraphes et métadonnées à haute lisibilité sur petits écrans de 320px–390px, avec `tabular-nums` pour les horaires de prière et compteurs) et **Amiri** (typographie arabe Naskh classique pour l'interface RTL et les titres spirituels).

- Aucun corps de texte fonctionnel n'est inférieur à `12px` (`label-sm`) afin de préserver la lisibilité sur petits smartphones.
- En arabe (`dir="rtl"`), utiliser `font-arabic` (`Amiri`) avec un interlignage généreux (`1.6` à `1.8`) pour accueillir les signes diacritiques (*tashkeel*).

```yaml
typography:
  display-lg:
    fontFamily: "Crimson Pro"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Crimson Pro"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Crimson Pro"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Crimson Pro"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-lg:
    fontFamily: "PT Sans"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "PT Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "PT Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "PT Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0.1px
  body-sm:
    fontFamily: "PT Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.2px
  label-lg:
    fontFamily: "PT Sans"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "PT Sans"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.3px
  label-sm:
    fontFamily: "PT Sans"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.4px
  arabic-headline:
    fontFamily: "Amiri"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: 0px
  arabic-body:
    fontFamily: "Amiri"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  arabic-label:
    fontFamily: "Amiri"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0px
```

## Layout & Spacing

L'application cible exclusivement le format **mobile natif (Android & iOS)** sur une grille fluide à 4 colonnes (`16px` de marge latérale, `12px` de gouttière), basée sur une échelle stricte de `4px` / `8px`.

- **Safe Areas natives :** Réserver `44px`–`52px` en haut (encoche / Dynamic Island / barre d'état) et `34px` en bas pour l'indicateur d'accueil iOS / gestes Android.
- **Zone basse persistante :** La barre de navigation à 5 onglets (`Direct`, `Émissions`, `Prière`, `Qibla`, `Plus`) mesure `64px` (hors safe area). Le **mini-lecteur audio persistant** (`64px` de hauteur) se positionne juste au-dessus de la barre de navigation. Le contenu défilant doit prévoir un dégagement inférieur suffisant (`144px`) pour ne jamais être masqué.
- **Support RTL complet :** Toutes les marges, alignements et icônes directionnelles basculent automatiquement via propriétés logiques (`ps-*`, `pe-*`, `ms-*`, `me-*`, `dir="rtl"`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
  touch-min: 48px
```

## Elevation & Depth

La hiérarchie visuelle repose principalement sur les **couches tonales** (`surface` Blanc cassé `#F5F4EF` vs `surface-container` Blanc `#FFFFFF` en clair ; `surface` `#101C19` vs `surface-container` `#152320` en sombre) et des bordures fines à faible opacité (`outline-variant`).

- Les cartes standards utilisent une bordure subtile de `1px` et une ombre ambiante très douce teintée vert nuit (`0 4px 16px rgba(16, 28, 25, 0.06)`).
- Le mini-lecteur flottant et les modales utilisent une élévation supérieure (`0 8px 28px rgba(7, 61, 50, 0.16)`) et, sur fond sombre, un léger liseré doré (`#C9A44C` à 25 % d'opacité) pour détacher l'élément sans lourdeur.

## Shapes

Les rayons d'angles privilégient une géométrie douce et structurée, inspirée des arcs architecturaux sobres :

- Boutons principaux et champs de recherche : `12px` (`md`) ou pilule `9999px` (`full`) pour les badges et boutons de lecture/pause circulaires.
- Cartes d'émission, cartes horaires de prière et modales : `16px` (`lg`) à `20px` (`xl`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Le mouvement est fluide, mesuré et respectueux (`prefers-reduced-motion`). Les retours tactiles (lecture/pause, sélection d'onglet) sont instantanés (`120ms`), tandis que l'ouverture du lecteur ou des modales décélère avec douceur (`260ms`). L'indicateur **EN DIRECT** utilise une pulsation discrète et régulière sans jamais distraire pendant la lecture du Coran ou la consultation des horaires.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 260ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Ton :** Respectueux, apaisant, clair et professionnel. Éviter les formulations familières ou sensationnalistes.
- **Casse :** Casse de phrase (*Sentence case*) pour les titres, boutons et libellés de navigation (`Écouter le direct`, `Horaires de prière`), sauf pour le nom de marque `RADIO IQRA BF` et le badge `EN DIRECT`.
- **Terminologie fixe :** Toujours employer `Direct` (et non *Live* ou *Stream*), `Émissions` (et non *Podcasts* ou *Programmes*), `Prière` (et non *Salat* en français, réservé à l'arabe `الصلاة`), `Qibla`, `Plus`.
- **États vides, chargement et erreurs :** Messages courts, bienveillants et orientés action (ex. *« Connexion au flux audio impossible. Vérifiez votre réseau et réessayez. »* avec bouton *« Réessayer »*).
- **Données et logos :** Ne jamais inventer de fausses informations éditoriales ni de pochettes d'émissions fictives. Le logo officiel sera intégré ultérieurement ; prévoir systématiquement un emplacement réservé propre en **version fond clair** et en **version fond sombre**.
- **Icônes officielles (Material Symbols Outlined) :** `Direct` (`radio`), `Émissions` (`library_music`), `Prière` (`mosque`), `Qibla` (`explore`), `Plus` (`menu`).
- **Mini-lecteur persistant :** Affiche le titre du contenu, le nom `RADIO IQRA BF`, le badge `EN DIRECT`, le bouton lecture/pause (`>= 48px`), l'accès au lecteur plein écran, ainsi que les états *chargement*, *erreur* et *hors ligne*.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Feedback** → `@components/feedback.html` — `feedback-default`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Navigation** → `@components/navigation.html` — `navigation-default`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
