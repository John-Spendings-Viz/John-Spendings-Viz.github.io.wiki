# Peer-review projet Dataviz Lyon1 M2 2021-2022

Date : 12/12/2021

Groupe auteur de la relecture : 1

Groupe sur lequel porte la relecture : 7

Document de cadrage du groupe relu : [https://github.com/Chaimaa3o9a/DataViz/wiki](https://github.com/Chaimaa3o9a/DataViz/wiki)

# Problème
## Reformuler le problème tel que vous l'avez compris (2/3 phrases maximum)
Nous avons compris que le groupe souhaitait étudier la répartition de la consommation des données mobiles entre les différentes applications d’un smartphone, ainsi que l’évolution de cette consommation au cours de la journée. 

/!\ : Le document de cadrage traite aussi du temps passé sur chaque application ; cependant, temps d’utilisation et consommation de données mobiles ne sont pas forcément corrélés : on peut passer par exemple 1/2h sur l’application “Notes” du téléphone pour faire sa liste de courses et seulement 5 minutes sur l’application YouTube, mais on aura consommé davantage de données sur Youtube que sur l’application Notes.

## Clarifier si le problème vous semble valide. Si oui proposer une direction en particulier qui vous semble intéressante à creuser, si non proposer une alternative réaliste (même données / même contexte global)

Oui, cependant, dans un premier temps, il faudrait vous concentrer uniquement sur la répartition des données en fonction de chaque application, sans regarder selon un axe temporel.

Ensuite, vous pourrez montrer l’évolution de la consommation des données mobiles au cours d’une journée en regardant pour une application donnée par exemple.

# État de l'art
## Proposer deux références (projet, site, article scientifique) complétant celles citées, soyez précis et expliquer pourquoi elle vous semble intéressante pour le groupe

1. [https://dataviz-2019-10.github.io/website-data-consumption/](https://dataviz-2019-10.github.io/website-data-consumption/)

Cette référence est un projet de l’UE Data Visualisation en 2019. On peut voir la consommation de données comparée par application. On peut également avoir des informations sur le type de données utilisées par type d’application (ex: images, vidéos, textes…).

Ce projet semble intéressant pour le groupe car il propose un type de visualisation permettant de comparer efficacement les différentes applications. Nous aimons le fait que le site soit dynamique, avec de nombreuses intéractions. On peut simuler l’utilisation des applications, ce qui permet à chacun de simuler son utilisation personnelle.

2. [https://seifou23.github.io/Conso-donnee-premier-arriere/](https://seifou23.github.io/Conso-donnee-premier-arriere/)

Ce projet provient également de la galerie de projets de l’UE réalisés en 2019. Il montre la séparation de la consommation des données mobiles quand l’application est au premier-plan et quand l’application est en arrière-plan.

Cette catégorisation entre données utilisées au premier-plan et données en arrière-plan est pertinente : par exemple, certaines applications font en effet des opérations en tâche de fond (ex : synchronisation avec le compte Google / Apple associé au téléphone pour l’application Contacts).
De plus, le mode storytelling est intéressant.
En outre, le design du site est attirant.

Enfin, le groupe a ajouté de l’interactivité sur la visualisation : on peut choisir les données utilisées pour chaque visualisation.

# Proposition
## Expliquer ce que vous aimez (3 phrases)
- Le fait que l’on regarde par application car on ne consomme pas autant de données mobiles sur YouTube que sur l’application Notes
- Le fait que vous ayez plusieurs objectifs : vous montrez l’évolution de l’utilisation des données mobiles au cours de la journée, ainsi que la répartition en fonction de l’application donnée. Cela peut donner lieu à des visualisations intéressantes.

## Expliquer ce que vous auriez fait différemment (3 suggestions).
- Sur la première esquisse, vous choisissez une représentation continue (courbe) pour seulement 3 points : nous aurions soit :
  - Augmenté le nombre de points (1 par demi-heure sur toute la journée)
  - Choisi une représentation en histogramme par exemple (par tranches d’heures)
-  Sur la deuxième esquisse, l’axe horizontal n’est pas utilisé : est-ce un axe temporel ? y a t’il un autre rectangle pour l’autre membre du groupe ? Si l’axe horizontal n’est pas utilisé, autant avoir un rectangle par application (sous forme d'histogramme) ?
- Nous nous serions davantage appuyés sur d’autres visualisations existantes, car la visualisation proposée dans ”Travaux importants liés au projet” s’éloigne un peu de la problématique. 

## Expliquer ce que vous aimeriez voir (3 suggestions)
- Sur les deux esquisses, il faudrait ajouter un titre, et préciser les interactions possibles de l’utilisateur (clic de souris, survol de souris…)
- Il serait intéressant de séparer l’utilisation des données mobiles en premier-plan de celles utilisées en arrière-plan (voir le projet n°2 dans « État de l’art »).
- Comme vous utilisez les données d’au moins 2 personnes différentes, il serait intéressant de voir comment vous juxtaposez les données des 2 membres du groupe : quelle représentation utiliserez-vous ? ajouterez-vous des options pour choisir une personne en particulier ?
