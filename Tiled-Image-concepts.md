## Tiled Image concepts

L’idée principale est de fournir un adaptateur d’image pour les grands conteneurs (par exemple : hdf5, netcdf,…) sous la forme d’images tuilées.

## Notations & Concepts

## TileImageAdapter (avec en template un TileImagePolicy et un TileImageFactory)

- Value est la valeur du point p

- l’opérateur () est défini comme ceci pour tout point p appartenant à DFile (cf. TileImageFactory) : demander à la Policy la valeur du point p
- setValue fonctionne identiquement à l’opérateur () mais pour écrire la valeur du point p

- constRange permet de parcourir séquentiellement (via la Policy) le range des domaines Di
- Range fonctionne identiquement à constRange

## TileImagePolicy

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

## CTileImageFactory

**Objectifs**: retourne une sous-image DGtal d'une image virtuelle. Doit avoir une methode `requestSubImage` qui étant donné un (sous) domaine, retourne une pointeur vers un conteneur d'image associant les points du sous-domaine aux valeurs dans l'image virtuelle à ces points (Sous-domaine x Value) 

**Modèles de ce concept**
  
 - mécanisme de chargement fichier par bloc
 - image virtuelle implicite,
 - ...

**Inner type du concept**
 - `Image` : type image virtuelle
 - `SubDomain`: meme type que Image::Domain ?
 - `SubImage``: type sous-image

**Interface
 - constructor
 - `SubImage * requestSubImage(const SubDomain &aSubDomain)` 


***

- un domaine DFactory (le domaine DFactory doit être un sous-domaine du domaine DFile, cf. ci-dessous)
- le type souhaité pour la valeur des points de l’image (au sens DGtal) retournée (ex. : unsigned char), ce type servira à définir le type Image (ex. : typedef ImageContainerBySTLVector< DFactory, unsigned char> Image;)

Paramètres du constructeur :

- un booléen DataFile pour savoir si on travaille avec une ressource de type fichier ou une forme implicite. Si DataFile=true, DFile est le domaine du fichier image

- le nom du fichier si DataFile=true
- la taille souhaitée du domaine DFile si DataFile=false

Fonctions :

- requestImage : retourne une image (au sens DGtal) pour le domaine DFactory donné en paramètre de la classe


## Examples of models

…
