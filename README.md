# Afrikdoc

README en français pour le projet Afrikdoc — une application Rails moderne
basée sur Rails 8.1 avec importmap/propshaft et SQLite par défaut en
développement.

## Résumé

Afrikdoc est une petite application web Rails (module `Afrikdoc`) qui gère
des médecins, patients, spécialités et rendez‑vous. Le projet utilise :

- Ruby 3.2.x (image Docker : ARG RUBY_VERSION=3.2.2)
- Rails ~> 8.1.1
- SQLite3 en développement
- Importmap + Propshaft pour les assets (pas de Node.js requis pour dev de base)

## Prérequis

- Ruby (recommandé : 3.2.2 — voir `.ruby-version` si présent)
- Bundler
- SQLite3 (pour le développement local)
- Git

Optionnel / production
- Docker (fichier `Dockerfile` fourni)

## Installation (développement)

1. Clonez le dépôt :

```bash
git clone <repo-url>
cd afrikdoc
```

2. Installez les gems :

```bash
bundle install
```

3. Préparez la base de données :

```bash
bin/rails db:create db:migrate db:seed
```

4. Lancer le serveur en développement :

```bash
bin/rails server
# puis ouvrez http://localhost:3000
```

Remarques :
- Le projet utilise Importmap; vous n'avez normalement pas besoin de Node pour
	lancer l'app en mode développement.

## Commandes utiles

- Tests :

```bash
bin/rails test
```

- Précompilation des assets (production) :

```bash
bin/rails assets:precompile
```

- Lint / sécurité (dev) :

```bash
bundle exec rubocop
bundle exec brakeman
bundle exec bundler-audit check --update
```

## Docker (image de production)

Le `Dockerfile` fourni est orienté production. Exemple de build / run :

```bash
docker build -t afrikdoc .
docker run -d -p 80:80 -e RAILS_MASTER_KEY=$(cat config/master.key) --name afrikdoc afrikdoc
```

Note : le conteneur s'attend à avoir `RAILS_MASTER_KEY` disponible en variable
env pour démarrer en production. Voir `bin/docker-entrypoint` pour plus de
détails.

## Structure principale du projet

- `app/` : contrôleurs, modèles, vues, assets
- `config/` : configuration (routes, environnement, initializers)
- `db/` : migrations et `schema.rb`
- `bin/` : scripts d'exécution (rails, setup, docker-entrypoint...)
- `Dockerfile` : image de production
- `Gemfile` : dépendances Ruby

Modèles visibles dans `db/schema.rb` :
- `Doctor`, `Patient`, `Appointment`, `City`, `Specialty`, `DoctorSpecialty`

## Sécurité & qualité

Le projet inclut des gems utiles pour l'audit et la qualité : `brakeman`,
`bundler-audit`, `rubocop-rails-omakase`. Exécutez-les régulièrement :

```bash
bundle exec brakeman
bundle exec bundler-audit check --update
bundle exec rubocop
```

## Déploiement

Le projet est prêt à être packagé en conteneur (voir `Dockerfile`). Pour des
déploiements reproducibles et orchestrés, la configuration `kamal` est
présente dans le `Gemfile` (outil de déploiement optionnel).

## Contribution

1. Forkez le projet
2. Créez une branche feature/fix
3. Ajoutez des tests pour votre modification
4. Ouvrez une pull request