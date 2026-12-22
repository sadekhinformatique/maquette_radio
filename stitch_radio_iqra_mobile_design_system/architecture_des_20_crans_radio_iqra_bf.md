# Architecture du Projet & Préparation des 20 Écrans — RADIO IQRA BF

Ce document prépare l'arborescence et la cartographie des **20 écrans mobiles natifs (Android & iOS)** de **RADIO IQRA BF** (*La Voix du saint Coran*) pour les missions suivantes. Aucun écran détaillé n'est encore généré lors de la Mission 01.

---

## 1. Structure Technique & Dossiers Préparés

Chaque futur écran héritera directement du Design System (`DESIGN.md`, `tailwind.config.js`) et des composants canoniques (`components/*.html`) :

```text
/workspace/
├── DESIGN.md                        # Système de design complet (couleurs, typo, règles RTL)
├── tailwind.config.js               # Tokens Tailwind compilés
├── components/                      # Kit de composants réutilisables (16 composants)
│   ├── typography.html
│   ├── button.html
│   ├── card.html
│   ├── navigation.html
│   ├── searchbar.html
│   ├── feedback.html
│   └── modal.html
├── html/
│   └── PlancheIdentiteVisuelle.html # Planche de présentation de l'identité visuelle
├── docs/
│   └── ARCHITECTURE_ECRANS.md       # Ce document de préparation
└── screens/                         # Dossier préparé pour les 20 écrans (Missions suivantes)
    └── <screen-id>/<NomEcran>.html
```

---

## 2. Cartographie des Écrans & Routes du Projet

### A. Écrans Réalisés (Mission 02 & Mission Corrective 01)
1. **01 — Splash Screen** (`screens/01-splash/SplashScreen.html`) : Identité RADIO IQRA BF, emplacement logo réservé, motif géométrique discret.
2. **02 — Bienvenue** (`screens/02-bienvenue/Bienvenue.html`) : Sélection Français (LTR) / العربية (RTL), bouton « Commencer » et option passer.
3. **03 — Accueil Direct** (`screens/03-accueil-direct/AccueilDirect.html`) : État initial *Prêt à écouter* (aucune simulation de connexion sans vérification réelle), gestion cohérente des 6 états du flux, section « À l'antenne » marquée comme données dynamiques de démonstration, accès rapides et barre 5 onglets.
4. **04 — Lecteur Plein Écran (Variantes d'états séparées)** :
   - **04 — Lecture** (`screens/04-lecteur-plein-ecran/LecteurPleinEcran.html`) : Interface auditeur épurée sans sélecteur de test.
   - **04b — Pause** (`screens/04-lecteur-pause/LecteurPause.html`)
   - **04c — Connexion** (`screens/04-lecteur-connexion/LecteurConnexion.html`)
   - **04d — Erreur** (`screens/04-lecteur-erreur/LecteurErreur.html`) : Bouton *Réessayer* redirigeant honnêtement vers l'état *Connexion*.
   - **04e — Hors ligne** (`screens/04-lecteur-hors-ligne/LecteurHorsLigne.html`)
5. **05 — Mini-Lecteur Global (États complets)** (`screens/05-mini-lecteur/MiniLecteurEtats.html`) : Lecteur audio unique couvrant les 6 états (*Direct en lecture*, *Émission en cours*, *En pause*, *Chargement*, *Erreur*, *Hors ligne*) + variante RTL.

### B. Routes Planifiées pour la Mission 03 (Onglets & Écrans Détaillés)

- **Onglet Émissions (`screens/06-emissions/` à `screens/09-emissions-hors-ligne/`)** :
  - `06 — Catalogue des Émissions` (`screens/06-emissions/CatalogueEmissions.html`)
  - `07 — Détail d'une Émission` (`screens/07-detail-emission/DetailEmission.html`)
  - `08 — Recherche d'Émissions` (`screens/08-recherche-emissions/RechercheEmissions.html`)
  - `09 — Émissions Hors-ligne / Favoris` (`screens/09-emissions-hors-ligne/EmissionsHorsLigne.html`)
- **Onglet Prière (`screens/10-priere/` à `screens/12-alertes-priere/`)** :
  - `10 — Horaires de Prière du Jour` (`screens/10-priere/HorairesPriere.html`)
  - `11 — Sélection Ville & Calcul` (`screens/11-ville-calcul/VilleCalcul.html`)
  - `12 — Alertes & Notifications (Adhan)` (`screens/12-alertes-priere/AlertesPriere.html`)
- **Onglet Qibla (`screens/13-qibla/` à `screens/14-calibration-qibla/`)** :
  - `13 — Boussole Qibla` (`screens/13-qibla/BoussoleQibla.html`)
  - `14 — Calibration & Localisation` (`screens/14-calibration-qibla/CalibrationQibla.html`)
- **Onglet Plus & Menu Secondaire (`screens/15-plus/` à `screens/20-confidentialite/`)** :
  - `15 — Menu Plus` (`screens/15-plus/MenuPlus.html`)
  - `16 — Contact` (`screens/16-contact/Contact.html`)
  - `17 — À propos` (`screens/17-a-propos/APropos.html`)
  - `18 — Paramètres` (`screens/18-parametres/Parametres.html`)
  - `19 — Langue (FR / AR RTL)` (`screens/19-langue/Langue.html`)
  - `20 — Confidentialité` (`screens/20-confidentialite/Confidentialite.html`)

---

## 3. Contraintes Transverses Validées
- **Lecteur audio global unique** : la lecture d'une émission remplace le direct dans le mini-lecteur persistant.
- **Statut EN DIRECT véridique** : le badge `EN DIRECT` n'apparaît que lorsque le flux est réellement connecté et en lecture.
- **Safe Areas Android & iOS** respectées sur chaque gabarit (`390x884` mobile).
- **Support bilingue FR (LTR) & AR (RTL)** natif via `dir="rtl"` et propriétés logiques CSS.
