# Stocking

Application web Ruby on Rails de suivi d'actions boursières.

## À propos du projet

Stocking est ma première application **Ruby on Rails**. Elle permet de rechercher le cours d'une action à partir de son symbole boursier (ticker) et de se constituer une liste personnelle d'actions à suivre.

Fonctionnalités :

- 🔎 Recherche d'une action par son ticker (nom de l'entreprise et dernier cours)
- 👤 Inscription, connexion et réinitialisation du mot de passe avec **Devise**
- 📋 Liste d'actions suivies propre à chaque utilisateur (ajout, modification, suppression)
- 🎨 Interface en **Bootstrap 5**

## Développé avec

[![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=for-the-badge&logo=ruby&logoColor=white)](https://www.ruby-lang.org/)
[![Rails](https://img.shields.io/badge/Rails-D30001?style=for-the-badge&logo=rubyonrails&logoColor=white)](https://rubyonrails.org/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

## Démarrage

### Arborescence

```
StockingApp/
├── 📁 app/
│   ├── 📁 controllers/    # home (recherche), stocks (liste suivie)
│   ├── 📁 models/         # User, Stock
│   └── 📁 views/          # Pages ERB (home, stocks, devise)
├── 📁 config/             # Routes, base de données, configuration
├── 📁 db/                 # Migrations et schéma
├── 📁 public/             # Pages d'erreur et icônes
├── 📁 test/               # Tests des modèles, contrôleurs et système
├── 📄 Gemfile             # Dépendances Ruby
└── 📄 README.md           # Documentation du projet
```

### Prérequis

```
Ruby 3.2.1
Bundler
SQLite3
```

### Installation

1. Cloner le dépôt :

```
git clone https://github.com/ArthurBob/StockingApp.git
cd StockingApp
```

2. Installer les dépendances :

```
bundle install
```

3. Créer la base de données :

```
bin/rails db:create db:migrate
```

4. Lancer le serveur :

```
bin/rails server
```

## Utilisation

Ouvrir `http://localhost:3000`, créer un compte, puis saisir un ticker (par exemple `AAPL`) et cliquer sur **Lookup** pour afficher le cours. La page **Stocks** permet de gérer sa liste d'actions suivies.

> ⚠️ La recherche de cours utilise la gem `stock_quote`, qui s'appuie sur l'API IEX Cloud. Ce service n'étant plus disponible, la recherche ne renvoie plus de données.

## Contact

Arthur Bobeuf
[GitHub](https://github.com/ArthurBob)
