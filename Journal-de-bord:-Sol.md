# Semaine du 16 mars

### Objectifs

* Amélioration du débug et des scénarios de tests
* Recherche de solution pour le problème de collisions des flèches (ignore collision global)


### Fait

* Rédaction d'une description de l'architecture
* Rédaction d'une description de l'IA des entités
* Rédaction d'une clarification concernant le projet YARTS (1 "A") fait sur Java l'an passé
* Liste des assets utilisés
* Amélioration du débug et des scénarios de tests

### Reste à faire

* Recherche de solution pour le problème de collisions des flèches (ignore collision global)

### Analyse du problème des flèches

Le problème vient du fait que `Physics.IgnoreCollision` prend deux `collider` et que`Physics.IgnoreLayerCollision` prends deux layers.

Une fleche (prefab appartenant au layer _Projectile_) tirée par une entité de l'équipe A (appartenant au layer _A_) devrait ignorer toutes les entités de l'équipe A et réagir aux collisions de l'équipe B (appartenant au layer _B_).

Comme les deux methodes sont globales, si au temps $t_1$ une entité de l'équipe A fait un call à `IgnoreLayerCollision` avec en argument _Projectile_ et _A_ et qu'au temps $t_2$ une entité de l'équipe B fait un call à `IgnoreLayerCollision` avec en argument _Projectile_ et _B_, toutes les flèches ignoreront toujours toutes les entités appartenant aux layers _A_ et _B_.



# Semaine du 23 mars

### Objectifs

* Recherche de solution pour le problème de collisions des flèches (ignore collision global)
* Mise en place du système de collection de ressources
* Refactor Entity Factory


### Fait

* Problème de collision des flèches résolu
* Refactor d'`EntityFactory` & création d'un prefab `EntityFactory` plus générique que le précédent
* Création d'une `Entity` "Worker" + logique d'attaque spécifique (fondamentalement, un ouvrier attaque un minerai ou un arbre)
* Création d'un préfab + `Entity` "GoldPatch"
* Mise en place des bases du système de récolte de ressources

### Reste à faire

* Génériser le système de récolte de ressources
* Trouver un moyen plus élégant de gérer l'absence de certain components lors des actions


### Bases du système de récolte de ressources

![](https://i.imgur.com/ez0NVYS.png)

Situation initiale

![](https://i.imgur.com/UJQaOaV.png)

Après selection des ouvriers et clique droit sur le carré de minerai


# Semaine du 30 mars

### Objectifs

* Finition du système de récolte de ressources
* Diversification des ressources (or et bois)
* Système de construction de bâtiments