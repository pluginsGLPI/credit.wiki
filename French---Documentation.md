French - Documentation
===

Ce plugin vous permet de déclarer (par entité) et suivre les consommations de différents carnets d'intervention (types au choix) directement depuis le formulaire d'un ticket.
Les étapes de cette déclaration seront les suivantes: 

* Création des différents types de carnets d'intervention (libellés GLPi) ;
* Création, dans un onglet des entités, du ou des carnets d'intervention disponibles pour ces entités ;
* Déclaration/Modification/Suppression d'une consommation depuis le formulaire d'un ticket ;
* Consultation des carnets vendus / interventions restantes / réalisées depuis le formulaire d'un ticket ou depuis celui de l'entité.


# 1. Création des différents types de carnets d'interventions (libellés GLPi)

Le plugin dispose d'un nouvel intitulé.

La création se fait dans Configuration > Intitulés > Types de carnets d'intervention

Il suffit de créer les types dont on a besoin, comme par exemple:

![](https://i.imgur.com/ZRHsHKj.png)

# 2 - Création des carnets dans les entités

Se rendre dans Administration > Entités.

Un nouvel onglet est disponible sur une entité :

![](https://i.imgur.com/iFU6Cbv.png)

Celui permet de créer un carnet d'intervention pour cette entité:

![](https://i.imgur.com/3zHOsTl.png)

* 1: Nom du carnet 
* 2: Actif ou non actif
* 3: Type et Quantité 
* 4: Date de début / Date de fin

Il est possible de créer plusieurs carnets pour une seule entité.


# 3 - Côté Ticket
 
## 3.1 Visibilité du/des carnet(s) actifs

![](https://i.imgur.com/vz7TXU5.png)


Dans les tickets un nouvel onglet permet d'afficher :

* Le nombre de tickets déjà consommés pour cet incident
* Le ou les carnets disponibles pour l'entité dans laquelle l'incident a été déclaré
 
![](https://i.imgur.com/YrQvRzp.png)


## 3.2 Déclaration de consommation

La déclaration d'intervention sur un ticket se fait à travers du menu **Solution** disponible dans **Traitement du ticket**:

![](https://i.imgur.com/TjDv42v.png)