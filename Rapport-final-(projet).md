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
Afin d'assurer que le projet soit fini à temps, il était important pour nous de définir les étapes ainsi que un planning pour tout le projet.  
**Ressources**: 
* matériel: Agenda
* personnes: l'entièreté du groupe
* temps: 1h `15/02/2023`

3. Mise en place du schéma logique
Cette étapes consiste à mettre en place le schéma logique correctement pensé du projet. Nous avons utilisé Eagle pour cette étape, ce qui nous permettra d'ensuite créer le PCB à partir de ce schéma.  
**Ressources**: 
* matériel: Eagle
* personnes: Julien, Maxime, Simon
* temps: 2 jours `fin février début mars`

4. Création du PCB
Lorsque le schéma logique a été "correctement" implémenté, nous avons dans Eagle implémenté le PCB qui sera ensuite imprimé.
Cette étape a demandé beaucoup de changements notamment sur l'étape du schéma logique de Eagle qui n'était pas totalement optimal.  
**Ressources**: 
* matériel: Eagle, impression
* personnes: Julien, Simon
* temps: 3 jours `début mars`

5. Connexion avec le Pico
* _Installation des requirements_: Lors d'un labo, nous avons eu la possibilité d'utiliser le Raspberry Pi pico et en avons donc profité pour installer les outils nécessaire au projet tel que micro-python, Thonny...
* _Initialisation du code et réflexion_: Réflexion pour le code de plusieurs problématiques et début d'implémentation ce celui-ci  
**Ressources**: 
* matériel: Eagle, impression
* personnes: Achille et Maxime pour l'implémentation du code
* temps: 3 jours `Semaine du 02/03/2023 au 12/03/2023`

6. mi-rpojet
Rendu du rapport mi-projet et fichier Eagle .brd  
**Ressources**: 
* matériel: Wiki, word
* personnes: Simon et review des autres membres du groupe
* temps: 1 jour `14/03/2023` et `15/03/2023`

7. Reçu du PCB
* _soudures _: Le reçu du PCB et le labo nous ont permis la soudure des différents composants avec le PCB.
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

### Répartition des tâches
Notre groupe s'est réparti les tâches de façon à ce que tout le monde travaille ou participe un minimum au projet. Nous avons d'abord réfléchi tous ensemble au fonctionnement de celui-ci et ensuite avons développé notre idée lors des cours pratique au laboratoire en comprenant dans un premier temps le fonctionnement du Raspberry pi PICO et de sa connexion avec un IDE. Les plans sur Eagle ont ensuite été implémenté en distanciel sur plusieurs semaines. Le code (main et interface graphique) quant à lui a été mis en place indépendamment par certains membre du groupe, en utilisant les autres membres du groupe comme peer review.

### Problèmes rencontrés, solutions apportées

Le permier problème a été l'oubli du pont diviseur de tension pour la data venant du capteur ultra-son. Nous avions du donc retravailler le pcb sur Eagle afin de le renvoyer pour l'impression du pcb.
Un certain nombre de soucis avec les composants ont été découvert par la suite, nous avons du changer le capteur ultra-son et le décodeur 7 segment car ceux-ci étaient déffectueux.

En ce qui concerne le code micro-python, la gestion des thread et la communication inter-thread fût compliquée, c'est pourquoi nous avons temporairement abandonner l'idée de gérer les thread. Celle-ci serait une amélioration future pour que le projet soit parfaitement fonctionnel.
Nous avons découvert un problème de conversion binaire qui a été réglée ensuite, ce qui a permis d'afficher les bonnes valeures en sortie.

Finalement ce projet nous a posé pas mal de problèmes alors qu'a première vue il nous parraissait assez simple. Au fur et mesure que l'on avancait dans celui-ci, nous nous sommes aperçus que les erreurs et les composants ne fonctionnant pas nous ont fais perdre pas mal de temps.

### Améliorations possibles
Nous avons pensé a plusieurs améliorations possibles pour ce projet. 
Avant tout, notre pcb n'est pas parfaitement conçu, il comporte quelques erreurs qui necessitent un changement tel que le placement du capteur ultra-son/afficheurs 7 segments qui sont confectionnés de façon à mesurer la distance derrière et non devant comme le voudrait le projet, il faudrait donc modifier le sens du capteur ultra-son.
La prochaine étape serait la mise en place des thread pour l'élégance du programme. 
Une application plus avancée de ce projet serait le calcul de la distance lors de l'interaction avec une gachette imprimée en 3D ou même l'utilisation d'un sensor mesurant les distances en diagonale.


### Conclusion
En conclusion, nous avons trouvé l'ensemble de ce projet très amusant. Cependant, nous reconnaissons que notre gestion du temps n'a pas été optimale par rapport à d'autres projets auxquels nous avons dû avancer simultanément. Nous avons également rencontré des difficultés avec MicroPython et estimons que la communication série serait plus efficace avec Arduino.
Nous sommes conscients des améliorations possibles mais n'avons pas eu l'occasion de le mettre en place du à notre gestion de temps.

### Conclusions personnelles
* MOERS Simon: 
* DOUROV Maxime:
* HOORENS Julien:
* CRUQUENAIRE Achille:
* GENDEBIEN Jonas:

### Bibliographie

### Groupe 7

* MOERS Simon
* DOUROV Maxime
* HOORENS Julien
* CRUQUENAIRE Achille
* GENDEBIEN Jonas