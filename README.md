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

## Generation de france.pmtile et world.pmtile
Données cartographies de la france métropolitaine.

Télécharger go-pmtiles sur https://github.com/protomaps/go-pmtiles

```
pmtiles extract https://build.protomaps.com/20261231.pmtiles france.pmtiles --bbox=-5.15111,41.31667,9.56000,51.08917 --maxzoom=9
pmtiles extract https://build.protomaps.com/20261231.pmtiles world.pmtiles --maxzoom=6
```
### Licence
Données issues de protomaps.com, données elles même issues d'OpenStreetMap.

## Génération de france_nord_cog.tif et france_sud_cog.tif
Données d'élévation de la france métropolitaine.

Télécharger les données Copernicus au pas de 90 m : https://portal.opentopography.org/raster?opentopoID=OTSDEM.032021.4326.1
Les coordonnées téléchargées sont définies par le rectangle dont les coins extrèmes sont de coordonnées : (-5.15111,41.31667) et (9.56000,51.08917)

Produire les fichiers GeoTiff COG (en 2 fichiers, un France Nord, un France Sud pour être sous la limite des 100 Mo de Git Hub Pages) :
```
gdal_translate.exe -ot Int16 -a_nodata -9999 -srcwin 0 0 17653 5865 -of COG -co COMPRESS=DEFLATE -co PREDICTOR=2 output_hh.tif france_nord_cog.tif
gdal_translate.exe -ot Int16 -a_nodata -9999 -srcwin 0 5863 17653 5864 -of COG -co COMPRESS=DEFLATE -co PREDICTOR=2 output_hh.tif france_sud_cog.tif

```
Toute latitude inférieure à 46.203333° est dans la carte nord, les supérieures dans la carte sud.

### Licence
European Space Agency (2024).  <i>Copernicus Global Digital Elevation Model</i>.  Distributed by OpenTopography.  https://doi.org/10.5069/G9028PQB. Accessed 2026-12-31
© DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved.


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
