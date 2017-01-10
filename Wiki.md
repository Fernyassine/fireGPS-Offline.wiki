# I) Utilisation de l'ancien projet M2

Nous avons bénéficié de l'ancien projet des M2 de l'année 2015-2016 : celui consistait à faire un GPS avec le système d'exploitation Firefox Os (HTML5 + CSS + JavaScript). Le but étant de faire fonctionner le projet en mode OFFLINE. Le mode ONLINE fonctionne et nous avons décidé de nous servir de la plupart des API utilisées pour continuer ce projet.

# II) Open Street Map

Nous avons donc utilisé l'API de cartographie Open Street Map, essentiellement car celle-ci est libre mais elle reste néanmoins très complète et peux même sur certains points rivaliser avec son concurrent google map.

## 1) Description

Open Street Map peut être utilisé offline, sans connexion internet sous plusieurs moyens. En fait, quelques offres online peuvent être largement supérieurs aux autre fournisseurs de données de carte, parce que Open Street Map est libre(aucun coût) et qu'il est libre de télécharger des données en masse. Alors que les fournisseurs de données de cartes commerciaux,vont souvent délibérément utiliser des barrières technique pour limité le stockage ou distribution de leurs données.

Travailler offline est utile pour toute sortes de raison. Le stockage local est souvent plus rapide que faire des requête Internet. Pour travailler dans des localisations rurales où la connexion 3G est non fiable ou sous-terraine (par exemple le métro), Open Street map peut être utilisé dans le monde qui se développe, et dans des zones de catastrophes où l'on n'a pas accès à Internet.

## 2) Téléchargement  de données
Il est possible de télécharger les données des cartes d'Open Street Map d'un certain nombre de façon. Les données sont disponible et il est possible de sélectionner une zone plus petite. Les données viennent en général sous un format XML formaté en .osm. 
Il faut cependant être au courant que : 
- La planète entière représente une énorme quantité de données. Il faut commencer par extraire des régions pour être sûr que ça marche, sachant que la conversion des fichiers des base de données est très longues et utilise beaucoup de ressources.
- Open Street Map est un projet fédératif ce qui veut dire que beaucoup de ressources sont approvisionnées par un tiers. Les serveurs officiels ne sont pas des data-center énormes et n'ont pas de ressources illimitées, ils sont plutôt dédiés à garder les données synchronisées.

# III) Développement
## 1) Logiciel Utilisé 
### a) Mozilla Nightly (https://www.mozilla.org/fr/firefox/channel/desktop/#nightly)
Nous avons utilisé le logiciel Nightly qui est un équivalent à FireFox mais qui dispose de l'outil de développement pour mobile et de FireFox OS mis à disposition par mozilla. Celui-ci permet de déployer l’émulateur avec la version souhaitée du téléphone et de tester l'application
![](http://www.developpez.com/public/images/news/webedi.png)

### b) Maperitive (http://maperitive.net/)
Maperitive est une application qui affiche les carte en temps réel en utilisant OSM et d'autres sources de données.
Pour obtenir les données, il faut un fichier osm. Il y a beaucoup de façon d'en obtenir : 
Télécharger une zone en JOSM et le sauvegarder chez GeoFabrik. Il ne faut pas utiliser de trop grandes zones car Maperitive charge toute les données dans la mémoire.
![](https://i.ytimg.com/vi/LdjXKa5vBeU/maxresdefault.jpg)

## 2) GeoFabrik (http://download.geofabrik.de/)
Nous avons utilisé le site de géofabrik pour obtenir les données des cartes nécessaires aux API pour les convertir en image. Le site extrait et crée les geodata en coupants les fichiers, cartes, tiles. Ils fournissent aussi de l'aide aux utilisateurs d'Open Street Map.
![](http://learnosm.org/images/osm-data/geofabrik-asia.png)

## 3) Leaflet API
Leaflet est la librairie Javascript open source dominante pour les cartes interactives sur mobile. Avec une taille de 33Ko de JavaScript, l'API possède toutes les fonctionnalités minimum nécessaires.
Leaflet est designé avec simplicité, de la performance et facile d'utilisation. Il marche avec toute les plateformes mobiles, et peut accueillir des plugins, possède une documentation de l'API riche, et un code source assez lisible.

## 4) D3.js (https://github.com/d3/d3)
D3 (Data-Driven Documents ou D3.js) est une librairie JavaScript pour visualiser les données en utilisant le web standard. D3 aide à amener les données à exister en utilisant le SVG, Canvas et HTML. D3 combine une visualisation puissante et une interaction technique avec une approche commandée par les données à une manipulation DOM, donnant une capacité complète des navigateurs modernes et la liberté de designer la vrai visualisation de l'interface pour la donnée.

# IV) Avancement du projet
Les cartes étant très volumineuse, on décide d'en télécharger quelques unes sur Geofabrik. C'est alors qu'on utilise Maperitive pour générer les dossiers qui contiennent les cartes. Ces dossiers sont caractérises par l'arborescence suivante : zoom/x/y.png.
Ainsi nous disposons de la "base de données locale" et en y indiquant son chemin (URL du dossiers tiles), l'API leaflet permet d'afficher toutes les cartes selon le zoom. Nous avons décidés de télécharger toutes les régions de France inférieures à 100Mo en .osm, car au delà il faudrait des PC avec beaucoup plus de mémoire pour générer les cartes. L'affichage se fait donc correctement pour des zooms situés de 7 à 11 avec un mode ne nécessitant pas Internet.

# V) Problèmes rencontrés
Nous nous somme orientés vers l'approche de stocker les données brutes sur le mobile et les extraire à la volée coté client, mais cette opération génère un certain nombre d'image et coûte du processeur, et beaucoup de mémoire ce qui tend a manquer sur le mobile en générale, sachant qu'on a eu de sérieux problème de performance même sur ordinateur. Cependant les données de la planète entière représente une énorme quantité de données, on a par conséquent choisi de télécharger seulement une région de France et de travailler sur celle-ci.

