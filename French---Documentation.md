Plugin Crédits : Documentation Utilisateur
===

:::info
Cette documentation est située dans le répertoire ***docs*** du plugin

Date de	mise à jour de la documentation	: 21/03/2017

Version	applicable du plugin pour cette documentation : 1.0.4

Version	minimale de GLPi compatible : 9.1.2
:::

Ce plugin vous permet de déclarer et suivre (par entité) les consommations de différents coupons de crédits directement à partir du formulaire Ticket.
Les étapes de cette déclaration seront les suivantes: 

* Création des différents types de crédits (libellés GLPi) ;
* Création, dans un onglet des entités, du ou des crédits disponibles pour ces entités ;
* Déclaration/Modification/Suppression d'une consommation de crédit depuis le formulaire d'un ticket ;
* Consultation des crédits vendus / crédits restants / consommés depuis le formulaire d'un ticket ou depuis celui de l'entité.


# 1. Création des différents types de crédits (libellés GLPi)

Le plugin dispose d'un nouvel **intitulé**.

La création se fait dans **Configuration > Intitulés > Types de crédits**

Il suffit de créer les types dont on a besoin, comme par exemple:

![](https://i.imgur.com/386O2zM.png)

# 2 - Création des carnets dans les entités

Se rendre dans **Administration > Entités.**

Un nouvel onglet **Crédit** est disponible:

![](https://i.imgur.com/eqfVe62.png)

Celui permet de créer un type de crédit  et le nombre de coupons associé pour cette entité:

![](https://i.imgur.com/jkEM1yT.png)


* 1: Nom du type de crédit
* 2: Actif ou non actif
* 3: Type et Quantité 
* 4: Date de début / Date de fin

Il est possible de créer plusieurs types de crédits pour une seule entité.


# 3 - Côté Ticket
 
## 3.1 Visibilité des crédits actifs pour l'entité et des crédits utilisés pour ce ticket

![](https://i.imgur.com/QzzlhZJ.png)

Dans les tickets un nouvel onglet permet d'afficher:

* Le nombre de crédits déjà consommés pour cet incident
* Le ou les type(s) de crédit(s) disponible(s) pour l'entité dans laquelle l'incident a été déclaré
 
![](https://i.imgur.com/XvPT2k6.png)


## 3.2 Déclaration de consommation de coupons

La déclaration d'intervention sur un ticket se fait à travers le menu **Solution** disponible dans **Traitement du ticket**:

![](https://i.imgur.com/yyHZv4B.png)