# 16/11/21 - 22/11/21 [début du projet]
## Tâches réalisées
* **Constitution de l'équipe** (par affinité et en essayant de ne prendre que des personnes du master IA et de Polytech afin de limiter les conflits d'emploi du temps) : _en cours_
* **Brainstorming** pour **choisir la thématique principale du projet** : _à distance_
  * dépenses quotidiennes, hebdomaires, etc (courses, café à la fac, ...) 
  * utilisation du téléphone
  * paris sportifs
  * covid-19

=> Choix du thème des **dépenses quotidiennes, hebdomaires, etc**
* **Rassemblement de la liste des tâches à effectuer** : _à distance_
* **Analyse individuelle d'une visualisation différente** répondant au thème choisi (dépenses d'une personne) : description et encodage des données, interactions et critique de la représentation : _à distance_
* **Brainstorming collectif sur le choix des données** : _à distance_
  * quelles données prendre ? _données bancaires d'un membre de l'équipe (anonyme)_
  * sur quelle période de temps ? _3 années civiles_
  * quels attributs sélectionner ? _catégorie, date, montant, mode de paiement_
  * comment les récupérer ? _via l'application pour téléphone correspondant à la banque du membre en question (fichier csv avec catégorisation automatique (loyer, courses, ...) des différentes opérations)_ 
* **Brainstorming collectif sur le thème choisi** afin d'isoler des questions auxquelles on souhaiterait répondre à travers notre visualisation (partie réalisée avant l'activité des "How might we..." qu'on ne savait pas que l'on ferait plus tard) : _à distance_
  * À quelle période de l’année John fait-il le plus / le moins de dépenses ?
  * Quel place dans le budget de John les dépenses obligatoires (loyer, nourriture, abonnement téléphone, …) occupent-elles ? Quelles sont les plus grandes dépenses de John (catégories et proportions à l'intérieur de chaque sous-catégorie) ? 
  * Quel est le moyen de paiement le plus utilisé par John ?
  * John dépense-t-il plus que ses “revenus” ?
  * John fait-il plus d’achats en ligne ou en magasin ?
  * Quel jour de la semaine John dépense-t-il le plus ?
  * Quelle est l'évolution du solde du compte bancaire de John ?
* **Remplissage du [document de suivi](https://docs.google.com/spreadsheets/d/1kfIWcXo1O66NmMiAG46p2PEDRUoMo3EK9N1BI2Tdjco)** : numéro du groupe, description du sujet, jeu de données, questions auxquelles on souhaiterait répondre, nombre d'étudiants : _à distance_

## Difficultés rencontrées
* Difficultés à **télécharger les données bancaires** : l'opération échouait sans raison => test ultérieur sur un autre téléphone
* **Toutes les données ne sont pas catégorisées automatiquement** : il faut parfois sélectionner nous-mêmes une catégorie

# 23/11/21 - 01/12/21 [phase de découverte du projet]
## Tâches réalisées
* **Brainstorming individuel afin de produire 5 questions commençant par « Comment pourrait-on... »** pour nous aider à préciser le sujet choisi (les dépenses personnelles quotidiennes, hebdomadaires, etc) : _en cours_ (15 minutes)
* **Début de la phase de mise en commun** des questions : _en cours_

## Difficultés rencontrées
* **Séance un peu courte** pour faire tout ce qui était prévu par le prof : on devra continuer à un autre moment

# 02/12/21 - 09/12/21

N/A

# 10/12/21 - 13/12/21 [phases de découverte et de définition du projet]
## Tâches réalisées
* **Rassemblement de la liste des tâches à effectuer** : _à distance_
* **Fin de la mise en commun des questions en « Comment pourrait-on... »** et **regroupement des questions similaires**, puis **vote** (5 minutes) afin d'élire la meilleure question sur laquelle on se concentrera par la suite : _à distance_
  * Les différentes périodes de l’année (Noël, etc) ont-elles un impact sur les dépenses de John ?
  * Quelles sont les dépenses principales de John (toutes catégories confondues) ?
  * Dans quelle catégorie John dépense-t-il le plus ?
  * Dans quelle catégorie John dépense-t-il plus que la **moyenne** (croisement avec des données nationales) ?
  * Quelles dépenses sont régulières ? lesquelles varient beaucoup (impact d’un déménagement) ?
  * Y a-t-il plus de dépenses obligatoires (loyer, etc) ou non-obligatoires (loisirs, etc) ?
  * À partir de tout ça, peut-on déduire des optimisations pour John, afin de l'aider à mieux contrôler ses dépenses ?
  * Comment le solde du compte de John évolue-t-il au cours de l'année ?
  * Quelle est l'évolution des dépenses de John au fil du temps ?
  * Quel jour de la semaine John dépense-t-il le plus ?
  * Quels moyens de paiement John utilise-t-il le plus ?
  * John dépense-t-il plus que ses revenus ?
  * Quelles sont les périodes de l'année pendant lesquelles John est dans le rouge ?
  * Quelle est l'évolution du nombre d'achats par mois ?
  * John fait-il plus d'achats en ligne ou en magasin ?

=> Question sélectionnée : **Dans quelle catégorie John dépense-t-il plus que la moyenne (croisement avec des données nationales) ?**
* **[Esquisses de plusieurs visualisations](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/tree/main/conception/esquisses)** pour répondre à cette problématique : _à distance_ (20 minutes)
* **Esquisse des données** : _à distance_ (15 minutes)
  * Quelles données avez-vous ? _On a les données bancaires de John sur 3 ans (1er janvier 2019 - décembre 2021) sous forme de fichier csv avec comme attributs : libellé (nom de l’opération), date, montant (€), catégorie, mode de paiement._
  * Quelles données souhaiteriez-vous ? _On souhaiterait avoir les données nationales (données d’enquêtes récentes sur les dépenses des étudiants / de l’ensemble des Français) moyennées sur 1 an (1 mois idéalement) par catégorie de dépenses_.
  * Quelles données pouvez-vous créer / simuler ? _Si besoin, on peut simuler les données nationales : il suffit de générer des moyennes de dépenses par mois et par catégorie. De même, c’est un peu plus compliqué, mais on pourrait simuler les données personnelles de John._
* **Vote** pour choisir la meilleure esquisse parmi les [esquisses précédentes](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/tree/main/conception/esquisses) : _à distance_  
![](https://raw.githubusercontent.com/John-Spendings-Viz/John-Spendings-Viz.github.io/main/conception/esquisses/aurelien/esquisse4.png)
![](https://raw.githubusercontent.com/John-Spendings-Viz/John-Spendings-Viz.github.io/main/conception/esquisses/aurelien/esquisse2.png)  
Nous avons choisi de fusionner ces 2 esquisses, comme nous le verrons un peu plus bas.  
Ces 2 visualisations nous ont permis d'isoler la **problématique suivante** : *Comment optimiser les dépenses de John ?*

Nous avions aussi hésité à prendre l'esquisse suivante. Cependant, nous avons trouvé que le treemap était plus parlant.
<img src="https://raw.githubusercontent.com/John-Spendings-Viz/John-Spendings-Viz.github.io/main/conception/esquisses/yann/esquisses_Yann%20(4).jpg" width="50%" />
* **[Crazy 8s](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/tree/main/conception/crazy8s)** : Brainstorming individuel (20 minutes) afin de créer au maximum 8 variantes différentes, dessinées sur 2 feuilles A4 pliées en 4, des 2 visualisations précédentes, puis vote des 2 meilleures idées et mise au propre (voir ci-après) : _à distance_<br /><br />
**Comparaison des dépenses de John avec la moyenne des étudiants (Version 1)**<br />
<img src="https://raw.githubusercontent.com/John-Spendings-Viz/John-Spendings-Viz.github.io/main/conception/esquisses/bestof/esquisse_1.jpg" width="50%" /><br /><br />
**Comparaison des dépenses de John avec la moyenne des étudiants (Version 2)**<br />
<img src="https://raw.githubusercontent.com/John-Spendings-Viz/John-Spendings-Viz.github.io/main/conception/esquisses/bestof/esquisse_2.jpg" width="50%" /><br /><br />
Voici le graphique qui apparaît quand on clique sur une catégorie du treemap (voir esquisses ci-dessus) :<br />
**Evolution des dépenses de John par rapport à la moyenne annuelle**<br />
<img src="https://raw.githubusercontent.com/John-Spendings-Viz/John-Spendings-Viz.github.io/main/conception/esquisses/bestof/esquisse_3.jpg" width="50%" /><br />

* **Création d'une organisation GitHub** afin d'avoir une URL GitHub Pages plus « jolie » : _à distance_
* **Création du dépôt GitHub** pour héberger le [wiki](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/wiki), le travail réalisé en commun et les GitHub Pages, puis création d'une première page « [index.html](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/blob/main/index.html) » afin d'avoir un avertissement de « work in progress » : _à distance_
* **Rassemblement des différentes esquisses** dans un dossier « [conception](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/tree/main/conception) » du dépôt GitHub : _à distance_
* **Rédaction du carnet de suivi** (journal de bord que vous lisez actuellement) avec le travail effectué jusqu'à présent : _à distance_
* **Rédaction du [document de cadrage](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/wiki/Document-de-cadrage)** (document qui définit le cadre du projet), puis envoi d'un e-mail au prof pour dire que la rédaction du document de cadrage est terminée (car on était en retard de quelques jours) : _à distance_
* **Rédaction de la [peer-review](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/wiki/Peer-review-du-groupe-7-(consommation-des-donn%C3%A9es-mobiles)) du groupe 7** (consommation des données mobiles) : _à distance_
* **Remplissage du [document de suivi](https://docs.google.com/spreadsheets/d/1kfIWcXo1O66NmMiAG46p2PEDRUoMo3EK9N1BI2Tdjco)** : liens du dépôt GitHub du projet, du site GitHub Pages, du document de cadrage, de la peer-review du groupe 7 : _à distance_

## Difficultés rencontrées
* **Le projet demande beaucoup d'investissement personnel**, ce qui est compliqué avec les projets des autres matières.
* **Difficulté à trouver des créneaux communs** pour faire les tâches qui doivent mobiliser toute l'équipe (les crazy 8s, etc) ou les réunions de groupe

# 14/12/21 - 21/12/21
## Tâches réalisées
* **Analyse de la [peer-review](https://github.com/Chaimaa3o9a/DataViz/wiki/Peer-review_grp7) _en présentiel_**  
  * Les visualisations proposées sont intéressantes, mais il s'agit d'application de gestion des finances, ce qui s'éloigne un peu de notre sujet. Cependant, cela sera utile pour nous inspirer ou comme exemple.
  * Ils proposent de comparer les dépenses selon les mois. C'est intéressant mais nous sommes limités par les données nationales que nous possédons. 
  * Ils proposent de visualiser toutes les catégories sur un même graphe. Il serait en effet intéressant, dans l’histogramme, d'empiler les données pour chaque catégorie au lieu d'avoir une seule barre qui mélange toutes les données.
  * Ils proposent de remplacer la visualisation 3 par un graphe en courbes. Notre inquiétude initial était que nous avions un nombre limité de points (un par mois). Mais sur 3 ans, c'est à dire 36 points, un graphe en secteurs (un secteur par catégorie) serait possible.
* Discussion pour l'organisation pendant les vacances
* Discussion des visualisations finales à faire
* Exportation des données de John (Difficultés lors de l'exportation des données : ce sont finalement les données de l'année 2021 qui ont pu être récupérées)
* Elaboration du script de transformation (nettoyage) des données

## Difficultés rencontrées
* L'application mobile de la banque de John permet de catégoriser automatiquement les données. Cependant, elle ne permet d'exporter les données qu'à partir d'août 2021. Il faut donc récupérer les données depuis le site Internet de la banque.

# 23/12/21 : Début de la phase d'écriture du code
## Tâches réalisées
* Nous avons trouvé un exemple de code pour faire une treemap avec D3.JS, ce qui nous facilitera le travail.

## Difficultés rencontrées
L'exemple de treemap est basé sur une ancienne version de D3.JS. Or, de nombreuses fonctions ont changé depuis. Il a donc fallu le réécrire en partie.

# 27/12/21 - 28/12/21
## Tâches réalisées
* **Réorganisation du projet**
  * Nous avons réorganisé le projet afin de pouvoir avoir un projet mieux structuré. Les données ont été mises dans un dossier "data", le fichier css dans un dossier "css". Nos esquisses finales et nos crazy 8 ont été - quant à elles - mises dans un dossier "conception". Suivant le même processus, nos fichiers javascript, le script de transformation des données ainsi que les images que nous utilisons pour la page d'accueil des visualisations sont respectivement dans des dossiers "js", "scripts" et "img". 
  * Nous travaillions initialement avec plusieurs branches que nous avons par la suite supprimées, pour n'en garder qu'une seule sur laquelle tout le monde travaillera pour éviter de mettre le projet à jour sur plusieurs branches continuellement (notamment car toutes les données n'ont pas encore été scrapées depuis le site de la banque).

# 29/12/21 - 30/12/2021
## Tâches réalisées
* **Premiers aperçus de la treemap**
![](https://github.com/John-Spendings-Viz/John-Spendings-Viz.github.io/raw/main/conception/treemapv1.png)
# 05/01/22
## Tâches réalisées
* Récupération de la dernière partie des données (celles de 2020)
* Modification de l'aperçu de la treemap

## Difficultés rencontrées
* Nous avons eu beaucoup de mal à récupérer les données de 2020 car il a fallu scrapper les données depuis les relevés bancaires au format pdf puis ensuite rassembler les données dans un même csv.  
Le scraping n'était pas parfait et certaines colonnes étaient en trop.

# 06/01/22 - 07/01/22
## Tâches réalisées
* Discussion avec l'encadrant sur les modèles des visualisations et l'avancée globale du projet
* Discussion sur l'échelle de couleurs utilisée pour les visualisations.
* Modification de la treemap notamment en testant plusieurs couleurs.
* Nous avons commencé à créer le site Internet pour afficher les visualisations. Nous avons décidé de ne pas utiliser de librairie autre que D3.JS afin que cela soit davantage formateur.

# 09/01/22 - 11/02/22
## Tâches réalisées
* Premiers aperçus de l'histogramme
* Modification du rendu de l'histogramme
* Rendu intermédiaire et final de la page d'accueil

## Difficultés rencontrées
* Certains membres du groupe ne sont pas à l'aise avec le JavaScript, ce qui fait que la conception de l'histogramme a pris du temps.

# 12/01/22
## Tâches réalisées
* Nous sommes passés à la soutenance du projet pendant 10 min (6 min de présentation et 4 min de questions-réponses).
* Après la soutenance, nous avons passé en revue les améliorations à apporter au niveau des visualisations et de la page d'accueil (entre autre la "responsivité" du site, le footer, le redimensionnement des légendes de l'histogramme,le refactoring du projet, la modification de la hauteur de l'histogramme, l'élaboration d'un README.md, l'amélioration du style des visualisations).

# 13/01/22 - 21/01/22
## Tâches réalisées
* Implémentation des différentes améliorations indiquées
* Choix du meilleur rendu de la page d'accueil
* Finalisation du site
* Finalisation du cahier de suivi
* Création de miniatures pour le projet
* Création du README à la racine du projet
* Pull request sur le site d'A. TABARD afin d'ajouter notre site dans la gallerie des projets
* Rendu final du projet et relectures
