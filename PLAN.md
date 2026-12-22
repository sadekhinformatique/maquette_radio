# PLAN.md — RADIO IQRA BF, de la maquette à l'application réelle

Date : 2026-12-22. Ce document fait suite à la section 1 du prompt maître : lecture intégrale de la
maquette, audit de l'existant, tests réels des API et vérification de la documentation officielle.
Il attend la validation du propriétaire avant de passer à la section 2 (création du socle).

## 1. Audit de l'existant

- `radio-iqra-bf-app/` : **n'existe pas**. Il sera créé de zéro (Expo + React Native + TypeScript).
- Éléments attendus par le prompt mais **absents du dépôt** : `docs/ARCHITECTURE.md`,
  `docs/RAPPORT_CONTROLE.md`, `tailwind.config.js`, `assets/theme.css`, `components/` (8 fichiers),
  `screens/` (20 écrans). Seuls existent : `stitch_radio_iqra_mobile_design_system/`
  (2 documents Markdown + 11 écrans HTML dont la planche d'identité visuelle).
- Conclusion : la maquette HTML est la seule source de vérité disponible. Les tokens de design ont
  été relevés dans les fichiers HTML eux-mêmes (identiques dans chaque écran) et dans
  `radio_iqra_bf_design_system.md`.

### Écarts entre le prompt et la maquette réelle
| Attendu par le prompt | Réalité constatée | Décision |
|---|---|---|
| `docs/ARCHITECTURE.md`, `docs/RAPPORT_CONTROLE.md` | absents | les versions citées dans le prompt font foi ; versions indicatives à revérifier à l'installation |
| `tailwind.config.js`, `assets/theme.css` | absents (config inline dans chaque HTML) | tokens extraits des HTML, convertis en thème TypeScript natif |
| `components/` (8 fichiers) | absents (les écrans inlinent les composants) | composants reconstruits en natif d'après les écrans |
| 20 écrans dans `screens/` | seuls 9 écrans + planche existent (01, 02, 03, 04, 04b, 04c, 04d, 04e, 05) | les écrans 06 à 20 seront construits à partir de la cartographie de `architecture_des_20_crans_radio_iqra_bf.md` |
| barre 9:41, badge « Aperçu prototype », barre de contrôle prototype | présents dans la maquette | supprimés intégralement dans l'app réelle |

## 2. Preuve des API réelles (réponses brutes, curl du 2026-12-22)

### 2.1 `https://a10.asurahosting.com/api/nowplaying/524` — HTTP 200
- `station.id = 524`, `station.name = "RADIO IQRA BF"`, `shortcode = "radio_iqra_bf"` → **station confirmée**.
- `listen_url = https://a10.asurahosting.com:8170/radio.mp3` (Icecast, backend liquidsoap, 192 kbps MP3, `is_default: true`).
- `hls_enabled = true`, `hls_is_default = true`, `hls_url = https://a10.asurahosting.com/hls/radio_iqra_bf/live.m3u8`.
- `live.is_live = true`, `live.streamer_name = "RADIO IQRA BF"`.
- `now_playing.song.{text,title,artist,album,art}`, `elapsed`, `duration`, `remaining`.
- `playing_next.song`, `song_history[]` (historique avec `played_at`, `duration`, `song`).
- `listeners.{total,unique,current}`, `mounts[].listeners`.

### 2.2 `https://a10.asurahosting.com/api/station/524/ondemand` — HTTP 200
Tableau d'objets : `{ track_id, download_url (relatif, à préfixer du domaine), media: { id, art, text, title, artist, album, genre, isrc, lyrics, custom_fields } }`.
- Contenu réel présent (prêches datés 2025, titre + genre parfois renseignés, souvent `artist` vide).
- **Pas de champ durée ni de date de publication structurée** : à calculer côté app (durée à la
  chargée du média) ; pas d'invention de données.
- URL complète de téléchargement : `https://a10.asurahosting.com + download_url`.

### 2.3 `https://a10.asurahosting.com:8170/radio.mp3` — HTTP 200
```
Server: Icecast
Content-Type: audio/mpeg
icy-br: 192
ice-audio-info: channels=2;samplerate=44100;bitrate=192
icy-name: RADIO IQRA BF
icy-url: https://radioiqraburkina.com/
```
Flux MP3 192 kbps stéréo 44,1 kHz, en ligne. Lecture confirmée (octets reçus, HTTP 206 en range).

### 2.4 `https://a10.asurahosting.com/hls/radio_iqra_bf/live.m3u8` — HTTP 200
Manifest HLS maître avec 3 variantes AAC :
```
#EXT-X-STREAM-INF:BANDWIDTH=52800,CODECS="mp4a.40.2"   → aac_lofi.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=105600,CODECS="mp4a.40.2"  → aac_midfi.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=211200,CODECS="mp4a.40.2"  → aac_hifi.m3u8
```
Stratégie audio : **HLS par défaut** (plus robuste sur mobile, reprise après coupure réseau),
**MP3 Icecast en secours**. Aucune donnée inventée : tout vient de ces réponses.

## 3. Vérification bibliothèques (documentation officielle consultée)

| Bibliothèque | Décision | Justification |
|---|---|---|
| `expo-av` | **interdit** (retiré du SDK 55) | prompt + docs Expo |
| `expo-audio` | **retenu** | docs officielles SDK 58/59 : `setAudioModeAsync({ playsInSilentMode, shouldPlayInBackground, interruptionMode: 'doNotMix' })`, config plugin `enableBackgroundPlayback: true` (service avant-plan Android + `UIBackgroundMode audio` iOS), verrouillage d'écran obligatoire sur Android via l'API de contrôles verrouillés (`setActiveForLockScreen` / métadonnées), sinon arrêt après ~3 min d'arrière-plan |
| `expo-location` | **retenu** pour le cap vrai | `watchHeadingAsync` expose `trueHeading` (cap vrai) + `accuracy` ; repli sur `magHeading` si `trueHeading = -1`, avec affichage de la précision |
| `adhan` | **retenu** pour les horaires | calcul astronomique haute précision, Meeus, ESM/UMD, hors-ligne, madhab et méthodes paramétrables (ajustements minutes possibles) |
| Development Build | **obligatoire** | le config plugin `expo-audio` et les capteurs ne fonctionnent pas sous Expo Go |
| Versions exactes | à fixer à la création | `npx expo install` + `npx expo-doctor` à chaque phase |

## 4. Inventaire écran par écran (source : maquette + architecture des 20 écrans)

| # | Écran | Contenu maquette | Données réelles | État charg. / vide / erreur / hors ligne |
|---|---|---|---|---|
| 01 | Splash | logo réservé clair/sombre, motif Rub el Hizb, chargement réel | vérif config + premier lancement | géré |
| 02 | Bienvenue | choix FR/AR mémorisé, « Commencer », « Passer », localisation facultative | mémorisation réelle du choix | géré, 1er lancement uniquement |
| 03 | Accueil Direct | carte direct, badge statut, À l'antenne, accès rapides, barre 5 onglets, mini-lecteur | nowplaying (30 s au 1er plan) | 6 états du flux |
| 04 | Lecteur plein écran — lecture | badge EN DIRECT (si lecture réelle), titre dynamique, partage, volume | nowplaying + partage natif | — |
| 04b | Lecteur — pause | bouton reprendre | état audio réel | — |
| 04c | Lecteur — connexion | spinner, boutons désactivés | état audio réel | — |
| 04d | Lecteur — erreur | message + Réessayer (reconnexion réelle, backoff 1 s / 2 s / 4 s) | état audio réel | — |
| 04e | Lecteur — hors ligne | message + Vérifier la connexion | détection réseau réelle | — |
| 05 | Mini-lecteur global | 6 états + variante RTL, lecteur unique | état audio global unique | géré |
| 06 | Catalogue Émissions | non maquetté | on-demand réel (pagination `.range()` si > 1000) | géré |
| 07 | Détail Émission | non maquetté | on-demand réel + pochette | géré |
| 07b | Lecteur Émission | non maquetté | on-demand, progression, avance/recul, reprise position | géré |
| 08 | Recherche | non maquetté | filtrage réel du catalogue, recherches récentes | géré |
| 09 | Hors ligne & favoris | non maquetté | téléchargement + progression + annulation + suppression + espace utilisé ; lecture avion | géré |
| 10 | Horaires du jour | non maquetté | `adhan` + villes du Burkina (source citée) + méthode + ajustements | géré |
| 11 | Ville & méthode | non maquetté | GPS ou choix manuel, méthode, minutes d'ajustement | géré |
| 12 | Alertes Adhan | non maquetté | notifications locales replanifiées, limite iOS, restrictions Android | géré |
| 13 | Qibla | non maquetté | cap vrai expo-location, précision, repli degrés | géré |
| 14 | Calibration Qibla | non maquetté | calibration + alerte faible précision | géré |
| 15 | Menu Plus | non maquetté | liens réels uniquement | géré |
| 15b | Partage | non maquetté | partage natif | — |
| 16 | Contact | non maquetté | **BLOQUÉ** : e-mail / téléphone / adresse « À FOURNIR » | masqué proprement + BLOCAGES.md |
| 17 | À propos | non maquetté | **BLOQUÉ** : texte « À FOURNIR » | masqué proprement + BLOCAGES.md |
| 18 | Paramètres | non maquetté | réglages persistants (thème, langue, méthode, ajustements) | géré |
| 19 | Langue | non maquetté | FR / AR, bascule RTL effective | géré |
| 20 | Confidentialité | non maquetté | **BLOQUÉ** : hébergement URL politique « À FOURNIR » | masqué proprement + BLOCAGES.md |

## 5. Dépendances prévues (à installer avec `npx expo install` puis `expo-doctor`)

`expo-audio`, `expo-location`, `expo-notifications`, `expo-network`, `expo-file-system`,
`expo-sharing`, `expo-clipboard`, `expo-haptics`, `expo-image`, `@react-native-async-storage/async-storage`,
`adhan`, `zod`, `react-native-gesture-handler`, `react-native-reanimated`, `@react-navigation/native` + bottom-tabs + native-stack,
`i18n-js` + `expo-localization`, `react-native-safe-area-context`, `react-native-screens`.
Polices embarquées : Crimson Pro, PT Sans, Amiri (fichiers locaux, **aucun CDN**).
Base de données : **Supabase** (fourni par l'environnement) pour les réglages utilisateur,
favoris, recherches récentes, positions de reprise et villes de prière enregistrées — la source
audio/émissions reste AzuraCast, sans duplication de contenu.

## 6. Structure du projet (extraction prévue)

```
radio-iqra-bf-app/
├── app/                          # expo-router ou navigation explicite (décidé phase 1)
├── assets/fonts/                 # Crimson Pro, PT Sans, Amiri
├── config/stations/radio-iqra-bf.ts   # URL API, ID station 524, montages, HLS
├── theme/                        # tokens extraits de la maquette (couleurs, typo, rayons, espacements)
├── i18n/                         # fr.json, ar.json, RTL
├── services/                     # azuracast.ts (Zod), audio.ts, prayer.ts, qibla.ts, downloads.ts
├── components/                   # boutons, cartes, mini-lecteur, badges, modales
├── screens/                      # les 20 écrans + états
├── hooks/                        # useNowPlaying, useNetwork, useHeading, usePrayerTimes
├── PLAN.md / SUIVI.md / BLOCAGES.md / README.md / SETUP.md
```

## 7. Phases de travail (ordre imposé)

1. **Socle** : projet Expo (development build), thème natif depuis les tokens de la maquette, polices embarquées, i18n FR/AR + RTL, navigation 5 onglets, Splash + Bienvenue réels.
2. **Composants** : boutons, cartes, badges (dont EN DIRECT véridique), modales, barre 5 onglets, mini-lecteur.
3. **Audio & direct** : `expo-audio` (HLS par défaut, MP3 secours), arrière-plan + écran verrouillé, reconnexion 1 s / 2 s / 4 s, coupure réseau, appel entrant, casque débranché, partage, métadonnées 30 s.
4. **Émissions & téléchargements** : catalogue/détail/recherche réels (API on-demand), lecteur émission, reprise position, téléchargement avec progression/annulation/suppression, mode avion, favoris.
5. **Prière & alertes** : `adhan` + villes du Burkina Faso (source citée), GPS ou choix manuel, méthode + ajustements, notifications locales replanifiées (limites iOS / Android).
6. **Qibla** : cap vrai, calibration, précision, repli en degrés.
7. **Menu Plus** : partage natif, contact, à propos, paramètres, langue, confidentialité (écrans masqués proprement si éléments manquants).
8. **Tests & builds** : tests unitaires services, 30 min écran verrouillé, mode avion, APK de test et AAB de production via EAS, documentation.

À la fin de chaque phase : `tsc --noEmit`, lint, tests, `expo-doctor` (sorties montrées), mise à jour de `SUIVI.md`, commit Git, procédure de test sur téléphone.

## 8. Risques

| Risque | Impact | Mitigation |
|---|---|---|
| Pas d'iPhone disponible pour test iOS | validation iOS partielle | NON TESTÉ noté explicitement, procédure fournie |
| Capteurs / arrière-plan non testables dans le sandbox | validation terrain requise | NON TESTÉ + procédure de test téléphone à chaque phase |
| Éléments « À FOURNIR » (logo, contacts, adhan, politique, comptes stores) | écrans 16, 17, 20 et publication bloqués | masquage propre + `BLOCAGES.md`, jamais déclarés terminés |
| Champ durée absent de l'API on-demand | durée affichée incomplète | durée mesurée à la mise en cache, jamais inventée |
| Limite 1 000 lignes de l'API de données (Supabase) | catalogue/favoris incomplets si volumineux | pagination `.range()` côté app |

## 9. Décision demandée

Confirmer le lancement de la **phase 1 (socle, thème, polices, i18n, navigation)**. Tout ajustement
de priorité, de nommage ou de périmètre peut être fait maintenant, avant création du projet.
