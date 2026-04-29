# EventFreeka — Kit UI · Molécules & Organismes

> Projet réalisé dans le cadre de la formation **The Hacking Project** — Semaine 8, Jour 2.
> Kit UI complet basé sur **Bootstrap 5 + Bootswatch Flatly**, conçu pour l'application de découverte d'événements **EventFreeka**.

---

## Présentation du projet

Ce projet applique les principes de l'**Atomic Design** à l'interface utilisateur d'EventFreeka, une plateforme de découverte et réservation d'événements (concerts, expositions, sport, culture…).

À partir du thème **Bootswatch Flatly** (Bootstrap 5), le kit UI est décliné en **molécules** (composants simples) et **organismes** (ensembles de composants), prêts à être intégrés dans une application Rails.

---

## Structure du projet

```
eventfreeka-atomic-design/
│
├── index.html                    # Page d'accueil du kit UI (liens vers tous les composants)
│
├── navbar.html                   # Organisme : barre de navigation (2 variantes)
├── footer.html                   # Organisme : pied de page complet
├── authentification_form.html    # Organisme : 4 formulaires d'authentification
├── banner.html                   # Molécule : bannière hero + bannière de page
├── cards.html                    # Molécule : 3 types de cartes (événement, user, ville)
├── cards_list.html               # Organisme : grilles de cartes (événements + participants)
├── comments.html                 # Molécule + Organisme : commentaire + section commentaires
├── resource_presentation.html    # Organisme : page de détail d'un événement (show)
├── element_presentation.html     # Molécule : sections texte/image alternées (feature)
├── custom_organism.html          # Organisme custom : types de billets / tarification
│
└── style.css                     # Feuille de style globale (complète Bootswatch Flatly)
```

---

## Technologies utilisées

| Technologie | Version | Rôle |
|---|---|---|
| [Bootstrap 5](https://getbootstrap.com/) | 5.3.3 | Framework CSS de base |
| [Bootswatch Flatly](https://bootswatch.com/flatly/) | 5.3.3 | Thème Bootstrap personnalisé |
| [Bootstrap Icons](https://icons.getbootstrap.com/) | 1.11.3 | Bibliothèque d'icônes |
| [Google Fonts — Poppins](https://fonts.google.com/specimen/Poppins) | — | Police principale |
| CSS3 custom | — | Styles et variables spécifiques EventFreeka |

> Tous les fichiers JS/CSS tiers sont chargés via **CDN** — aucune installation npm requise.

---

## Composants inclus

### Organismes
| Fichier | Description |
|---|---|
| `navbar.html` | Navbar responsive avec dropdown, barre de recherche, 2 variantes (connecté / non connecté) |
| `footer.html` | Footer 4 colonnes : logo, navigation, compte, newsletter + réseaux sociaux |
| `authentification_form.html` | 4 formulaires : connexion, inscription, mot de passe oublié, réinitialisation |
| `cards_list.html` | Grille d'événements (6 cartes + filtres), liste de participants (6 cartes horizontales) |
| `comments.html` | Section commentaires complète : liste + formulaire + réponses imbriquées |
| `resource_presentation.html` | Page show d'un événement : image + sidebar, description + infos secondaires |
| `custom_organism.html` | Section de tarification des billets (Découverte / Standard / VIP) + FAQ + CTA |

### Molécules
| Fichier | Description |
|---|---|
| `banner.html` | Hero banner (accueil) + petite bannière de page intérieure |
| `cards.html` | Carte événement (verticale), carte participant (horizontale), carte ville (image pleine) |
| `comments.html` | Molécule commentaire individuel : avatar, auteur, heure, texte, actions |
| `element_presentation.html` | 3 sections feature alternées texte/image (gauche-droite) |

---

## Comment exécuter le projet avec VS Code

### Étape 1 — Cloner le repository

```bash
git clone https://github.com/VOTRE-USERNAME/eventfreeka-atomic-design.git
cd eventfreeka-atomic-design
```

### Étape 2 — Ouvrir dans VS Code

```bash
code .
```

Ou : **Fichier → Ouvrir le dossier** → sélectionner le dossier du projet.

### Étape 3 — Lancer avec Live Server

1. Installer l'extension **Live Server** (voir section Extensions ci-dessous)
2. Clic droit sur `index.html` dans l'explorateur de fichiers
3. Sélectionner **"Open with Live Server"**
4. Le navigateur s'ouvre automatiquement sur `http://127.0.0.1:5500/index.html`

> **Live Server** recharge automatiquement la page à chaque sauvegarde — pas besoin de rafraîchir manuellement.

### Étape 4 — Navigation dans le kit

- La page `index.html` liste tous les composants avec des liens cliquables
- Chaque page de composant possède un lien **"Retour au kit UI"** pour revenir à l'index

---

## Extensions VS Code recommandées

Installez ces extensions avant de travailler sur le projet (**Ctrl+Shift+X** pour ouvrir le marketplace) :

### Essentielles

| Extension | ID | Utilité |
|---|---|---|
| **Live Server** | `ritwickdey.liveserver` | Lance un serveur local avec hot-reload — **indispensable** pour prévisualiser les pages |
| **Prettier** | `esbenp.prettier-vscode` | Formate automatiquement le HTML et CSS à la sauvegarde |
| **HTML CSS Support** | `ecmel.vscode-html-css` | Autocomplétion des classes CSS dans les fichiers HTML |
| **Auto Rename Tag** | `formulahendry.auto-rename-tag` | Renomme automatiquement la balise fermante quand on modifie la balise ouvrante |

### Recommandées

| Extension | ID | Utilité |
|---|---|---|
| **Bootstrap 5 Quick Snippets** | `AnbuselvanRocky.bootstrap5-vscode` | Snippets Bootstrap 5 (ex : `b5-navbar`, `b5-card`) |
| **Color Highlight** | `naumovs.color-highlight` | Affiche un aperçu des couleurs CSS directement dans l'éditeur |
| **Path Intellisense** | `christian-kohler.path-intellisense` | Autocomplétion des chemins de fichiers (`href`, `src`) |
| **Bracket Pair Colorizer** | (intégré VS Code) | Colorise les paires de balises imbriquées |
| **GitLens** | `eamodio.gitlens` | Enrichit les fonctionnalités Git dans VS Code |

### Installation rapide (toutes en une commande)

Ouvrir le terminal VS Code (**Ctrl+`**) et lancer :

```bash
code --install-extension ritwickdey.liveserver
code --install-extension esbenp.prettier-vscode
code --install-extension ecmel.vscode-html-css
code --install-extension formulahendry.auto-rename-tag
code --install-extension AnbuselvanRocky.bootstrap5-vscode
code --install-extension naumovs.color-highlight
code --install-extension christian-kohler.path-intellisense
code --install-extension eamodio.gitlens
```

---

## Charte graphique

| Élément | Valeur |
|---|---|
| Thème Bootstrap | Bootswatch **Flatly** |
| Couleur principale | `#2C3E50` (bleu nuit) |
| Couleur accent | `#18BC9C` (vert teal) |
| Police | **Poppins** (Google Fonts) |
| Rayon de bordure standard | `10px` |
| Rayon de bordure large | `16px` |

---

## Pousser le projet sur GitHub

```bash
# Initialiser Git (si pas encore fait)
git init

# Ajouter tous les fichiers
git add .

# Premier commit
git commit -m "Initial commit — EventFreeka UI Kit : molécules et organismes"

# Lier au repository GitHub (remplacer VOTRE-USERNAME)
git remote add origin https://github.com/VOTRE-USERNAME/eventfreeka-atomic-design.git

# Pousser sur la branche principale
git push -u origin main
```

---

## Auteur

Projet réalisé dans le cadre de la formation **The Hacking Project** — Semaine 8, Jour 2.

---

*Fait avec Bootstrap 5 + Bootswatch Flatly*
