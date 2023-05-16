## Planning du projet
### Étapes principales et sous-étapes
1. **Comprendre la problématique**
* _Raisonnement_: Après avoir déterminé l'objectif de ce projet, notre première étape a été de réfléchir à la meilleure approche pour atteindre le travail demandé et à la logique à mettre en place pour y parvenir. Nous avons pris le temps d'analyser les exigences du projet et de concevoir une stratégie claire pour y répondre.
* _fonctionnement_: La façon dont les connexions entre les différents appareil vont être mis en place (pico, pcb, ...).
**Ressources**: 
* matériel: notes et schémas
* personnes: l'entièreté du groupe
* temps: 2h `13/02/2023`

2. **Établir un plan de travail**  
Afin d'assurer que le projet soit fini à temps, il était important pour nous de définir les étapes ainsi que un planning pour le projet.  
**Ressources**: 
* matériel: Agenda
* personnes: l'entièreté du groupe
* temps: 1h `15/02/2023`

3. Mise en place du schéma logique
Cette étape consiste à mettre en place le schéma logique préalablement conçu pour le projet. Pour réaliser cette tâche, nous avons utilisé le logiciel Eagle, qui nous a permis de créer un schéma détaillé. Ce schéma servira de base pour la création ultérieure du PCB, en veillant à ce que toutes les connexions et les composants nécessaires soient correctement représentés.
**Ressources**: 
* matériel: Eagle
* personnes: Julien, Maxime, Simon
* temps: 2 jours `fin février début mars`

4. Création du PCB
Après avoir correctement mis en place le schéma logique, nous avons utilisé Eagle pour concevoir le PCB qui sera ensuite imprimé. Cependant, cette étape a nécessité plusieurs modifications en raison d'optimisations nécessaires dans le schéma logique initial. Nous avons veillé à prendre en compte les dimensions, les contraintes d'espacement et les règles de routage spécifiques au projet pour assurer une disposition optimale des composants et une interconnexion fiable.
**Ressources**: 
* matériel: Eagle, impression
* personnes: Julien, Simon
* temps: 3 jours `début mars`

5. Connexion avec le Pico
* _Installation des requirements_: Lors d'un laboratoire, nous avons saisi l'opportunité d'utiliser le Raspberry Pi Pico et avons procédé à l'installation des outils nécessaires à notre projet, tels que MicroPython et Thonny.
* _Initialisation du code et réflexion_: Nous avons consacré du temps à réfléchir sur le code pour résoudre plusieurs problématiques et avons commencé à en implémenter les premières parties.
**Ressources**: 
* matériel: Eagle, impression
* personnes: Achille et Maxime pour l'implémentation du début du code
* temps: 1 jours `Semaine du 02/03/2023 au 12/03/2023`

6. mi-rpojet
Rendu du rapport mi-projet et fichier Eagle .brd  
**Ressources**: 
* matériel: Wiki, word
* personnes: Simon et review des autres membres du groupe
* temps: 1 jour `14/03/2023` et `15/03/2023`

7. Reçu du PCB
* _soudures _: Grâce à la réception du PCB et au laboratoire, nous avons pu procéder à la soudure des différents composants sur le PCB.
* _test de connexion_: connexion réussie
* _test du code_: Code mis en place non-fonctionnel   
**Ressources**: 
* matériel: fer a souder, Thonny et Raspberry pi pico
* personnes: Jonas pour toute la soudure et les tests par le groupe
* temps: 2-3 jours `03/05/2023`

8. Implémentation du fonctionnement correct de la connexion PCB-code  
**Ressources**: 
* matériel: Thonny et Raspberry pi pico
* personnes: Julien et Maxime
* temps: 3 jours `16/05/2023`

9. Connexion micro-python et interface graphique  
**Ressources**: 
* matériel: Thonny, IDE python
* personnes: Maxime
* temps: 4h `16/05/2023`

10. rapport final  
**Ressources**: 
* matériel: Github, Schémas, word
* personnes: Simon et review des autres membres du groupe
* temps: 1 jour `16/05/2023`

## Répartition des tâches
Notre groupe s'est organisé de manière à ce que tous les membres participent au projet, bien que certains aient contribué plus activement que d'autres. Nous avons réparti les tâches de manière équilibrée, en tenant compte des compétences et des disponibilités de chacun.

Nous avons entamé une réflexion collective sur le fonctionnement du projet, puis nous avons développé nos idées lors des séances pratiques en laboratoire, en nous familiarisant avec le Raspberry Pi Pico et son intégration avec un IDE.

Par la suite, nous avons travaillé à distance sur plusieurs semaines pour réaliser les plans sur Eagle. Chaque membre a été encouragé à apporter sa contribution en ajoutant des composants et en optimisant les connexions, dans la mesure de ses compétences et de ses capacités, afin d'assurer la qualité globale du schéma.

En ce qui concerne le code, certains membres du groupe ont pris en charge le développement du code principal et de l'interface graphique de manière indépendante. Nous avons mis en place un processus de revue par les pairs, où chaque membre a pu apporter son expertise et ses suggestions pour améliorer la qualité du code.

Bien que la participation ait pu varier entre les membres, nous avons valorisé les contributions de chacun et tiré parti de leurs compétences individuelles dans la mesure du possible. Notre collaboration active et notre organisation efficace nous ont permis de progresser dans le projet et de réaliser des avancées significatives.

## Problèmes rencontrés, solutions apportées

Le premier problème rencontré a été l'oubli du pont diviseur de tension pour la data provenant du capteur ultrasonique. Nous avons dû revoir le schéma sur Eagle afin de corriger cette omission avant de renvoyer le PCB pour l'impression. Par la suite, nous avons également identifié des problèmes avec certains composants, ce qui nous a obligés à remplacer le capteur ultrasonique et le décodeur 7 segments défectueux.
Ces découvertes ont nécessité des ajustements supplémentaires dans notre conception. 

En ce qui concerne le code micro-python, nous avons rencontré des difficultés dans la gestion des threads et la communication entre eux, ce qui nous a poussés à temporairement abandonner cette approche. Cependant, nous considérons la gestion des threads comme une amélioration future pour rendre le projet parfaitement fonctionnel.

Nous avons également identifié un problème de conversion binaire, mais nous avons pu le résoudre par la suite. Cette correction a permis d'afficher les bonnes valeurs en sortie.

Finalement, ce projet s'est avéré plus complexe que prévu initialement. Au départ, il semblait simple, mais au fur et à mesure de notre avancement, nous avons réalisé que nous étions confrontés à plusieurs problèmes. Les erreurs de conception et les composants défectueux ont entraîné une perte de temps considérable.

### Améliorations possibles
Nous avons identifié plusieurs améliorations potentielles pour ce projet. Tout d'abord, nous avons constaté que notre PCB n'était pas parfaitement conçu et comportait quelques erreurs. Par exemple, le placement du capteur ultrasonique et des afficheurs 7 segments est actuellement configuré pour mesurer la distance à l'arrière plutôt qu'à l'avant, ce qui nécessiterait une modification pour inverser le sens du capteur ultrasonique.

La prochaine étape que nous envisageons serait d'implémenter la gestion des threads dans notre programme. Cela améliorerait l'élégance et l'efficacité de notre code en permettant une exécution simultanée de différentes tâches.

Envisageant des perspectives plus avancées pour ce projet, nous pourrions envisager d'intégrer des fonctionnalités supplémentaires. Par exemple, une application plus avancée pourrait impliquer le calcul de la distance lors de l'interaction avec une gâchette imprimée en 3D. De plus, l'utilisation d'un capteur mesurant les distances en diagonale pourrait permettre une meilleure précision et une plus grande flexibilité dans les mesures.


## Conclusion
En conclusion, nous avons trouvé l'ensemble de ce projet très amusant. Cependant, nous reconnaissons que notre gestion du temps n'a pas été optimale par rapport à d'autres projets auxquels nous avons dû avancer simultanément. Nous avons également rencontré des difficultés avec MicroPython et estimons que la communication série serait plus efficace avec Arduino.
Nous sommes conscients des améliorations possibles mais n'avons pas eu l'occasion de le mettre en place du à notre gestion de temps.

## Conclusions personnelles
* MOERS Simon: Malgré les difficultées rencontrées, le projet m'a permis d'en apprendre sur les micro-controlleurs et la manière de les connecter avec différents composants. 
* DOUROV Maxime: Le projet était amusant et une expérience rafraîchissante dans l'océan infini des projets de programmation pure. Le fait de devoir tester et concevoir notre propre PCB a été enrichissant, dans le sens où, contrairement aux breadboards, il n'est pas possible de changer facilement la disposition des connexions. Cela s'est révélé être un problème dans notre cas.
* HOORENS Julien: J'aurais préféré utiliser autre chose que du micropython comme par ex de l'arduino mais le projet reste intéréssant dans son ensemble.
* CRUQUENAIRE Achille: J'avais pas mal d'attente pour ce projet car je n'ai pas d'expérience avec la programmation de micro-contrôleurs et la conception de PCB. Et ce fut une expérience plutôt enrichissante car micro-python demande une réflexion très différente comparé à la programmation en python "classique" vu que c'est plus bas niveau. De même la conception de PCB est très différents de la confection de circuits sur des breadboards étant donné qu'une fois que le PCB est imprimé, il n'est plus possible de faire de modifications du circuit. Au final ce fut un projet intéressant et original par rapport aux projets d'autres cours de programmation.
* GENDEBIEN Jonas: ce projet d'électronique digitale était quelque chose que j'anticipais beaucoup car cette matière est selon moi une des plus intéressantes. Souder et designer des PCB sont des compétences qui étaient complètement nouvelles pour moi. Pouvoir mettre en pratique ce que nous avons vu de manière plus théorique dans les autres cours d'électronique était très satisfaisant à mettre en place. Le fait de devoir aussi écrire du code avec la configuration physique en tête était intéressant et assez rafraîchissant dans une formation fort axé sur la programmation pure.


### Groupe 7

* MOERS Simon
* DOUROV Maxime
* HOORENS Julien
* CRUQUENAIRE Achille
* GENDEBIEN Jonas