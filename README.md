# Miroir du cours BIA

Ce dépôt publie un miroir de [brevet.initiation.aero](https://brevet.initiation.aero/)
à l'adresse <https://cvermot.github.io/bia/>. Le workflow reconstruit le site
à partir de `cvermot/coursBia` et y ajoute le dernier artefact HTML réussi de
`main`. Il s'exécute toutes les heures et peut être lancé manuellement. Aucun
fichier HTML généré n'est ajouté au dépôt.

## Configuration

1. Dans **Settings > Pages > Build and deployment**, sélectionner **GitHub Actions**.
2. Créer un jeton GitHub personnel à granularité fine, limité au dépôt
   `cvermot/coursBia`, avec la permission **Actions: Read-only**.
3. Dans **Settings > Secrets and variables > Actions** de `cvermot/bia`, ajouter
   ce jeton comme secret nommé `SOURCE_ACTIONS_TOKEN`.
4. Lancer le workflow **Publication du miroir BIA** sur `main` depuis Actions.

Le jeton doit rester valide pour les mises à jour suivantes. Si aucun artefact
non expiré n'est disponible, ou en cas d'erreur d'accès, la publication échoue
et le miroir déjà déployé reste inchangé.

Le workflow ajoute `noindex, nofollow` aux pages HTML et publie un `robots.txt`
à la racine du miroir. Cependant, le protocole robots.txt exige un fichier à
la racine du domaine : `https://cvermot.github.io/bia/robots.txt` ne contrôle
donc pas le crawl de `https://cvermot.github.io/bia/`. Pour l'interdire aux
robots respectueux du protocole, il faudrait configurer
`https://cvermot.github.io/robots.txt` avec `Disallow: /bia/` sur le site
racine du compte. Les directives ne constituent pas une protection d'accès.
