# Roadmap Guillaume Baty
Goal: create a first prototype to demonstrates tissue capabilities (TissueLab)

## User test case: segmentation.
  - dataset: ??
    - image: ??
    - info/type: ??
    - credits: ??
  - algorithm pipeline:
    - algo1

## Tasks


### Installation
  - create ubuntu packages for openalea + labs + mars-alt
  - evaluate conda

### Visualea (full integration):
  - common visualea features: create package, node, reload packages, ...
  - drag and drop project => dataflow (data, model, world, ...)
  - intégration de l'exécution de dataflow: role de run ? init ? step ? animate ? choice of evaluator
  - imaging algorithm nodes
  - node to select plugin ex: image_filtering(combobox["gaussian_smoothing"], ...)
  - bug when saved

### Imaging
  - linear filters
  - segmentation algorithm
  -> wrapping + wralea

### 3D Viewer
  - bugfix: blending, bg_id, synchronization, when to reset attributes
  - finish VTK6 compat
  - bugfix: segmentation editor
  - new feature: info on selected cell like volume and id
  - reset view button (XY, XZ, ...)

### Project
  - [OK] bugfix: newfile, case project not saved (after new project)
  - manage ns, startup and libs correctly
  - [opt] save standalone script (just add world, project, ... imports)

### Editor
  - Python and dataflow only (+ generic ipython ?)
  - Preferences shared with all editor tabs (mainly zoom font in one => zoom in other)
  - Integrate builtin oalab in code completion (world, Model, ...)
  - PEP8 check desactivable (pref)

### Preferences
  - Rewrite totally preferences

### User-friendlyness
  - [OK] rewrite project selector
  - fix shortcuts
  - [OK] add toolbars to replace/extend contextual menu
  - [OK] shorter icon for contextual menu
  - world control: direct access to object visibility, del object
  - deactivate useless applets (world browser, ...)


  


