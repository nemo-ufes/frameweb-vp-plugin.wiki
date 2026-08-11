The FrameWeb Tools code generator is designed to be completely flexible and decoupled from specific languages or target frameworks. It utilizes the Apache FreeMarker template engine to parse the information modeled in Visual Paradigm and produce the final source code.

## Directory Structure

Each template set is organized inside its own directory containing:  

* `config.json`: The primary configuration manifest defining entry points, file extensions, and mappings between FrameWeb model elements and template files.

* **Modular Template Files** (`.ftl`): Modular Apache FreeMarker templates designed to handle specific UML/FrameWeb constructs (e.g., entity classes, DAOs, services, attributes, getters/setters, and associations).

Example directory layout:

templates \
└── template-set-name \
&nbsp;&nbsp;&nbsp;&nbsp;├── config.json \
&nbsp;&nbsp;&nbsp;&nbsp;├── EntityClassTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── MappedSuperClassTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── EmbeddableClassTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── DaoClassTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── DaoInterfaceTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── ServiceClassTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── ServiceInterfaceTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── ControllerClassTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── AttributeTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── AttributeGetterSetterTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── AssociationTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;├── AssociationGetterSetterTemplate.ftl \
&nbsp;&nbsp;&nbsp;&nbsp;└── ... \

## Configuration

The `config.json` file controls the entry points for the generator. It maps each FrameWeb model element type (e.g., Entity Class, DAO Interface) to its corresponding template file and file extensions (e.g., .java, .py).

Exemple config.JSON:

```json
{
  "name": "spring",
  "entity": { "template": "EntityClassTemplate.ftl", "extension": ".java" },
  "enumeration": { "template": "EnumerationClassTemplate.ftl", "extension": ".java" },
  "mappedSuperclass": { "template": "MappedSuperclassTemplate.ftl", "extension": ".java" },
  "transientClass": { "template": "PojoTemplate.ftl", "extension": ".java" },
  "embeddable": { "template": "EmbeddableClassTemplate.ftl", "extension": ".java" },
  "dao": { "template": "DaoClassTemplate.ftl", "extension": ".java" },
  "daoInterface": { "template": "DaoInterfaceTemplate.ftl", "extension": ".java" },
  "service": { "template": "ServiceClassTemplate.ftl", "extension": ".java" },
  "serviceInterface": { "template": "ServiceInterfaceTemplate.ftl", "extension": ".java" },
  "controller": { "template": "ControllerClassTemplate.ftl", "extension": ".java" }
}
```
