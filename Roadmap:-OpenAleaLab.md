This document describes the goals, vision and direction of the OpenAleaLab application.

## Release 1.0, October 15, 2015

Development focus for OpenAleaLab 1.0:

- Work on the client application for good user experience to non computer scientist.
- Define and implement main concepts: Project, Model, World, Viewer, Shell and interactive widgets.
- Work on software architecture to have simple yet extensible and modular system.
- Define project management strategy and a complete workflow (git, workflow, documentation edition and publication, simplified installation, website management, etc.).

### Project
- (H,1) Edit and create a project ([Issues](https://github.com/openalea/openalea/issues?labels=project&state=open))

### Configuration
- (H,1) Extensible configuration editable by users ([config issues](https://github.com/openalea/openalea/issues?labels=config&state=open)) 

### Models
- (H,1) Abstract models ([model issues](https://github.com/openalea/openalea/issues?labels=model&state=open)) 

### World
- World should be hierarchical instead of flat([World issues](https://github.com/openalea/openalea/issues?labels=world&state=open))
- Write spec that clearly define role of world and role of viewer's graph scene
- Write spec that define how object can be transformed to be viewable in viewers (_repr_*, to_shape3d, ...)

### Installation
- (H,1) Debian packages & pip installer ([install issues](https://github.com/openalea/openalea/issues?labels=installation&state=open)) 

### PySide
- Finish PySide migration for pure python packages ([Qt issues](https://github.com/openalea/openalea/issues?labels=qt&state=open))

### Visualea
 - Improve visualea integration in OpenAleaLab ([visualea issues](https://github.com/openalea/openalea/issues?labels=visualea&state=open), drag and drop, run/step, save, add package, ...)

### Git Migration
- (H,1) Finish git migration. Priority LPy, PlantGL (See Issue [#2](https://github.com/openalea/openalea/issues/2))