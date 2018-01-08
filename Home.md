Cahier d'avancement de projet




**16/11 - 29/11** : Recherche de projet de visualisation basée sur des données de transport, avec les contraintes suivantes : L'idée doit etre intéressante, réalisable et basée sur des données existentes et récupérables. En effectuant des recherches nous avons trouvé l'API _Distance Matrix_ de Google, qui met à disposition le temps de trajet entre n'importe quel paire de points du globe. 


La donnée que l'on considère est entièrement issue de l'API _Distance Matrix_ de Google. Cette donnée est en principe illimitée, mais dans les fait se récupère par requetes URL avec les bornes maximales de de 100 temps de trajets différents par requete, et  2500 temps de trajets différents par tranche de 24h.
Nous avons donc dans un premier temps récupéré une liste des plus grandes villes de France métropolitaine https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/Villes_de_France_par_taille.csv , et écrit un script Python  générant automatiquement les URL nécessaires à partir de ce fichier https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/Generateur_URL.py . Ceci nous à fourni plusieurs fichiers .json, chacun contenant la table des temps de trajet entre dix villes de la liste.


Nous avons réfléchi à plusieurs solutions de visualisation, mais il nous est apparu rapidement que le meilleur moyen de visualiser ces données, ce de manière interactive, et de confronter ces temps de trajets avec les distances effectives, était de présenter une carte du territoire. L'interraction que nous avons dans un premier temps retenue est la suivante: en cliquant sur une ville de notre choix (mais présentre dans la liste _Villes.csv_), la carte se colore en fonction du temps de trajet partant de la ville sélectionnée, du plus clair au plus foncé au fur et à mesure que l'on s'éloigne de cette ville.


Nous avons enfin écrit une première version d'article pour motiver ce travail et fournir des références sur des travaux antérieurs s'en approchant. Nous avons eu la surprise de trouver une visualisation tres similaire à celle pensée ici, mais datant d'il y a 130 ans.


Notre layout préliminaire à la fin de cette étape: 


[[https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/DessinsDataViz.pdf]]


Ainsi que notre article préliminaire pour la présentation de ce projet :

[[https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/DataVizXianJBElia.pdf]]


**1/12 - 15/12** : En discutant avec les professeurs nous avons fini par développer, pour des raisons de faisabilité, une version simplifiée de la visualisation. Une telle version même simplifiée nécessitant quand même beaucoup de travail, elle est par la suite devenue notre projet principal. Cette version est la suivante: On affiche une carte de france métropolotaine avec un découpage par département au moyen d'un fichier https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/departements.geojson trouvable sur https://github.com/gregoiredavid/france-geojson, et un clic sur un des départements donne une coloration de cette carte, où la couleur de chaque département est déperminée par le temps de trajet entre sa capitale et la capitale du département sélectionné (par capitale on entend ici la ville la plus peuplée).

En nous basant sur les données json (réparties sur 9 fichiers) des temps de trajet entre les 30 plus grandes villes de France, nous avons développé un script D3 préliminaire de cette carte de France: La visualisation présente la carte avec une coloration de 26 départements possible, avec une interaction modifiant la coloration selon le département cliqué, ainsi que les informations de base de chaque département qui apparraissent dans une bulle lors du survol du département avec le pointeur.

A la fin de cette étape nous obtenons une visualisation de la forme :


[[https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/ImageProjet15_12.png]]

**16/12 - 31/12** : Dans la version actuelle la fouille des fichiers json est faite par D3, et nécessite donc l'accès aux 9 fichiers json contenants la donnée et effecture une boucle pour chacun des fichiers. Pour colorer la carte entierement on a besoin d'environ 100 tels fichiers, et un tel fonctionnement n'est alors pas maintenable. Il a donc fallu fabriquer un unique fichier json qui contienne ces données et qui soit facilement remplissable par les données manquantes. On a fait ceci au moyen d'un script Python https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/CreationDonneesCompletes_3.py . 

Le probleme que nous avons rencontré est que notre liste des plus grandes villes de France ne balaye pas l'ensembles de villes-capitales de chaque département. Il a donc été nécessaire de changer de fichier de référence par une liste des département avec pour chacun la plus grande ville, ce qui a été fait en se basant sur le fichier https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/Population_par_dep.xls présentant la répartition de population sur le territoire Francais lors du recensement 2014 est accessible sur le site de l'INSEE. Un script Python nous a fourni la liste désirée https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/DepetCap.csv . Cette liste contient également le classement de chaque ville dans l'ancienne liste et la décomposition de ce classement en dizaine et unité, quantités qui ont servi dans une phase de transition du code D3 mais qui n'a plus servi par la suite.

Basés sur ce nouveau fichier nous éditons notre code de génération d'URL puis commencons la récupération de la donnée, et au fur et à mesure que cette donnée est récupérée, nous remplissons un seul fichier json au moyen du script Python https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/RemplissageDonnees.py. Ceci nous fournit une liste de fichiers incomplets qui servent à remplir petit à petit la coloration de la carte (du fait du nombre restreint de requetes URL autorisées par jour sur l'API de Google, il à fallu 4 jours de récupération de donnée, en comptant les erreurs que nous avons faites à divers endroits de la procédure). En fin de récupération de la donnée nous disposons d'un seul fichier json https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/Donnees_Completes_10.json ainsi qu'une carte complete et fonctionnelle, ou l'affichage du coutour du département balayé par la souris a été rajouté:

[[https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/ImageProjet31_12.png]]


**01/01 - 08/01** : Nous nous sommes concentré sur l'élaboration de la vue synthétique qui vient compléter la vue interactive de la visualisation. Il a d'abord fallu rééditer le ficher de données json en incluant, pour chaque département, la moyenne des temps de trajet en partant de chacun des autres département, ce qui fut fait avec un petit script Python https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/AjoutMoyennes.py , ainsi qu'un autre script permettant d'afficher ces temps moyens dans un format lisible par un humain https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/AjoutMoyennesHeuresMinutes.py . 

Avant de constituer la carte qui affichera ces données, nous avons choisi de créer un bouton de sélection de mode interactif/synthese, plutot qu'un slider. Ces boutons sont intégrés à la visualisation, et faits de facon à interagir losque l'utilisateur passe le curseur dessus ou clique dessus. Après avoir fait ce bouton, on édite le code D3 de coloration de la carte, pour inclure en parametre de la fonction d'affichage le mode dans lequel l'utilisateur se trouve. Ceci permet, lors d'un clic sur la carte ou les boutons, d'actualiser l'affichage des couleurs et du contenu des bulles de description. Nous avons également modifié la réaction d'un département lors du balyage par le curseur, en remplacant l'affichage du contour par une altération de l'opacité du département concerné, ce qui nous a paru plus ergonomique.

L'affichage d'une légende différente pour le mode synthèse à été délicat: Contrairement aux boutons et à la carte, ce n'est pas une seule légende qui est mise à jour lors d'une interaction, mais deux légendes dont l'opacité dépend du mode: La sélection d'un mode affiche la légende correspondante et efface l'autre. Les valeurs de temps moyen se situants entre 3.5 et 7.3 heures, ont a choisi une légende par intervalles de temps d'une heure compris entre 3h et 8h.

Il a enfin été choisi d'inclure une visualisation des temps de trajets moyens, mais avec une moyenne non pas faite sur la surface du territoire mais sur la population de ce territoire. A partir du fichier de répartition de population  https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/Population_par_dep.xls, nous avons édité notre fichier json (apres plusieurs essais, et en plusieurs fois) au moyen d'un script Python https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/AjoutPopulation.py , permettant de joindre pour chaque département : sa population, la population de ses départements de destination (la population de chaque département est donc présente deux fois dans le json), le calcul de temps de trajet moyen sur la population, et le formatage de cette moyenne pour lisibilité par un humain. Ceci fournit un fichier json final https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/Donnees_CompletesHMPPCHM.json .

L'ajout de cette donnée, d'un troisième bouton et d'une troisième carte nous donne alors le rendu final de cette visualisation:

[[https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/ImageProjet10_01.png]]

[[https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/ImageProjet10_01_Bis.png]]

[[https://github.com/LesMatheuxVisualisent/DataVizProjet/blob/master/ImageProjet10_01_Ter.png]]


Visualisations principales sur lesquelles nous nous sommes appuyés:

http://bl.ocks.org/d3noob/5d621a60e2d1d02086bf

http://www.datavis.fr/index.php?page=map-population