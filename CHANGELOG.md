# CHANGELOG

Toutes les modifications notables du kit de lancement EA|IA sont documentées ici.

Format : [Version] — Date — Description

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
