# Test cases pour TissueLab

### Préliminaire

Installer openalea + openalea_components + tissuelab + cellcomplex

## 1. Projet + Run

* Lancer l'application
> oalab -e tissue

* Charger le projet **mesh**
> File / Available projects / .../cellomplex
> 
> ou
> 
> File / Open Project / Add More Items / .../cellomplex

* Ouvrir le script **test\_sphere\_topomesh.py**

* Lancer le script avec le bouton **Run**
> <img src="https://github.com/openalea/openalea/blob/master/oalab/src/openalea/oalab/widget/resources/run.png?raw=true" width="50">

## 2. Widgets Mesh + Viewer (PolyData)

* Lancer l'application
> oalab -e tissue

* Ajouter l'applet **Topomesh Controls**
> Clic droit / Edit Layout / Clic droit / Add Tab
> 
> Choisir Topomesh Controls dans la liste déroulante
> 
> Clic droit / Lock layout

* (Redémarrer l'application?)

* Ouvrir le script **view\_property\_topomesh.py**

* Lancer le script avec le bouton **Run**
> <img src="https://github.com/openalea/openalea/blob/master/oalab/src/openalea/oalab/widget/resources/run.png?raw=true" width="50">

* Dans l'applet **World Controls**, modifier les valeurs des contrôles:
> Changer la colormap de *topomesh\_cells*
> 
> Changer l'alpha
> 
> Tester le slider *intensity_range*
> 
> Changer la propriété de *topomesh*
> 
> Sélectionner la tickbox *display edges*
> 
> Changer la *linewidth* de *topomesh\_edges*
> 
> Sélectionner la propriété *principal\_curvature\_tensor* sur les faces
> 
> Sélectionner la tickbox *display faces*

## 3. Drag&drop Projet + Viewer (Image)

* Lancer l'application
> oalab -e tissue

* Dans le projet, importer deux fichiers images (tif ou inr)
> data / Clic droit / Import data
> 
> Choisir deux images de mêmes dimensions

* Depuis le projet, ajouter les deux images successivement
> drag&drop de chaque fichier dans le viewer vtk

* Dans l'applet **World Controls**, modifier les valeurs des contrôles:
> Donner deux colormaps différentes
> 
> Ajuster les *intensity_range*
> 
> Changer le *display volume* en *display cut planes*

* Dans le viewer vtk passer en mode *blending*

* Sélectionner les deux images et cliquer sur *Blend images*
> 
> Désélectionner le *display volume* en *display cut planes* des images
> 
> Sélectionner le *display cot planes* du blending

* Modifier les colormaps des images et vérifier que les changements sont répercutés

## 4. Visualea + Viewer (PolyData)

