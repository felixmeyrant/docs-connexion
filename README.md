# Documentation Connexion

Site de documentation pour Connexion Agency, inspiré de la structure et du design de Dalton Docs.

## 🚀 Démarrage Rapide

### Option 1 : GitHub Pages (Recommandé)

```bash
# 1. Initialiser le repo
git init
git add .
git commit -m "Initial commit: Documentation Connexion style Dalton"

# 2. Créer le repo sur GitHub
# Aller sur github.com > New repository > "connexion-docs"

# 3. Pusher
git remote add origin https://github.com/VOTRE-USERNAME/connexion-docs.git
git branch -M main
git push -u origin main

# 4. Activer GitHub Pages
# Repo > Settings > Pages > Deploy from "main" branch
```

### Option 2 : Test Local

```bash
# Python
python3 -m http.server 8000

# Ou avec npx
npx serve

# Puis ouvrir http://localhost:8000
```

## 📁 Structure

```
connexion-docs-v2/
├── index.html              # Homepage (Introduction)
├── getting-started/        # Section Pour Commencer
│   ├── onboarding.html
│   ├── first-campaign.html
│   └── faq.html
├── divisions/              # Nos Divisions
│   ├── impact.html
│   ├── followerz.html
│   └── capsule.html
├── sectors/                # Spécialisations
│   ├── ecommerce.html
│   ├── btp.html
│   └── immobilier.html
├── methods/                # Nos Méthodes
│   ├── creative-production.html
│   ├── performance-optimization.html
│   └── server-side-tracking.html
└── technical/              # Technique
    ├── platforms.html
    ├── analytics.html
    └── privacy.html
```

## 🎨 Design

### Typographie
- **Font principale** : Red Hat Display (Google Fonts)
- **Graisses** : 300, 400, 500, 600, 700, 800, 900

### Couleurs
- **Primaire** : `#FF6F44` (Orange Connexion)
- **Texte dark** : `#1a1a1a`
- **Texte light** : `#666`
- **Bordures** : `#e5e7eb`
- **Background** : `#ffffff` / `#f9fafb`

### Layout
- **Sidebar** : 280px fixe
- **Header** : 60px fixe
- **Max-width content** : 1200px
- **Responsive** : Sidebar cachée sur mobile (<968px)

## ✨ Fonctionnalités

### Navigation
- ✅ Sidebar fixe avec toutes les sections
- ✅ Header avec logo et liens
- ✅ Navigation active automatique
- ✅ Smooth scroll

### Contenu
- ✅ Hero avec CTA principal
- ✅ Feature cards avec icons
- ✅ Tableau comparatif Connexion vs Agences
- ✅ FAQ concise
- ✅ CTA box finale

### Performance
- ✅ HTML/CSS pur (pas de framework)
- ✅ ~60KB total
- ✅ Load < 1s
- ✅ Responsive mobile

## 🔧 Personnalisation

### Modifier les couleurs
Éditer les variables CSS dans `index.html` ligne ~18 :

```css
:root {
    --primary: #FF6F44;        /* Couleur principale */
    --text-dark: #1a1a1a;      /* Texte foncé */
    --text-light: #666;         /* Texte clair */
    /* ... */
}
```

### Ajouter une page
1. Créer le fichier HTML dans le bon dossier
2. Copier la structure de `index.html`
3. Ajouter le lien dans la sidebar

### Modifier le logo
Remplacer l'URL dans `index.html` ligne ~240 :
```html
<img src="VOTRE-URL-LOGO" alt="Connexion" class="logo">
```

## 📦 Déploiement

### GitHub Pages
1. Push sur GitHub
2. Settings > Pages > Source: main
3. Configurer DNS : CNAME `docs` → `username.github.io`
4. Site live sur `https://docs.connexion.agency`

### Netlify
1. Drag & drop sur netlify.com/drop
2. Ou connecter le repo GitHub

### Vercel
1. Import repo sur vercel.com
2. Deploy automatique

## 🎯 Prochaines Étapes

### Phase 1 : Pages Principales
- [ ] `/getting-started/onboarding.html`
- [ ] `/divisions/impact.html`
- [ ] `/divisions/followerz.html`
- [ ] `/divisions/capsule.html`

### Phase 2 : Spécialisations
- [ ] `/sectors/ecommerce.html` (détails packages, cas clients)
- [ ] `/sectors/btp.html` (CPL, lead gen, exemples)
- [ ] `/sectors/immobilier.html` (projets, drone, pricing)

### Phase 3 : Guides Techniques
- [ ] `/methods/server-side-tracking.html`
- [ ] `/technical/analytics.html`
- [ ] Templates téléchargeables (PDF questionnaires)

## 💡 Inspirations

Design inspiré de :
- https://docs.getdalton.com/ (structure, sidebar, clarity)
- https://www.connexion.agency/ (identité visuelle)

## 📞 Support

Questions ? Contactez l'équipe Connexion :
- Site : https://www.connexion.agency
- Email : hello@connexion.agency

---

**Fait avec ❤️ par l'équipe Connexion**
