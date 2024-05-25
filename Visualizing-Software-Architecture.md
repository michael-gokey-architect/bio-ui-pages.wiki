# The C4 model for Visualizing Software Architecture
**Context, Containers, Components, and Code**


[Visualizing Software Architectures](https://c4model.com/)

1. [System context diagram](https://c4model.com/#SystemContextDiagram) 
2. [Container diagram](https://c4model.com/#ContainerDiagram) 
3. [Component diagram](https://c4model.com/#ComponentDiagram) 
4. [Code diagram](https://c4model.com/#CodeDiagram)

1. System Context diagram
1. Container diagram
1. Component diagram
1. Code diagram

System Landscape diagram
Dynamic diagram
Deployment diagram

**Diagrams**
* Every diagram should have a title describing the diagram type and scope (e.g. "System Context diagram for My Software System").
* Every diagram should have a key/legend explaining the notation being used (e.g. shapes, colours, border styles, line types, arrow heads, etc).
* Acronyms and abbreviations (business/domain or technology) should be understandable by all audiences, or explained in the diagram key/legend.

**Elements**
* The type of every element should be explicitly specified (e.g. Person, Software System, Container or Component).
* Every element should have a short description, to provide an "at a glance" view of key responsibilities.
* Every container and component should have a technology explicitly specified.

**Relationships**
* Every line should represent a unidirectional relationship.
* Every line should be labeled, the label being consistent with the direction and intent of the relationship (e.g. dependency or data flow). Try to be as specific as possible with the label, ideally avoiding single words like, "Uses".
* Relationships between containers (typically these represent inter-process communication) should have a technology/protocol explicitly labeled.

