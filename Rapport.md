## Objectifs du projet
### compétences
Ce cours vise à développer des compétences en gestion de projet et en travail d'équipe en élaborant une méthodologie de travail et planifier les activités en réalisant un projet permettant l’interfaçage du système informatique avec un environnement extérieur. Où encore d'analyser une situation donnée sous ses aspects techniques et proposer des solutions qui tiennent compte des contraintes.
Il permet aussi de développer nos compétences en électronique digitale en mettant en œuvre les connaissances théoriques acquises dans les cours d’électronique de première et de deuxième année. En outre le projet va permettre aux étudiants de toucher aux aspects de conception et de fabrication d’un produit électronique.
### aspect technique - consignes
Dans le cadre de ce projet, nous allons travailler avec le microcontrôleur Raspberry Pi PICO. Cette application sera un télémètre à ultrasons qui envoie au PICO la mesure d'une distance. La carte doit afficher la distance sur deux afficheurs 7 segments et signaler une alerte lorsque la distance dépasse (ou tombe en dessous d’) un seuil critique défini par l’utilisateur.
Nous devrons mettre en place une application qui affichera la distance mesurée et permettra de changer le seuil de déclenchement d’alerte..
Finalement, le but de ce projet est de réaliser une carte avec un PICO récupérant une entrée et définissant l’état de plusieurs
sorties digitales dont l’affichage de l’information d’alarme.
### composants
* μC: il s’agit donc du Raspberry Pi PICO. Sa programmation et l’échange de données avec l’application Python peut se faire via l’interface USB
* Sonde à ultrasons: il s’agit d’un HC-SR04.
* Affichage de la distance sur deux afficheurs 7-segments à cathodes communes
* Alerte: elle est signalée par une LED rouge qui clignote. Lorsqu’aucune alerte n’est en cours, une LED verte doit rester en permanence allumée
* Interface Python sur PC: elle doit afficher si une alerte est en cours ou pas. De plus, elle doit permettre d’envoyer au PICO la valeur de la distance au-delà (ou en dessous) de laquelle l’alerte est déclenchée. Elle communique avec le port USB du PICO
## Répartition du travail au sein du groupe
Notre groupe s'est réparti les tâches de façon à ce que tout le monde travaille ou participe un minimum au projet. Nous avons d'abord réfléchi tous ensemble au fonctionnement de celui-ci et ensuite avons développé notre idée lors des cours pratique au laboratoire en comprenant dans un premier temps le fonctionnement du Raspberry pi PICO et de sa connexion avec un IDE. Les plans sur Eagle ont ensuite été implémenté en distanciel sur plusieurs semaines. Le code (main et interface graphique) quant à lui a été mis en place indépendamment par certains membre du groupe, en utilisant les autres membres du groupe comme peer review.

## Raisonnement
En ce qui concerne notre raisonnement électronique, nous avons donc une led verte et une led rouges et donc une résistance par led avec un GND commun lié sur le raspberry pi PICO. Pour le sonomètre, le principe est similaire et les connexions sont dictées par sa datasheet. C'est pourquoi il n'y avait pas beaucoup de réflexion à faire pour celui-ci si ce n'est que nous avons besoin de deux pins pour le VCC et GND et deux pins de communication. Des complications sont ensuite arrivées quant à la réflexion par rapport aux afficheurs 7 segments. Il y avait plusieurs façons de les 
branchés: 
* soit directement au raspberry pi PICO, ce qui revenait a utiliser 14 pins + GND + le pin pour le cas d'une grandeur mesurée en mètre.
* soit utiliser des décodeurs 7 segments.

Nous avions donc opté pour la technique la plus logique pour nous étant d'utiliser des décodeurs 7 segments. Une autre réflexion arrive alors, nous devions faire le choix entre l'utilisation de:

* soit un afficheur par 7 segments
* soit un afficheur pour les deux 7 segments
Notre décision a été l'utilsation de un seul afficheur 7 segments afin d'utiliser le moins de ressources possibles. Pour cela, nous avons dû différencier les deux afficheurs, c'est pourquoi nous avons utiliser deux transistors qui vont bloquer l'accès au GND des afficheurs 7 segments de manière à sélectionner le bon afficheur.
Avec cette façon de procéder, on se retrouve finalement avec 4 pins pour les chiffres et un pin pour le point ainsi que 2 pins utilisés pour les transistors. Ce que nous fait économiser 2 ou 7 pins en fonction de la technique utilisée.


## État d'avancement général
Les plans .sch et .brd sont terminés et potentiellement correctes. Lors des cours pratique au laboratoire, nous avons eu la chance de tester les connexions et le code. Malheureusement, nous n'avons toujours pas réussi à faire fonctionner le code correctement. Pour cela nous avons dès a présent une piste que nous allons étudiée (ça serait au niveau de l'afficheur 7 segments - anode/cathode commune). 
Il reste également du travail au niveau de l'application pc qui manque cruellement d'ergonomie.

## État d'avancement de la programmation
Comme expliqué, le code n'est toujours pas fonctionnel. La structure du code est correcte mais le problème est encore à définir même si nous pensons qu'il s'agit d'un problème de la gestion des thread pas encore fonctionnelle. Les différentes fonctions semblent fonctionner indépendamment.

## Pistes envisagées
Notre attention va se porter tout d'abord sur le bon fonctionnement du code et la modification de l'afficheur 7 segments.

## Groupe 7
* MOERS Simon
* DOUROV Maxime
* HOORENS Julien
* CRUQUENAIRE Achille
* GENDEBIEN Jonas