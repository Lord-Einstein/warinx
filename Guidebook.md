# Guide de Développement WARINX
## Documentation Technique pour le Site Vitrine

---

## 📋 Vue d'ensemble du projet

Site vitrine pour WARINX, entreprise spécialisée dans les formations et prestations numériques. Le site sera développé en HTML/CSS/JS pur dans un premier temps, avec une migration prévue vers Symfony ou Laravel.

---

## 🎯 Étapes de Développement

### Phase 1 : Préparation et Configuration (Semaine 1)

#### 1.1 Structure du Projet
- Initialiser le dépôt Git avec `.gitignore` approprié
- Créer l'arborescence complète des dossiers
- Installer les outils de développement (Live Server, Prettier, ESLint)
- Configurer un système de versioning sémantique

#### 1.2 Design System
- Extraire toutes les couleurs depuis les maquettes Figma
- Identifier les typographies utilisées (titres, corps, citations)
- Définir les espacements standards (8px, 16px, 24px, 32px, etc.)
- Créer le fichier de variables CSS avec mode dark

#### 1.3 Ressources Normées
- **Font Awesome 6.x** : pour les icônes (CDN ou local)
- **Google Fonts** : intégration des polices personnalisées
- **Normalize.css** : reset CSS pour harmoniser le rendu
- **AOS (Animate On Scroll)** : animations au scroll
- **Swiper.js** : carrousels et sliders
- **GLightbox** : lightbox pour images/vidéos

### Phase 2 : Développement Frontend (Semaines 2-4)

#### 2.1 Structure HTML Sémantique
- Créer les templates de base avec HTML5 sémantique
- Intégrer les balises meta pour le SEO
- Structurer les sections : header, nav, main, sections, footer
- Ajouter les attributs ARIA pour l'accessibilité

#### 2.2 Styles CSS Modulaires
- **Base** : reset, typography, utilities
- **Layout** : grid, flexbox, containers
- **Components** : buttons, cards, forms, navigation
- **Pages** : styles spécifiques par page
- Utiliser la méthodologie BEM pour le nommage des classes

#### 2.3 Pages à Développer
1. **Accueil (index.html)** : hero section, présentation services, CTA
2. **Formations (formations.html)** : catalogue, filtres, cards détaillées
3. **Services (services.html)** : prestations numériques, tarifs
4. **Blog (blog.html)** : articles, actualités, pagination
5. **Contact (contact.html)** : formulaire, informations, map

#### 2.4 Interactivité JavaScript
- Menu responsive avec toggle mobile
- Carrousels et sliders pour les témoignages
- Filtres dynamiques pour les formations
- Validation de formulaires côté client
- Animations au scroll (AOS)
- Lazy loading des images
- Mode dark/light switch

### Phase 3 : Optimisation et Tests (Semaine 5)

#### 3.1 Performance
- Minification CSS/JS
- Compression des images (WebP, formats modernes)
- Lazy loading des ressources
- Mise en cache navigateur
- Optimisation du temps de chargement (<3s)

#### 3.2 Responsive Design
- Mobile First approach (320px+)
- Breakpoints : 576px, 768px, 992px, 1200px, 1400px
- Test sur différents devices et navigateurs
- Images responsive avec `srcset`

#### 3.3 SEO et Accessibilité
- Balises meta complètes (title, description, OG tags)
- Structure de titres hiérarchique (H1-H6)
- Alt text sur toutes les images
- Contraste de couleurs WCAG AA minimum
- Navigation au clavier fonctionnelle
- Test avec screen readers

#### 3.4 Tests et Validation
- Validation W3C (HTML/CSS)
- Tests navigateurs (Chrome, Firefox, Safari, Edge)
- Tests devices (mobile, tablette, desktop)
- Lighthouse audit (performance, SEO, accessibilité)
- Tests de formulaires et interactions

### Phase 4 : Déploiement (Semaine 6)

#### 4.1 Préparation Production
- Build final avec assets optimisés
- Configuration serveur (Apache/Nginx)
- Certificat SSL (HTTPS obligatoire)
- Configuration DNS

#### 4.2 Mise en Ligne
- Upload des fichiers via FTP/SFTP ou Git
- Configuration `.htaccess` (redirections, cache)
- Test complet en production
- Monitoring avec Google Analytics

#### 4.3 Documentation
- Documentation technique du code
- Guide de maintenance
- Procédures de mise à jour
- Backups automatiques

---

## 🛠️ Outils et Technologies

### Obligatoires
- **Font Awesome 6.5+** : `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css`
- **Google Fonts** : polices harmonisées selon design
- **Normalize.css** : harmonisation cross-browser

### Recommandés
- **AOS** : animations au scroll léger et performant
- **Swiper.js** : carrousels modernes et tactiles
- **GLightbox** : lightbox légère sans dépendances
- **EmailJS** : envoi de formulaires sans backend

### Développement
- **VS Code** : éditeur recommandé
- **Live Server** : rechargement automatique
- **Prettier** : formatage du code
- **Git** : versioning

---

## 📐 Standards de Code

### HTML
- Indentation : 2 espaces
- Noms de fichiers : lowercase avec tirets (`desktop-formations.html`)
- Attributs : double quotes
- Sémantique HTML5 stricte

### CSS
- Méthodologie BEM pour le nommage
- Mobile First
- Variables CSS pour toutes les valeurs réutilisables
- Commentaires pour les sections principales

### JavaScript
- ES6+ moderne
- Commentaires JSDoc pour les fonctions
- Gestion des erreurs avec try/catch
- Code modulaire et réutilisable

---

## 🚀 Migration Future (Symfony/Laravel)

### Préparation
- Structure de dossiers compatible
- Séparation claire des templates
- Assets organisés pour intégration
- Documentation des composants réutilisables

### Points d'attention
- Garder les templates HTML propres et modulaires
- Éviter le JavaScript spaghetti
- Préparer la structure pour Twig/Blade
- Documenter les interactions Ajax futures

---

## 📊 Livrables Attendus

1. **Code source complet** avec documentation
2. **Design System** (variables CSS, guide des composants)
3. **Documentation technique** (installation, déploiement)
4. **Guide utilisateur** (gestion du contenu)
5. **Rapports de tests** (performance, accessibilité)

---

## ✅ Checklist Finale

- [ ] Toutes les pages sont fonctionnelles
- [ ] Design responsive sur tous les devices
- [ ] Validation W3C passée
- [ ] Score Lighthouse > 90
- [ ] Accessibilité WCAG AA
- [ ] Formulaires testés et fonctionnels
- [ ] SEO optimisé (meta tags, sitemap, robots.txt)
- [ ] Performance optimale (<3s chargement)
- [ ] Documentation complète
- [ ] Code versionné sur Git

---

**Durée estimée totale : 7 semaines**