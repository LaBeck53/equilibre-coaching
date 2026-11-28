# Charlotte Chatel Coaching — Documentation Projet

> Version 2.1 — Novembre 2026
> Développé par : Julien Bechkri
> Client : Charlotte Chatel — Coach professionnelle (certification RNCP 6, IFOD) · adhérente EMCC et ICF

---

## Table des matières

1. [Contexte & Objectifs](#1-contexte--objectifs)
2. [Spécifications fonctionnelles](#2-spécifications-fonctionnelles)
3. [Architecture du projet](#3-architecture-du-projet)
4. [Design System](#4-design-system)
5. [Pages & Contenu](#5-pages--contenu)
6. [SEO](#6-seo)
7. [Déploiement](#7-déploiement)
8. [Mémoire projet — Décisions & contexte](#8-mémoire-projet--décisions--contexte)
9. [Historique des versions](#9-historique-des-versions)
10. [Prochaines étapes](#10-prochaines-étapes)

---

## 1. Contexte & Objectifs

### La cliente
- Coach professionnelle indépendante, fondatrice de Charlotte Chatel Coaching (sept. 2026)
- Certification Coach Professionnel RNCP 6 (IFOD, mars–déc. 2026) · adhérente EMCC et ICF (**pas** certifiée ICF)
- 15 ans dans les ressources humaines (ses propres mots) : NOVENCIA Group (2014–2019), Devoteam HRBP (2019–2022), Younited HRBP Tech & Product (2022–2024), Theodo Head of People (2024–2026)
- Formation : Master II Management des RH et Relations sociales (ISGP), Licence de droit (Panthéon-Assas), Lean Practitioner (Institute Lean France)
- Intervient à Paris, dans les Hauts-de-Seine (92) et à Évreux / Eure (27), à domicile ou en visio ; France entière en visio
- Profils : LinkedIn https://www.linkedin.com/in/charlotte-c-b1946143/ · Priorise https://priorise.fr/praticiens/charlotte-chatel

### Ce qui la différencie
- **Background RH terrain** (HRBP puis Head of People en entreprises de conseil et de la tech) → elle parle le langage de l'entreprise
- **Approche humaniste** : écoute, authenticité, non-jugement, confidentialité ; « trouver, prendre ou retrouver sa place »
- **Double cible à égalité** : entreprises **et** particuliers

> **Règle d'or (validée par Charlotte) : aucune information fausse sur le site.** Pas de chiffres inventés, pas de faux témoignages, pas de certification non obtenue.

### Objectifs du site
| Priorité | Objectif |
|----------|----------|
| 1 | Générer des prises de contact (leads) |
| 2 | Référencement Google (SEO local + national) |
| 3 | Image professionnelle, crédible et humaine |
| 4 | Inspirer confiance par l'authenticité (vrais avis, vrai parcours) |

---

## 2. Spécifications fonctionnelles

### Fonctionnalités présentes

- **Navigation** : menu sticky avec dropdowns (z-index corrigé), hamburger mobile, maillage interne
- **Formulaire de contact** : HTML natif (à brancher sur Formspree ou Netlify Forms)
- **Prise de RDV** : intégration Calendly (placeholder — URL à remplacer)
- **Blog** : statique HTML (7 articles publiés + page listing avec filtres par catégorie)
- **Avis clients** : vrais avis Priorise sur l'accueil (3), coaching individuel (2) et la page `avis.html` (tous) ; lien « Laisser un avis » vers Priorise
- **Scroll reveal** : animations d'apparition au scroll (IntersectionObserver)
- **FAQ Accordion** : pages coaching
- **Responsive / Mobile first** : breakpoints 480 / 768 / 1024px — `css/style.css` + `css/mobile.css`
- **Pages légales** : mentions légales, politique de confidentialité (RGPD), CGV

### Fonctionnalités non incluses (à prévoir v3)
- CMS (Netlify CMS, Decap, ou autre) pour gestion des articles de blog
- Newsletter (Mailchimp / Brevo)
- Analytics (Google Analytics 4 ou Plausible)
- Chat / WhatsApp flottant
- Formulaire d'avis sur le site (volontairement non fait : site statique, avis non vérifiables → on passe par Priorise)

---

## 3. Architecture du projet

```
equilibre-coaching/
│
├── index.html                      ← Page d'accueil (entreprises ET particuliers)
├── a-propos.html                   ← Histoire, frise réelle, formations, lien LinkedIn
├── coaching-managers.html          ← Page SEO entreprises (+ encart « Ces situations vous parlent »)
├── coaching-entreprises.html       ← Accompagnement DRH / RH
├── coaching-individuel.html        ← Particuliers (transition, bilan, sens) + 2 vrais avis
├── avis.html                       ← Tous les avis clients (Priorise) + module « Laisser un avis »
├── blog.html                       ← Listing des articles (du plus récent au plus ancien)
├── blog-article-1.html             ← "Manager en difficulté"
├── blog-article-3.html             ← "100 premiers jours manager"
├── blog-article-4.html             ← "La force du lien de confiance" (Charlotte)
├── blog-article-5.html             ← "Et si c'était le bon moment…" (Charlotte)
├── blog-article-6.html             ← "Le manager à l'ère de l'IA" (Charlotte)
├── blog-article-7.html             ← "Être un bon expert ne suffit pas…" (Charlotte)
├── blog-article-8.html             ← "Le chemin d'un coaching" (Charlotte)
├── contact.html                    ← Formulaire + Calendly + lien avis
├── mentions-legales.html           ← Mentions légales (LCEN)
├── politique-confidentialite.html  ← Politique de confidentialité (RGPD)
├── cgv.html                        ← Conditions Générales de Vente (12 articles)
│
├── css/
│   ├── style.css                   ← Design system complet (variables, composants) — v5
│   └── mobile.css                  ← Overrides responsive (inline styles, grids, boutons)
│
├── js/
│   └── main.js                     ← Interactions (navbar, FAQ, counters, reveal)
│
├── images/
│   ├── logo-nav.png                ← Logo navbar (texte seul, fond transparent, 2172×724px)
│   ├── logo-cc-transparent.png     ← Logo footer (monogramme CC + texte, fond transparent)
│   ├── favicon.png                 ← Monogramme CC (favicon)
│   ├── charlotte-chatel.jpg        ← Photo de Charlotte (page à-propos)
│   ├── article-*.jpg               ← Visuels des articles 4 à 8 (extraits des PDF, 1000×1000)
│   └── [autres variantes logo]     ← Versions intermédiaires conservées
│
├── STRATEGIE-SEO.md                ← Plan SEO 3 mois + 40 mots-clés
└── DOCUMENTATION.md                ← Ce fichier (v2.1)
```

**Archives hors site** (`/Users/julienbechkri/ChatelDev/archives-offres-a-venir/`, non publié) : `equicoaching.html`, `seminaires.html`, `blog-article-2.html` (article chevaux) et `section-accueil-equicoaching.html`. Offres mises de côté tant que Charlotte n'est pas prête ; à ressortir le jour où ces verticales seront lancées (menu, bas de page, cartes « Un service pour chaque besoin », filtre blog « Équicoaching » à remettre).

### Dépendances externes
| Ressource | Usage | Chargement |
|-----------|-------|------------|
| Google Fonts — Cormorant Garamond + Montserrat | Typographie | Via `<link>` dans chaque `<head>` |
| Aucune librairie JS | — | Vanilla JS uniquement |
| Aucun framework CSS | — | CSS custom (variables + BEM-like) |

> **Choix volontaire** : zéro dépendance npm, zéro build step. Le site s'ouvre en double-cliquant sur `index.html` ou via n'importe quel serveur statique.

---

## 4. Design System

Défini dans `css/style.css` via variables CSS (`:root`). Version actuelle : `?v=16`.

### Couleurs
| Variable | Valeur | Usage |
|----------|--------|-------|
| `--color-primary` | `#4A6275` | Ardoise bleue — couleur dominante |
| `--color-primary-light` | `#6A8698` | Hover, dégradés |
| `--color-primary-dark` | `#324455` | Titres, footer |
| `--color-secondary` | `#C4A55A` | Champagne doré — accents, CTA |
| `--color-secondary-light` | `#D4B870` | Hover secondary |
| `--color-accent` | `#E2B5A8` | Rose poudré — détails |
| `--color-light` | `#F7F2EC` | Fond ivoire chaud |
| `--color-light-alt` | `#F0EAE1` | Fond sections alternées |
| `--color-white` | `#FFFFFF` | Blanc pur |
| `--color-dark` | `#324455` | Textes sombres |
| `--color-text` | `#2C3440` | Corps de texte |
| `--color-text-muted` | `#8A8A8A` | Textes secondaires |
| `--color-border` | `#E8DFCF` | Bordures |
| `--color-border-light` | `#EDE6DA` | Bordures légères |

### Typographie
| Variable | Police | Usage |
|----------|--------|-------|
| `--font-heading` | Cormorant Garamond, Georgia, serif | Titres H1–H4 |
| `--font-body` | Montserrat, system-ui, sans-serif | Corps de texte, UI |

### Logo
| Fichier | Utilisation | Taille affichée | Notes |
|---------|------------|-----------------|-------|
| `images/logo-nav.png` | Navbar | 210×70px (CSS + attributs HTML) | Texte seul, fond transparent |
| `images/logo-cc-transparent.png` | Footer | 100% largeur colonne, hauteur auto | Filtre `brightness(0) invert(1)` pour rendu blanc sur fond sombre |
| `images/favicon.png` | Onglet navigateur | 16×16 à 64×64 (navigateur) | Monogramme CC |

### Navbar
- Fond : `rgba(253,250,246,0.92)` avec `backdrop-filter: blur(12px)`
- Hauteur : 72px
- Logo : 210×70px
- Liens : `color: #2C3440 !important`
- Dropdown : `z-index: 1100` (corrigé — était masqué par le contenu des pages)
- `.navbar-inner` : **sans** `overflow: hidden` (supprimé pour permettre l'affichage des dropdowns)

### Composants CSS disponibles
- `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-white`, `.btn-lg`, `.btn-sm`
- `.card`, `.testimonial-card`, `.blog-card`
- `.cta-banner`, `.page-hero` (fond ivoire `linear-gradient(160deg,#FDFAF6,#F7F2EC,#F0E8DE)`)
- `.section-header`, `.section-label`
- `.stats-grid`, `.stat-item`
- `.problem-list`, `.check-list`, `.process-steps`
- `.feature-grid`, `.feature-item`
- `.faq-list`, `.faq-item`
- `.form-group`, `.form-row`
- `.zones-section`, `.zones-cartes`, `.zones-carte` (zones d'intervention de l'accueil)
- `.hero-reperes` (repères sous le titre de l'accueil), `.diff-card` (carte « En pratique »)
- `.avis-resume`, `.avis-lien`, `.avis-bandeau`, `.avis-colonnes`, `.avis-laisser` (avis clients)
- `.article-content` (pour les articles de blog)
- `.footer-logo-img` (filtre blanc, 100% largeur colonne)
- `.reveal`, `.reveal-delay-1/2/3/4` (animations)
- `.grid-2`, `.grid-3`, `.grid-4`
- Vignettes d'articles : `.blog-card-image` en `aspect-ratio: 4/3`, image calée en haut (le texte est dans les visuels)

### Règles de fond par type de section
| Section | Traitement |
|---------|-----------|
| `.page-hero` (toutes pages) | `linear-gradient(160deg,#FDFAF6 0%,#F7F2EC 50%,#F0E8DE 100%)` — texte sombre |
| Sections sombres d'accent (`#4A6275`) | Blanc texte — utilisées ponctuellement pour le contraste (carte « En visio » des zones, bloc Calendly) |
| `.cta-banner` | Dégradé ivoire `#EFE8DF → #F5EFE8 → #EDE0D4` |
| Footer | Fond ardoise foncé `#2A3A48`, texte blanc |

---

## 5. Pages & Contenu

### Maillage interne
```
index.html
  ├── coaching-managers.html
  ├── coaching-entreprises.html
  ├── coaching-individuel.html
  ├── avis.html
  ├── a-propos.html
  ├── blog.html
  └── contact.html

coaching-managers.html → coaching-entreprises.html, coaching-individuel.html, avis.html, contact.html
coaching-individuel.html / coaching-entreprises.html / contact.html → avis.html
a-propos.html → LinkedIn de Charlotte (+ JSON-LD sameAs LinkedIn & Priorise)
blog.html → blog-article-1/3/4/5/6/7/8.html

Toutes les pages → mentions-legales.html, politique-confidentialite.html, cgv.html (footer)
```

### Placeholders à remplacer avant mise en production
| Placeholder | Emplacement | Valeur attendue |
|-------------|-------------|-----------------|
| `[Adresse complète]` | Mentions légales, CGV, Politique conf. | Adresse postale réelle |
| `[XX XXX XXX XXXXX]` | Footer (15 pages), Mentions légales, CGV | Numéro SIRET réel |
| `[contact@charlotte-chatel-coaching.fr]` | Mentions légales, CGV, Politique conf., contact.html | Email professionnel réel |
| `[+33 X XX XX XX XX]` | Mentions légales, contact.html | Téléphone réel |
| `[votre-lien-calendly]` | contact.html | URL Calendly réelle |
| `[à compléter selon l'organisme adhérent]` | CGV art. 12 | Organisme médiateur consommation |

---

## 6. SEO

### Structure SEO par page
Chaque page possède :
- `<title>` optimisé (60-70 caractères)
- `<meta name="description">` (150-160 caractères)
- `<link rel="canonical">` (à mettre à jour avec le vrai domaine)
- `<h1>` unique
- `Schema.org` JSON-LD (Person, Service, FAQPage selon les pages)
- Maillage interne vers pages connexes

### Mots-clés prioritaires
| Page | Mot-clé principal |
|------|------------------|
| index.html | coach professionnel Paris / Hauts-de-Seine / Évreux |
| coaching-managers.html | coaching manager, coach prise de poste |
| coaching-entreprises.html | coach RH entreprise, accompagnement DRH |
| coaching-individuel.html | coaching transition professionnelle, reconversion |

> ⚠️ Les `<title>`, meta descriptions, mots-clés et JSON-LD n'ont **pas encore** été révisés : ils citent encore Normandie, équicoaching, séminaires et « certifiée ICF ». Passe SEO complète prévue en fin de corrections.

---

## 7. Déploiement

### Hébergement
- **Dépôt GitHub** : https://github.com/LaBeck53/equilibre-coaching
- **GitHub Pages** : https://labeck53.github.io/equilibre-coaching/
- **Branche de déploiement** : `main` / root `/`
- **Délai de déploiement** : automatique, ~1-2 minutes après chaque push

### Pour mettre à jour le site
```bash
# Dans le dossier du projet
git add -A
git commit -m "Description des modifications"
git push origin main
# GitHub Pages se met à jour automatiquement en ~1-2 minutes
```

> **Note** : si le push échoue avec une erreur HTTP 400 (fichiers volumineux), augmenter le buffer Git :
> ```bash
> git config http.postBuffer 524288000
> git push origin main
> ```

### Visualisation locale
Ouvrir directement le fichier dans le navigateur (aucun serveur nécessaire) :
`file:///Users/julienbechkri/ChatelDev/equilibre-coaching/index.html` — recharger avec Cmd+R (Cmd+Maj+R si le CSS ne se met pas à jour).

Variante avec serveur (ex-adresse `http://localhost:4322/`) :
```bash
cd /Users/julienbechkri/ChatelDev/equilibre-coaching
python3 -m http.server 4322
```

### Domaine personnalisé (optionnel)
Pour utiliser un domaine type `charlotte-chatel-coaching.fr` :
1. Acheter le domaine (OVH, Gandi, Namecheap…)
2. Dans GitHub Pages → Custom domain → entrer le domaine
3. Chez le registrar, créer un enregistrement CNAME : `www` → `labeck53.github.io`
4. Activer "Enforce HTTPS"
5. Mettre à jour toutes les `<link rel="canonical">` dans les pages HTML

---

## 8. Mémoire projet — Décisions & contexte

### Refonte design (v2.0 — sept. 2026)
La charte graphique a été entièrement revue pour correspondre à la communication réseaux sociaux de Charlotte :
- **Palette** : ivoire chaud / ardoise bleue pastel / champagne doré (remplace le vert forêt)
- **Typographie** : Cormorant Garamond (titres) + Montserrat (corps) — remplace Playfair Display + Inter
- **Logo** intégré en navbar (texte seul, PNG transparent) et footer (filtre blanc CSS)
- **Fond des heroes** : ivoire clair sur toutes les pages pour une DA "très légère et aérée"
- **Exception** : le hero équicoaching conserve un fond pastel nature (sauge/ardoise/sable) pour son caractère différenciant

### Pourquoi ce stack (HTML/CSS/JS pur) ?
- La cliente n'a pas de développeur en interne
- Zéro maintenance technique requise
- Déploiement immédiat sur GitHub Pages (gratuit)
- Performance maximale (pas de JS framework)
- Modifiable facilement par n'importe quel dev

### Décisions techniques notables
- **`overflow: hidden` supprimé de `.navbar-inner`** : causait le masquage des dropdowns derrière le contenu des pages. Le bouton "Prendre RDV" est maintenu en place par `white-space: nowrap; flex-shrink: 0` sur `.nav-cta`.
- **`z-index: 1100` sur `.dropdown`** : assure l'affichage au premier plan sur toutes les pages.
- **`filter: brightness(0) invert(1)` sur `.footer-logo-img`** : permet d'utiliser le même PNG transparent en noir sur fond clair (navbar) et en blanc sur fond sombre (footer) sans dupliquer le fichier.
- **Cache busting `?v=N`** sur `css/style.css` (actuellement `v=16`) : incrémenté à chaque modification importante du CSS pour forcer le rechargement navigateur.
- **`git config http.postBuffer 524288000`** : configuré pour permettre le push de commits incluant des fichiers image (> 1 Mo chacun).
- **`css/mobile.css` séparé** : les inline styles du HTML ne peuvent pas être overridés par des media queries classiques sans `!important`. Ce fichier centralise tous les overrides responsive.

### Sections sombres intentionnelles (`background:#4A6275`)
Certaines sections utilisent délibérément le fond ardoise foncé pour créer du contraste visuel :
- Contact : bloc Calendly placeholder
- Coaching managers : bloc "Zones d'intervention"
- Index : carte « En visio » des zones d'intervention
Ces sections gardent du texte blanc/clair — **ne pas les passer en texte sombre**.

### Décisions UX notables
- **Panneau hero droit masqué sur mobile** : le bloc "Ce que vous allez obtenir" est caché sur mobile pour que le CTA reste visible sans scroll.
- **Accroche de l'accueil** : « Prendre du recul pour mieux avancer. Pour vos équipes comme pour vous-même. » — parle aux deux cibles.
- **Repères vrais à la place des compteurs** (accueil et À propos) : 15 ans d'expérience RH · Entreprises & particuliers · Évreux · Paris · 4,8/5 avis.
- **Avis** affichés en « Prénom I. », note moyenne calculée sur les avis uniques ; mention légale de provenance sur `avis.html`.

### Procédure : publier un nouvel article
1. Extraire l'image du PDF (PyMuPDF) → JPEG ~1000 px dans `images/article-<slug>.jpg`.
2. Créer `blog-article-N.html` à partir du dernier article (head SEO + JSON-LD `datePublished`, hero, corps `.article-content`, « À lire aussi », CTA).
3. Reprendre le texte de l'auteure fidèlement, corriger seulement les fautes de frappe.
4. `blog.html` : passer l'article « À la une » et ajouter sa carte en tête de grille (`data-category`).
5. `index.html` : garder les 3 articles les plus récents.
6. Ajouter le lien dans la colonne « Blog » du bas de page des pages blog.

---

## 9. Historique des versions

| Version | Date | Changements |
|---------|------|-------------|
| v1.0 | Avril 2026 | Création initiale — 12 pages, CSS, JS, 3 articles, palette verte |
| v1.1 | Avril 2026 | Ajout `DOCUMENTATION.md` |
| v1.2 | Avril 2026 | Fix responsive mobile — `css/mobile.css` injecté dans les 12 pages |
| v2.0 | Septembre 2026 | Refonte design complète — nouvelle charte Charlotte Chatel Coaching (logo, couleurs pastels, typographie), pages légales, corrections navbar |
| v2.1 | Novembre 2026 | Retours de Charlotte : 5 nouveaux articles (4 à 8) + vignettes 4:3 ; accueil repositionné entreprises **et** particuliers (accroche, texte, repères vrais, « Ma différence » + carte « En pratique », bloc « Vous ne savez pas par où commencer ? », zones Paris / 92 / Évreux / visio) ; suppression des faux éléments (compteurs, « Ils m'ont fait confiance », faux témoignages) ; vrais avis Priorise + page `avis.html` ; équicoaching et séminaires retirés et archivés hors site ; encart « Ces situations vous parlent » déplacé vers Coaching managers ; À propos réécrite avec le vrai parcours, les vraies formations et un lien LinkedIn |

---

## 10. Prochaines étapes

### Urgent (avant toute communication)
- [ ] Confirmer si la certification IFOD (RNCP 6, fin déc. 2026) est obtenue avant d'afficher « coach certifiée »
- [ ] Remplacer « certifiée ICF » partout (bas de page, signatures d'articles, hero/textes À propos, CGV…) par la formulation validée
- [ ] Passe SEO : titres, meta descriptions, mots-clés, JSON-LD (retirer Normandie seule, équicoaching, séminaires)
- [ ] Revoir les textes encore non validés : hero de l'À propos, « Ce que mon background RH change », section « Comment ça se passe » de l'accueil, signatures d'articles (« praticienne en équicoaching »)
- [ ] Remplacer tous les placeholders : SIRET, adresse, email, téléphone, Calendly
- [ ] Mettre à jour les `<link rel="canonical">` avec le vrai domaine
- [ ] Vérifier les pages légales avec un juriste ou via LegalPlace/Captain Contrat

### Court terme
- [ ] Brancher le formulaire de contact (Formspree gratuit recommandé)
- [ ] Intégrer le vrai lien Calendly dans contact.html
- [ ] Compléter le médiateur de consommation dans les CGV (art. 12)

### Moyen terme (v2.1)
- [ ] Domaine personnalisé (ex: `charlotte-chatel-coaching.fr`)
- [ ] Google Analytics 4 ou Plausible (+ mise à jour politique de confidentialité)
- [ ] Google Search Console + sitemap XML
- [ ] Google Business Profile (Évreux)
- [x] Témoignages clients réels (avis Priorise)
- [ ] Ajouter le lien « Avis clients » dans le bas de page de toutes les pages (fait sur l'accueil uniquement)
- [ ] Vignettes illustrées pour les articles 1 et 3 (encore dégradé + icône)
- [ ] Limiter la liste « Blog » du bas de page aux articles récents
- [ ] Optimisation images (WebP, lazy loading)

### Long terme (v3)
- [ ] CMS léger pour que Charlotte gère son blog elle-même
- [ ] Newsletter (Brevo recommandé)
- [ ] Page mentions légales complètes avec politique de cookies (RGPD complet)

---

*Dernière mise à jour : 29 novembre 2026 — v2.1*
