warinx-website/
│
├── index.html                          # Page d'accueil
├── formations.html                     # Page catalogue formations
├── services.html                       # Page prestations numériques
├── blog.html                          # Page blog/actualités
├── contact.html                       # Page contact
├── about.html                         # Page à propos
├── mentions-legales.html              # Mentions légales
├── politique-confidentialite.html     # Politique de confidentialité
├── sitemap.xml                        # Plan du site pour SEO
├── robots.txt                         # Instructions pour les robots
├── favicon.ico                        # Favicon du site
├── manifest.json                      # PWA manifest
│
├── assets/                            # Ressources statiques
│   │
│   ├── css/                          # Feuilles de style
│   │   ├── variables.css             # Variables CSS (couleurs, polices, etc.)
│   │   ├── reset.css                 # Reset/Normalize CSS
│   │   ├── base.css                  # Styles de base (typography, utilities)
│   │   ├── layout.css                # Structure (grid, containers, sections)
│   │   ├── components/               # Styles des composants
│   │   │   ├── header.css           # Header et navigation
│   │   │   ├── footer.css           # Footer
│   │   │   ├── buttons.css          # Boutons
│   │   │   ├── cards.css            # Cards formations/services
│   │   │   ├── forms.css            # Formulaires
│   │   │   ├── modals.css           # Modales
│   │   │   ├── hero.css             # Sections hero
│   │   │   ├── testimonials.css     # Témoignages
│   │   │   ├── pricing.css          # Tables de prix
│   │   │   └── blog-cards.css       # Cards articles blog
│   │   ├── pages/                    # Styles spécifiques par page
│   │   │   ├── home.css             # Page accueil
│   │   │   ├── formations.css       # Page formations
│   │   │   ├── services.css         # Page services
│   │   │   ├── blog.css             # Page blog
│   │   │   └── contact.css          # Page contact
│   │   ├── animations.css            # Animations et transitions
│   │   ├── responsive.css            # Media queries globales
│   │   └── main.css                  # Fichier principal (imports)
│   │
│   ├── js/                           # Scripts JavaScript
│   │   ├── main.js                   # Script principal
│   │   ├── config.js                 # Configuration globale
│   │   ├── utils/                    # Fonctions utilitaires
│   │   │   ├── helpers.js           # Fonctions helper génériques
│   │   │   ├── validators.js        # Validation de formulaires
│   │   │   └── api.js               # Appels API (EmailJS, etc.)
│   │   ├── components/               # Composants JavaScript
│   │   │   ├── navigation.js        # Menu responsive
│   │   │   ├── theme-switcher.js    # Basculement dark/light
│   │   │   ├── slider.js            # Carrousels
│   │   │   ├── modal.js             # Modales
│   │   │   ├── filters.js           # Filtres formations
│   │   │   ├── tabs.js              # Onglets
│   │   │   └── accordion.js         # Accordéons
│   │   ├── pages/                    # Scripts spécifiques par page
│   │   │   ├── home.js              # Accueil
│   │   │   ├── formations.js        # Formations
│   │   │   ├── contact.js           # Formulaire contact
│   │   │   └── blog.js              # Blog
│   │   ├── animations.js             # Animations (AOS, scroll)
│   │   └── app.js                    # Initialisation de l'app
│   │
│   ├── images/                       # Images et médias
│   │   ├── logo/                     # Logos WARINX
│   │   │   ├── logo.svg             # Logo principal
│   │   │   ├── logo-light.svg       # Logo mode light
│   │   │   ├── logo-icon.svg        # Icône seule
│   │   │   └── favicon/             # Favicons multi-formats
│   │   ├── hero/                     # Images hero sections
│   │   │   ├── hero-home.jpg
│   │   │   ├── hero-home.webp
│   │   │   └── hero-home@2x.webp
│   │   ├── formations/               # Images formations
│   │   │   ├── formation-1.jpg
│   │   │   ├── formation-2.jpg
│   │   │   └── placeholder.svg
│   │   ├── services/                 # Images services
│   │   │   ├── service-1.jpg
│   │   │   └── service-2.jpg
│   │   ├── team/                     # Photos équipe
│   │   │   ├── member-1.jpg
│   │   │   └── member-2.jpg
│   │   ├── blog/                     # Images articles
│   │   │   ├── article-1.jpg
│   │   │   └── article-2.jpg
│   │   ├── backgrounds/              # Backgrounds et textures
│   │   │   ├── pattern-1.svg
│   │   │   └── gradient-mesh.png
│   │   ├── icons/                    # Icônes personnalisées
│   │   │   └── custom-icons.svg
│   │   └── illustrations/            # Illustrations
│   │       ├── 3d-cube.png
│   │       └── tech-illustration.svg
│   │
│   ├── fonts/                        # Polices locales (optionnel)
│   │   ├── inter/
│   │   │   ├── Inter-Regular.woff2
│   │   │   ├── Inter-Medium.woff2
│   │   │   ├── Inter-SemiBold.woff2
│   │   │   └── Inter-Bold.woff2
│   │   └── poppins/
│   │       ├── Poppins-Regular.woff2
│   │       ├── Poppins-SemiBold.woff2
│   │       └── Poppins-Bold.woff2
│   │
│   ├── videos/                       # Vidéos
│   │   ├── promo.mp4                # Vidéo promotionnelle
│   │   └── background-loop.mp4      # Vidéo de fond
│   │
│   └── data/                         # Données JSON (optionnel)
│       ├── formations.json          # Catalogue formations
│       ├── services.json            # Liste des services
│       └── testimonials.json        # Témoignages clients
│
├── docs/                             # Documentation
│   ├── README.md                     # Documentation principale
│   ├── SETUP.md                      # Guide d'installation
│   ├── ARCHITECTURE.md               # Architecture détaillée
│   ├── STYLEGUIDE.md                 # Guide de style
│   ├── DEPLOYMENT.md                 # Guide de déploiement
│   └── CHANGELOG.md                  # Historique des versions
│
├── tests/                            # Tests (pour future intégration)
│   ├── unit/                         # Tests unitaires
│   └── integration/                  # Tests d'intégration
│
├── config/                           # Configuration
│   ├── .editorconfig                 # Configuration éditeur
│   ├── .prettierrc                   # Configuration Prettier
│   └── .eslintrc.json                # Configuration ESLint
│
├── .git/                             # Git (auto-généré)
├── .gitignore                        # Fichiers à ignorer
├── .htaccess                         # Configuration Apache
├── package.json                      # Dépendances NPM (si utilisé)
├── README.md                         # README du projet
└── LICENSE                           # Licence du projet


═══════════════════════════════════════════════════════════════════════
EXPLICATIONS DES CHOIX D'ARCHITECTURE
═══════════════════════════════════════════════════════════════════════

1. STRUCTURE PLATE POUR LES PAGES HTML
   → Toutes les pages HTML à la racine pour des URLs propres
   → Facilite le SEO et la navigation
   → URLs : warinx.com/formations.html au lieu de /pages/formations.html

2. ORGANISATION CSS MODULAIRE
   → Séparation variables / base / composants / pages
   → Facilite la maintenance et la réutilisabilité
   → Préparation pour future migration vers Sass/SCSS
   → Import centralisé dans main.css

3. JAVASCRIPT ORGANISÉ PAR FONCTIONNALITÉ
   → Séparation utils / components / pages
   → Code modulaire et réutilisable
   → Facilite le debugging et les tests
   → Préparation pour bundler (Webpack/Vite) futur

4. ASSETS OPTIMISÉS
   → Images organisées par contexte d'utilisation
   → Support multi-format (JPG, WebP, SVG)
   → Images responsive avec @2x pour retina
   → Lazy loading prévu

5. DOCUMENTATION COMPLÈTE
   → Docs séparées pour chaque aspect du projet
   → Facilite l'onboarding des nouveaux développeurs
   → Guide de contribution et de déploiement

6. CONFIGURATION POUR OUTILS DE DÉVELOPPEMENT
   → EditorConfig : cohérence entre IDE
   → Prettier : formatage automatique
   → ESLint : qualité du code JavaScript

7. PRÉPARATION MIGRATION FRAMEWORK
   → Structure compatible Symfony/Laravel
   → Assets séparés dans /assets
   → Templates prêts pour Twig/Blade
   → Routes préparées pour routing framework

═══════════════════════════════════════════════════════════════════════
BONNES PRATIQUES RECOMMANDÉES
═══════════════════════════════════════════════════════════════════════

✓ Nommer les fichiers en minuscules avec tirets (kebab-case : Ex___ features-languages.html)
✓ Utiliser des noms descriptifs et explicites
✓ Grouper les fichiers par fonctionnalité
✓ Limiter la profondeur des dossiers à 3-4 niveaux max
✓ Documenter chaque module important
✓ Versionner avec Git dès le début
✓ Utiliser un .gitignore approprié
✓ Prévoir un dossier /build ou /dist pour la production