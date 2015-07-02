This document describes the goals, vision and direction of the OpenAleaLab application.

[Roadmap Christophe Godin](roadmap:cg)

#Tasks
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


