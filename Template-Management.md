The FrameWeb Tools code generator is designed to be completely flexible and decoupled from specific languages or target frameworks. It utilizes the Apache FreeMarker template engine to parse the information modeled in Visual Paradigm and produce the final source code.

## Directory Structure

Each template set is organized inside its own directory containing:  

* `config.json`: The primary configuration manifest defining entry points, file extensions, and mappings between FrameWeb model elements and template files.

* **Modular Template Files** (`.ftl`): Modular Apache FreeMarker templates designed to handle specific UML/FrameWeb constructs (e.g., entity classes, DAOs, services, attributes, getters/setters, and associations).

Example directory layout:

```
templates 
└── <template-set-name> 
  ├── config.json 
  ├── EntityClassTemplate.ftl 
  ├── MappedSuperClassTemplate.ftl 
  ├── EmbeddableClassTemplate.ftl 
  ├── DaoClassTemplate.ftl 
  ├── DaoInterfaceTemplate.ftl 
  ├── ServiceClassTemplate.ftl 
  ├── ServiceInterfaceTemplate.ftl 
  ├── ControllerClassTemplate.ftl 
  ├── AttributeTemplate.ftl 
  ├── AttributeGetterSetterTemplate.ftl 
  ├── AssociationTemplate.ftl 
  ├── AssociationGetterSetterTemplate.ftl 
  └── ... 
```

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

## Template Syntax Example

FreeMarker templates combine static code (the boilerplate that stays the same for every generated class) with dynamic directives that pull data from the FrameWeb model — such as class names, attributes, types, and associations.

Below is a simplified, illustrative example of how an EntityClassTemplate.ftl could be structured to generate a JPA entity class:

```ftl
package ${package};

import javax.persistence.*;

@Entity
public class ${className} {

<#list attributes as attribute>
    @Column(name = "${attribute.columnName}"<#if attribute.notNull>, nullable = false</#if>)
    private ${attribute.type} ${attribute.name};

</#list>
<#list attributes as attribute>
<#include "AttributeGetterSetterTemplate.ftl">
</#list>
}
```

Key FreeMarker constructs used here:

* `${...}` — interpolates a value from the model (e.g., `${className}`, `${attribute.type}`).
* `<#list ... as ...>...</#list>` — iterates over collections extracted from the model, such as the class's attributes or associations.
* `<#if ...>...</#if>` — conditionally includes code based on model properties (e.g., only adding `nullable = false` when the attribute has a `not null` constraint).
* `<#include "file.ftl">` — inserts the contents of another template file at that point, which is how modular templates (like the getter/setter templates listed in the directory structure) get composed into a full class.

This modular approach means each .ftl file can focus on a single concern (attributes, getters/setters, associations, etc.), and the entry-point template (like EntityClassTemplate.ftl) assembles them together.

This modular approach means each .ftl file can focus on a single concern (attributes, getters/setters, associations, etc.), and the entry-point template (like EntityClassTemplate.ftl) assembles them together.

``` java
package br.ufes.example.domain;

import javax.persistence.*;

@Entity
public class Book {

    @Column(name = "TITLE", nullable = false)
    private String title;

    @Column(name = "ISBN")
    private String isbn;

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getIsbn() {
        return isbn;
    }

    public void setIsbn(String isbn) {
        this.isbn = isbn;
    }
}
```
>[!Warning]: This output is illustrative — the exact structure depends on the actual .ftl files used in a given template set and corresponding UML Model.