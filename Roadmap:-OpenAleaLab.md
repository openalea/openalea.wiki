This document describes the goals, vision and direction of the OpenAleaLab application.

## Release 1.0, October 15, 2015

Development focus for OpenAleaLab 1.0:

- Work on the client application for good user experience to non computer scientist.
- Define and implement main concepts: Project, Model, World, Viewer, Shell and interactive widgets.
- Work on software architecture to have simple yet extensible and modular system.
- Define project management strategy and a complete workflow (git, workflow, documentation edition and publication, simplified installation, website management, etc.).

### Architecture ([issues](https://github.com/openalea/openalea/issues?labels=architecture&state=open))
- spec for service: naming convention and how to call/reach its. Adapt all services to new spec
- spec for serializer and savers (see [#104](https://github.com/openalea/openalea/pull/104))

### Project ([issues](https://github.com/openalea/openalea/issues?labels=project&state=open))
- (H,1) Edit and create a project 

### Configuration ([issues](https://github.com/openalea/openalea/issues?labels=config&state=open)) 
- (H,1) Extensible configuration editable by users

### Models ([issues](https://github.com/openalea/openalea/issues?labels=model&state=open)) 
- (H,1) Abstract models 

### World ([issues](https://github.com/openalea/openalea/issues?labels=world&state=open))
- World should be hierarchical instead of flat
- Write spec that clearly define role of world and role of viewer's graph scene
- Write spec that define how object can be transformed to be viewable in viewers (_repr_*, to_shape3d, ...)

### Installation ([issues](https://github.com/openalea/openalea/issues?labels=installation&state=open)) 
- (H,1) Debian packages & pip installer 

### Qt / PyQt / PySide ([issues](https://github.com/openalea/openalea/issues?labels=qt&state=open))
- Finish PySide migration for pure python packages

### Visualea ([issues](https://github.com/openalea/openalea/issues?labels=visualea&state=open))
- Improve visualea integration in OpenAleaLab (drag and drop, run/step, save, add package, ...)

### Documentation
- Document all entry points with samples to explain how to create and register a plugin

### Git Migration
- (H,1) Finish git migration. Priority LPy, PlantGL (See Issue [#2](https://github.com/openalea/openalea/issues/2))

## Roadmap CG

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