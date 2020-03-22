## Cahier des charges

### MVP

* Une carte ("plateau de jeu") sur lequel se passe l'action (prototype)
* Deux factions symétriques
* Entités:
    * Batiments de production
    * Unités de production/récolte
    * Unités offensives
* IA des entités:
    * Pathfinding
    * Collision avoidance (gestion des obstacles mobiles dans le pathfinding)
    * Etats: Idle, moving, engaging, engaged, dead en fonction du contexte
    * Gestion de la ligne de vue et de la portée
* Mecanisme de selection des entités (simple et multiple)
* Gestion des ressources
* Brouillard de guère
* GUI (prototype)
    * Menu principale
    * Une interface utilisateur qui contient les éléments suivants:
        * Une mini carte
        * Affichage des ressources
        * Affichage de la population
        * Panneau de selection
        * Panneau des actions de la selection
        * Curseur intelligent dont la forme dépend du contexte

### Si le temps le permet

* IA qui joue l'adversaire
* Diversifications des cartes de jeu
* Génération procédurale de cartes
* Éléments de gameplay (technoogies, amélioration des unités, variété dans les unités)
* GUI moins prototype