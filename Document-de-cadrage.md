Ce document de cadrage va permettre de définir et affiner notre projet,
afin de pouvoir proposer nos pistes de conceptions et nos visualisations souhaitées.

# Quel est le problème abordé / à quel besoin répondez-vous ?

Le problème abordé traite **des dépenses annuelles d'un étudiant** de notre groupe,
qui restera anonyme (on l'appellera John). Le besoin en question est de
connaître les dépenses les plus fréquentes et onéreuses, afin de permettre
à l'étudiant d'**optimiser son budget**.

# À qui s’adresse la visualisation, quelles tâches seront effectuées au travers de votre projet ?

Dans un premier temps, la visualisation s'adresse à l'**étudiant ayant communiqué ses données**.
En effet, cela lui donnera une **représentation de ses dépenses**, et il pourra ainsi les analyser.

A travers notre projet, nous afficherons les **dépenses de l'étudiant**, sous différentes formes (par catégorie,
par période de l'année...), et pourrons donc les afficher **selon différents filtres**.
Mais nous irons également plus loin en les **comparant avec une moyenne nationale**
(moyenne d'un étudiant, ou même d'un Français).

Grâce à cela, notre visualisation pourra s'adresser à toute personne souhaitant **comparer ses dépenses personnelles
à celle d'un étudiant**, ou simplement connaître les dépenses moyennes d'un étudiant en France.

# Sources de données choisies

Nous utiliserons les **données fournies par la banque**, téléchargeables en fichier csv.
Ces données sont suffisamment **complètes**, permettant de fournir le **montant**, le **type d'opération** mais surtout
la **catégorisation** automatique de la dépense. Pour les données personnelles, nous pensons avoir une
bonne base, la limite peut être que certaines opérations ne sont pas catégorisées,
mais il est possible de le faire manuellement.

Nous souhaitons également récupérer des **données nationales**. Leur intérêt majeur est de **permettre la comparaison** avec l'étudiant.
Pour cela, nous utiliserons des **données open data**. Nous avons pu trouver la **proportion de chaque catégorie** selon différents types de métier
(agriculteurs, commerçants, cadres...), et nous pouvons donc obtenir la **proportion moyenne de chaque catégorie** pour les
Français. Cependant, nous n'avons pas spécifiquement la répartition pour les étudiants. </br>
De plus, nous avons quelques chiffres sur les **dépenses moyennes des étudiants**, mais pas par catégorie.
La difficulté est donc qu'il sera difficile d'obtenir des chiffres exacts par catégorie pour les étudiants.
Une alternative pourrait donc être de simuler ces données, en se basant sur les **proportions pour les autres inactifs**
(qui comprennent donc les étudiants).

En cas de problème pour la récupération des données, nous avons toujours l'option de **simuler toutes les données**,
ce qui nous permettrait tout de même de proposer une visualisation. Cependant, l'objectif est bien sûr d'utiliser de
vraies données afin de rendre notre **visualisation la plus réaliste possible**.

# Travaux importants liés au projet
Nous avons consulté des visualisations qui utilisent des **données de dépenses personnelles**:

I. [Expenses Visualization App (expensor_personal)](https://github.com/villoro/expensor_personal)

Elle utilise des **données sur les finances personnelles** telles que
les dépenses, les revenus, les liquidités, les investissements...

Cette visualisation est réalisée principalement avec des **histogrammes, des heat maps et des courbes**,
est **bien structurée** dans l'ensemble mais **pas très explicite**.

Elle est **intéressante** dans le sens où elle révèle **les écarts existants entre dépenses - revenus - investissements**.

Elle pourrait donc nous inspirer en vue de répondre au mieux à notre problématique **d'optimisation pour John**.


II. [Finflow](https://github.com/Millais/Finflow)

Cette visualisation reprend **le même type de jeu de données** que la précédente.

Elle révèle assez bien les **proportions de dépenses** (dans quelles **catégories** les dépenses sont **les plus importantes**).

En sus, les visualisations sont aussi effectuées en **fonction des mois**, ce qui nous intéresse éventuellement puisque nous
pouvons ainsi **contrôler le type de dépenses** effectuées **par mois** toujours dans le but de répondre à notre problématique.

Nous restons par contre sur notre **faim concernant le type de visualisation utilisée** dans ce projet, qui peut être assez
**compliqué à comprendre**.


III. [Personal Expenditure Data Visualization](https://www.behance.net/gallery/66213325/Personal-Expenditure-Data-Visualization)

Ce projet propose plusieurs visualisations, représentant les **données personnelles d'un homme vivant en Inde.**

On peut distinguer différents types de visualisation tels que des **histogrammes** représentant le nombre de dépenses par catégorie, des **courbes** pour
estimer le solde du compte ou des **TreeMaps** des dépenses par catégorie.

Ce travail est intéressant pour notre projet car il nous propose différents types
de visualisation, et peut nous donner une idée de **ce qu'il est possible de représenter**.

Néanmoins, on peut reprocher d'avoir quelques **problèmes de visualisation**, comme des étiquettes sur l'axe horizontal
trop proches sur la figure "Bank Balance Chart", ou un **manque de contexte** pour certaines visualisations.



# Organisation
Nous avons choisi afin de pouvoir mieux communiquer la plateforme **Discord** qui nous
permet de tenir nos réunions aisément.
Nous avons de plus des créneaux dédiés au projet pendant les heures de cours.
Nos réunions sont fixées **hebdomadairement** (ou au moins toutes les 2 semaines) et en fonction de nos **différentes disponibilités**.
Nous n'avons donc pas planifié de réunions mais nous travaillons ensemble régulièrement
afin d'avancer **le plus efficacement possible** dans le projet.

N'ayant pas encore entamé la phase technique du projet, nous n'avons pas encore assigné de rôle à chacun.
Afin de mener à bien le projet, nous conviendrons au fil du projet d'une **répartition des tâches**,
en permettant si possible à chacun de **s'impliquer dans tous les domaines** (notamment
en D3 : comme nous ferons plusieurs visualisations, chacun d'entre nous pourra travailler sur
l'implémentation en D3).

# Scan des esquisses finales

## Premières esquisses (10/12/2021)
### Comparaison des dépenses de John avec la moyenne des étudiants (Version 1)
![esquisse 1](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/blob/main/conception/esquisses/bestof/esquisse_1.jpg)
### Comparaison des dépenses de John avec la moyenne des étudiants (Version 2)
![esquisse 2](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/blob/main/conception/esquisses/bestof/esquisse_2.jpg)
**Note** : Nous n'avons finalement pas implémenté cette 2e treemap car nous avons trouvé qu'elle n'apportait pas d'informations supplémentaires par rapport à la version 1.
### Evolution des dépense de John par rapport à la moyenne annuelle
![esquisse 3](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/blob/main/conception/esquisses/bestof/esquisse_3.jpg)