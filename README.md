# Miroir du cours BIA

Ce dépôt publie un miroir de [brevet.initiation.aero](https://brevet.initiation.aero/)
à l'adresse <https://cvermot.github.io/bia/>. Le workflow reconstruit le site
à partir de `cvermot/coursBia` et y ajoute le dernier artefact HTML réussi de
`main`. Il est déclenché après chaque déploiement réussi de `cvermot/coursBia`
et peut aussi être lancé manuellement. Aucun fichier HTML généré n'est ajouté
au dépôt.

## Fichiers statiques

Les fichiers placés dans le dossier `static/` de ce dépôt sont publiés sans
modification sous <https://cvermot.github.io/bia/static/>. Par exemple,
`static/simu/modele.bin` est disponible à l'adresse
`https://cvermot.github.io/bia/static/simu/modele.bin`. Un push sur `main`
modifiant ce dossier relance la publication.

Git refuse les fichiers de plus de 100 Mio et un site GitHub Pages est limité à
1 Go. Ne pas utiliser Git LFS : le workflow publierait les pointeurs à la place
des fichiers.

Chaque exécution du workflow affiche dans son résumé la taille du site, sa
répartition par dossier et les 10 plus gros fichiers.

## Configuration

1. Dans **Settings > Pages > Build and deployment**, sélectionner **GitHub Actions**.
2. Créer un jeton GitHub personnel à granularité fine, limité au dépôt
   `cvermot/coursBia`, avec la permission **Actions: Read-only**.
3. Dans **Settings > Secrets and variables > Actions** de `cvermot/bia`, ajouter
   ce jeton comme secret nommé `SOURCE_ACTIONS_TOKEN`.
4. Dans les secrets Actions de `cvermot/coursBia`, configurer
   `MIRROR_ACTIONS_TOKEN` avec un jeton à granularité fine limité à
   `cvermot/bia` et doté de la permission **Actions: Read and write**.
5. Après activation du déclenchement dans `cvermot/coursBia`, lancer le workflow
   **Publication du miroir BIA** sur `main` depuis Actions si nécessaire.

Le jeton doit rester valide pour les mises à jour suivantes. Si aucun artefact
non expiré n'est disponible, ou en cas d'erreur d'accès, la publication échoue
et le miroir déjà déployé reste inchangé.
Une erreur de déclenchement est signalée par le workflow du site principal,
même si celui-ci a déjà été déployé. L'état du déploiement du miroir peut être
consulté séparément dans l'onglet Actions de `cvermot/bia`.

Les deux pages d'accueil signalent que le site est un miroir et renvoient vers
le cours original. Chaque page HTML comporte une URL canonique vers la page
correspondante du site principal.

Le workflow ajoute `noindex, nofollow` aux pages HTML et publie un `robots.txt`
à la racine du miroir. Cependant, le protocole robots.txt exige un fichier à
la racine du domaine : `https://cvermot.github.io/bia/robots.txt` ne contrôle
donc pas le crawl de `https://cvermot.github.io/bia/`. Pour l'interdire aux
robots respectueux du protocole, il faudrait configurer
`https://cvermot.github.io/robots.txt` avec `Disallow: /bia/` sur le site
racine du compte. Les directives ne constituent pas une protection d'accès.
