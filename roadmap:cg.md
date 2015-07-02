# Roadmap CG
Legend

* '***' blocking
* '**'  urgent but non blocking
* '*'   important
* 'no star' todo whenever there is time

Gestion de fichiers et barre d'outil
  - [ ] * new file ne marche pas comme on s’y attend (en particulier new file dans le menu ne fait rien). Les types de        fichiers classiques ne sont pas proposés
  - [ ] * barres d’outils à redesigner (séparer en particulier les catégories de boutons)
  - [ ] ** Quand on importe un fichier dans model le fichier initial est dupliqué dans les onglets

Editeur de texte
  - [X] ** matching parenthèses
  - [X] ** complétion auto

Execution des modèles
  - [ ] *** Definition de fonction dans un model python (ne marche pas ?)

Figures matplotlib
  - [ ] *** Numéros des figures matplotlib dans les applets: faire un contrôle plus robuste
  - [ ] * Copier une image matplotlib par ctrl-C
  - [ ] *** Difficulté de manipulation de Figures à l’aide des widgets matplotlib (certaines figures peuvent avoir le  meme numéro, etc.)
  - [ ] enlever le debug “pylab.plot” dans imprimer à chaque impression dans le shell

Explorateur de projet
  - [ ] ** Il faudrait que l’explorateur à gauche soit vraiment un explorateur et que les fichiers soient activés en 1 clic (et non deux)
  - [ ] icone de import data pas adaptée

Démarrage
  - [ ] ** Au démarrage d’un projet, il faut télécharger les fichiers qui étaient ouverts la fois d’avant. Par défaut il faudrait avoir la notion de fichier main (correspondant au run sur le projet) qui devrait être chargé
  - [ ] * Enlever le “fichier" sur les types de modèles qui est ouvert par défaut et qui permet de choisir un type de modèle
  - [ ] ** Erreurs ds le log au launch de OALab à supprimer

Preferences
  - [ ] ** Project manager y est deux fois. Le premier est buggué (on ne voit pas les noms de fichier en entier)