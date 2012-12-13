L’idée principale est de fournir un adaptateur d’image pour les grands conteneurs (par exemple : hdf5, netcdf, ...) sous la forme d’images tuilées.

## Notations & Concepts

## TiledImageAdapter (avec en template un TileImagePolicy et un TileImageFactory)

- Value est la valeur du point p

- l’opérateur () est défini comme ceci pour tout point p appartenant à DFile (cf. TileImageFactory) : demander à la Policy la valeur du point p
- setValue fonctionne identiquement à l’opérateur () mais pour écrire la valeur du point p

- constRange permet de parcourir séquentiellement (via la Policy) le range des domaines Di
- Range fonctionne identiquement à constRange

## CTiledImagePolicy

**Objectifs**: définit une politique de cache d'images tuilées. Retourne une image DGtal. Doit avoir une méthode `requestImage` qui étant donné un domaine, retourne un pointeur vers un conteneur d'image associant les points du domaine à des valeurs à ces points (Domaine x Value).
Cette image est soit déjà dans le cache, soit demandée à une classe du concept CImageFactory puis mise elle aussi en cache.

**Modèles de ce concept**
  
 - simple sauvegarde de la dernière image courante,
 - sauvegarde de la liste des n dernière images (STLVector) triées par fréquence d'accès,
 - sauvegarde de la liste des 8 images voisines (STLMap) de la dernière image courante
 - ...

**Inner type du concept**
 - `Domain`: type du domaine
 - `Image`: type de l'image

**Interface**
 - constructor
 - `Image * requestImage(const Domain &aDomain)` 

***


Note : le domaine DFile de la classe TileImageFactory est la réunion de tous les sous-domaines Di du TileImagePolicy.

Paramètres du constructeur :

- la liste de tous les domaines Di (explicite ou calculée)

Variables membres :

- Dc le domaine courant
- image-c : l’image courante
- la liste des images-i disponibles en mémoire

Fonctions :

- setPolicy : permet de positionner la Policy (ex. : 1 image, n images, les images voisines…)
- getPolicy : permet de récupérer la Policy

- getValue : si p appartient au domaine courant Dc alors on retourne la valeur de l’image courante pour le point p sinon on demande l’accès à l’image-i via getImage-i et on change le domaine courant Dc ainsi que l’image courante image-c
- setValue : fonctionne identiquement à getValue mais pour écrire la valeur du point p

- getImage-i : retourne l’image-i (soit elle est disponible en mémoire, soit on la demande à la Factory et on la garde en mémoire, suivant la Policy)

- nextDomain : permet d’accéder au domaine Di suivant

## CImageFactory

**Objectifs**: retourne une image DGtal. Doit avoir une méthode `requestImage` qui étant donné un domaine, retourne un pointeur vers un conteneur d'image associant les points du domaine à des valeurs à ces points (Domaine x Value).

**Modèles de ce concept**
  
 - mécanisme de chargement fichier par bloc (ex.: hdf5)
 - image virtuelle implicite,
 - ...

**Inner type du concept**
 - `Domain`: type du domaine
 - `Image`: type de l'image

**Interface**
 - constructor
 - `Image * requestImage(const Domain &aDomain)` 

## Examples of models

...
