# Charlotte Chatel Coaching — Documentation Projet

> Version 2.0 — Septembre 2026
> Développé par : Julien Bechkri
> Client : Charlotte Chatel — Coach professionnelle certifiée ICF/RNCP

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
- Coach indépendante certifiée ICF/RNCP, ancienne DRH
- 15 ans d'expérience en ressources humaines
- Basée en Normandie (Eure · 27), intervient aussi sur Paris et en visio
- Spécialités : coaching de managers, coaching RH/entreprises, équicoaching, séminaires d'entreprise

### Ce qui la différencie
- **Background RH terrain** (DRH groupe 800 personnes) → elle parle le langage de l'entreprise
- **Équicoaching** (coaching avec médiation équine) → rareté forte sur le marché
- **Double cible** : entreprises (prioritaire) + particuliers (secondaire)

### Objectifs du site
| Priorité | Objectif |
|----------|----------|
| 1 | Générer des prises de contact (leads) |
| 2 | Référencement Google (SEO local + national) |
| 3 | Image professionnelle, crédible et humaine |
| 4 | Valoriser l'équicoaching comme différenciateur fort |

---

## 2. Spécifications fonctionnelles

### Fonctionnalités présentes

- **Navigation** : menu sticky avec dropdowns (z-index corrigé), hamburger mobile, maillage interne
- **Formulaire de contact** : HTML natif (à brancher sur Formspree ou Netlify Forms)
- **Prise de RDV** : intégration Calendly (placeholder — URL à remplacer)
- **Blog** : statique HTML (3 articles rédigés + page listing)
- **Scroll reveal** : animations d'apparition au scroll (IntersectionObserver)
- **Compteurs animés** : statistiques (15 ans, 200 managers…)
- **FAQ Accordion** : pages coaching et équicoaching
- **Responsive / Mobile first** : breakpoints 480 / 768 / 1024px — `css/style.css` + `css/mobile.css`
- **Pages légales** : mentions légales, politique de confidentialité (RGPD), CGV

### Fonctionnalités non incluses (à prévoir v3)
- CMS (Netlify CMS, Decap, ou autre) pour gestion des articles de blog
- Newsletter (Mailchimp / Brevo)
- Analytics (Google Analytics 4 ou Plausible)
- Chat / WhatsApp flottant
- Témoignages dynamiques

---

## 3. Architecture du projet

```
equilibre-coaching/
│
├── index.html                      ← Page d'accueil (orientée entreprises)
├── a-propos.html                   ← Parcours + certifications + valeurs + photo Charlotte
├── coaching-managers.html          ← Page SEO prioritaire entreprises
├── coaching-entreprises.html       ← Accompagnement DRH / RH
├── coaching-individuel.html        ← Particuliers (transition, bilan, sens)
├── equicoaching.html               ← Page différenciante signature (hero atmosphérique)
├── seminaires.html                 ← Séminaires & team building
├── blog.html                       ← Listing des articles
├── blog-article-1.html             ← "Manager en difficulté" (~900 mots)
├── blog-article-2.html             ← "Équicoaching & leadership" (~800 mots)
├── blog-article-3.html             ← "100 premiers jours manager" (~950 mots)
├── contact.html                    ← Formulaire + Calendly + carte zones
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
│   └── [autres variantes logo]     ← Versions intermédiaires conservées
│
├── STRATEGIE-SEO.md                ← Plan SEO 3 mois + 40 mots-clés
└── DOCUMENTATION.md                ← Ce fichier (v2.0)
```

### Dépendances externes
| Ressource | Usage | Chargement |
|-----------|-------|------------|
| Google Fonts — Cormorant Garamond + Montserrat | Typographie | Via `<link>` dans chaque `<head>` |
| Aucune librairie JS | — | Vanilla JS uniquement |
| Aucun framework CSS | — | CSS custom (variables + BEM-like) |

> **Choix volontaire** : zéro dépendance npm, zéro build step. Le site s'ouvre en double-cliquant sur `index.html` ou via n'importe quel serveur statique.

---

## 4. Design System

Défini dans `css/style.css` via variables CSS (`:root`). Version actuelle : `?v=5`.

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
- `.zones-grid`, `.zone-tag`
- `.article-content` (pour les articles de blog)
- `.footer-logo-img` (filtre blanc, 100% largeur colonne)
- `.reveal`, `.reveal-delay-1/2/3/4` (animations)
- `.grid-2`, `.grid-3`, `.grid-4`

### Règles de fond par type de section
| Section | Traitement |
|---------|-----------|
| `.page-hero` (toutes pages sauf équicoaching) | `linear-gradient(160deg,#FDFAF6 0%,#F7F2EC 50%,#F0E8DE 100%)` — texte sombre |
| Hero équicoaching (spécial) | `linear-gradient(135deg,#C8D8CE,#D4DDE6,#DDD0BC)` — texte sombre sur pastel nature |
| Sections sombres d'accent (`#4A6275`) | Blanc texte — utilisées ponctuellement pour le contraste (FAQ équicoaching, section séminaires) |
| `.cta-banner` | Dégradé ivoire `#EFE8DF → #F5EFE8 → #EDE0D4` |
| Footer | Fond ardoise foncé `#2A3A48`, texte blanc |

---

## 5. Pages & Contenu

### Maillage interne
```
index.html
  ├── coaching-managers.html
  ├── coaching-entreprises.html
  ├── equicoaching.html
  ├── seminaires.html
  ├── a-propos.html
  └── contact.html

coaching-managers.html → coaching-entreprises.html, equicoaching.html, contact.html
equicoaching.html → coaching-managers.html, seminaires.html, contact.html
blog.html → blog-article-1/2/3.html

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
| `[Lien LinkedIn]` | Footer index.html | URL profil LinkedIn |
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
| index.html | coaching entreprise Normandie |
| coaching-managers.html | coaching manager Normandie, coach manager en difficulté |
| equicoaching.html | équicoaching entreprise, coaching avec chevaux leadership |
| coaching-entreprises.html | coach RH entreprise, accompagnement DRH |
| seminaires.html | séminaire coaching entreprise Normandie |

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
```bash
cd /Users/julienbechkri/ChatelDev/equilibre-coaching
python3 -m http.server 8080
# Ouvrir http://localhost:8080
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
- **Cache busting `?v=5`** sur `css/style.css` : incrémenté à chaque modification importante du CSS pour forcer le rechargement navigateur.
- **`git config http.postBuffer 524288000`** : configuré pour permettre le push de commits incluant des fichiers image (> 1 Mo chacun).
- **`css/mobile.css` séparé** : les inline styles du HTML ne peuvent pas être overridés par des media queries classiques sans `!important`. Ce fichier centralise tous les overrides responsive.

### Sections sombres intentionnelles (`background:#4A6275`)
Certaines sections utilisent délibérément le fond ardoise foncé pour créer du contraste visuel :
- Équicoaching : section "4 idées reçues"
- Séminaires : section "Intégrez l'équicoaching"
- Contact : bloc Calendly placeholder
- Coaching managers : bloc "Zones d'intervention"
- Index : section équicoaching focus
Ces sections gardent du texte blanc/clair — **ne pas les passer en texte sombre**.

### Décisions UX notables
- **Panneau hero droit masqué sur mobile** : le bloc "Ce que vous allez obtenir" est caché sur mobile pour que le CTA reste visible sans scroll.
- **Hero équicoaching atmosphérique** : seule page avec un hero non-ivoire. Fond pastel nature (sauge/ardoise/sable) pour évoquer l'univers cheval/nature sans être sombre.

---

## 9. Historique des versions

| Version | Date | Changements |
|---------|------|-------------|
| v1.0 | Avril 2026 | Création initiale — 12 pages, CSS, JS, 3 articles, palette verte |
| v1.1 | Avril 2026 | Ajout `DOCUMENTATION.md` |
| v1.2 | Avril 2026 | Fix responsive mobile — `css/mobile.css` injecté dans les 12 pages |
| v2.0 | Septembre 2026 | Refonte design complète — nouvelle charte Charlotte Chatel Coaching (logo, couleurs pastels, typographie), pages légales, corrections navbar |

---

## 10. Prochaines étapes

### Urgent (avant toute communication)
- [ ] Remplacer tous les placeholders : SIRET, adresse, email, téléphone, Calendly, LinkedIn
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
- [ ] Témoignages clients réels
- [ ] Optimisation images (WebP, lazy loading)

### Long terme (v3)
- [ ] CMS léger pour que Charlotte gère son blog elle-même
- [ ] Newsletter (Brevo recommandé)
- [ ] Page mentions légales complètes avec politique de cookies (RGPD complet)

---

*Dernière mise à jour : septembre 2026 — v2.0*
