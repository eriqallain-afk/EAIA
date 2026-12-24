# CHANGELOG

Toutes les modifications notables du kit de lancement EA|IA sont documentées ici.

Format : [Version] — Date — Description

---

## [Non publié] — 2026-12-24 · Page du produit KadrioAI

### Ajouts
- `kadrioai.html` : page de KadrioAI, l’agent « du plan à la soumission » pour les distributeurs de portes et fenêtres. Les fonctions en prototype et celles en construction y sont distinguées. Composition du produit : agent principal, agents d’opération inclus, autres agents en option.

### Mises à jour
- `meci-preview.html` : remplacée par une redirection vers `kadrioai.html`.
- `index.html` : carte du produit 08, métadonnées, bande portefeuille et défilant.
- Menu de toutes les pages : « ERP IA » devient « KadrioAI ».
- KadrioAI a son propre site, `https://kadrioai.ea-ia.ca` (dépôt `PRODUCT__KADRIOAI`) : le menu et la carte y mènent ; `kadrioai.html` et `meci-preview.html` y redirigent.

---

## [Non publié] — 2026-12-22 · Rabais de lancement sur tous les projets

### Ajouts
- `index.html` : bandeau **Rabais de lancement — 10 %** sur le prix forfaitaire de tous les projets, sous le héros. L'offre MSP (25 % le premier mois d'abonnement) reste distincte et y est rappelée.
- `meci-preview.html` : mention du même rabais dans l'appel à l'action.

### Mises à jour
- `img/assistant-ia-hero.webp` (1 769 → 113 Ko) et `img/assistant-ia-hero-tree.webp` (993 → 65 Ko) recompressées, mêmes dimensions : le contrôle `image-weight` repasse.

---

## [Non publié] — 2026-12-20 · Nouveaux produits sur la page d'accueil

### Ajouts
- Portefeuille (`index.html`) : carte **PRODUIT 08 · MECI — ERP & Manufacturier IA** (lien vers `meci-preview.html`) et carte **PRODUIT 09 · CIPHER|IA — Escape game IA** (en conception, sans lien : aucune page produit publiée).
- Mentions des nouveaux produits dans les métadonnées, le bandeau du héros, la bande portefeuille et le défilant.

### Mises à jour
- `meci-preview.html` : 14 → **15 agents** (pôle infrastructure 7 → 8) ; carte de l'expert des bases de données de l'ERP, présentée sans nom de produit tiers (anonymisation).
- Compteurs resynchronisés sur les repos produits : IT 97 → **98 runbooks**, 40 → **46 scripts** ; TRAD 16 → **19 agents** ; Marketing IA : **14 agents + 1 OPS**.

---

## [Non publié] — 2026-12-20 · Bannière stable au zoom du navigateur

### Corrections
- Bannière de navigation : au zoom du navigateur (125 à 200 %) ou sur un écran portable, le slogan sous le logo chevauchait les liens et les liens passaient sur deux lignes (la bannière complète demande environ 1430 px de large).
- Nouveau fichier commun `assets/eaia-nav.css` (source unique), chargé en dernier par les 16 pages qui portent cette bannière : le logo et le bouton ne rétrécissent plus, les liens restent sur une ligne, le slogan est retiré sous 1480 px, les liens sous 1180 px, bouton compact sous 680 px.
- Vérifié de 390 à 2866 px de large (zoom simulé de 67 à 300 %) : aucun chevauchement ni retour à la ligne dans la bannière.

---

## [Non publié] — 2026-10-31 · Page Services TI gérés (ébauche)

### Ajouts
- Nouvelle page `pages/services-ti-geres.html` : service TI géré pour PME de 20 à 32 utilisateurs, appel à l’action unique « Demander l’audit de sécurité ».
- Lien « Services TI » dans la navigation de `index.html`.

---

## [1.0.0] — 2026-05-10 · Lancement public

### Ajouts
- Landing page principale `index.html` — FACTORY, 6 armées, 10 playbooks
- Preview produit `msp-preview.html` — MSP Intelligence IT, 26 agents, 6 équipes
- Charte couleurs `kit/palette.md` — palette designer DAM, φ intégré
- Spécifications φ `kit/specs-phi.md` — nombre d'or appliqué à toutes les dimensions
- Description armées `kit/armees.md` — 6 armées avec agents et workflows réels
- Textes campagne `kit/textes-campagne.md` — V5 officielle

### Identité visuelle
- Nouveau logo designer DAM — or `#EDAF45`, argent `#D5D5D1`, cercle `#DC961A`
- Composition φ = 1.618034 sur tous les formats
- Suppression de la mention secondaire près du logo

### Architecture
- Positionnement corrigé : EA|IA = la FACTORY, pas "une marque avec des produits"
- 39 agents FACTORY + 130+ agents déployés dans 6 armées

---

## À venir

- [ ] Pages verticales individuelles par armée
- [ ] Mockup Facebook interactif
- [ ] Kit LinkedIn (banners + posts)
- [ ] Version EN — English launch kit
- [ ] API preview — webhook démo

---

*EA|IA Technologies · φ = 1.618034*
