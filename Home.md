Cahier d'avancement de projet




16/11 - 29/11 : Recherche de projet de visualisation basée sur des données de transport, avec les contraintes suivantes : L'idée doit etre intéressante, réalisable et basée sur des données existentes et récupérables. En effectuant des recherches nous avons trouvé l'API _Distance Matrix_ de Google, qui met à disposition le temps de trajet entre n'importe quel paire de points du globe. 


La donnée que l'on considère est entièrement issue de l'API _Distance Matrix_ de Google. Cette donnée est en principe illimitée, mais dans les fait se récupère par requetes URL avec les bornes maximales de de 100 temps de trajets différents par requete, et  2500 temps de trajets différents par tranche de 24h.
Nous avons donc dans un premier temps récupéré une liste _Villes.csv_ des plus grandes villes de France métropolitaine, et écrit un script Python  générant automatiquement les URL nécessaires à partir de ce fichier. Ceci nous à fourni plusieurs fichiers .json, chacun contenant la table des temps de trajet entre dix villes de la liste.


Nous avons réfléchi à plusieurs solutions de visualisation, mais il nous est apparu rapidement que le meilleur moyen de visualiser ces données, ce de manière interactive, et de confronter ces temps de trajets avec les distances effectives, était de présenter une carte du territoire. L'interraction que nous avons dans un premier temps retenue est la suivante: en cliquant sur une ville de notre choix (mais présentre dans la liste _Villes.csv_), la carte se colore en fonction du temps de trajet partant de la ville sélectionnée, du plus clair au plus foncé au fur et à mesure que l'on s'éloigne de cette ville.






