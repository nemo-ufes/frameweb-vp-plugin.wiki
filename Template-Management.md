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

## How Code Generation Works

Code generation is triggered from the plug-in's context menu inside Visual Paradigm. The user selects a template set and an output directory, then runs the generator.

### Generation Process

1. **Template set selection** — The user picks which template set to use (e.g., _spring_). This determines which `config.json` and `.ftl` files will drive the generation.

2. **Model traversal** — The generator walks through the elements of the FrameWeb model created in the editor (packages, classes, attributes, associations) and identifies their FrameWeb stereotypes (e.g., _persistent_, _dao_, _service-interface_).

3. **Entry point lookup** — For each recognized model element type, the generator looks up the corresponding entry in `config.json` to determine which `.ftl `template file should handle it and what file extension the output should have.

4. **Data extraction** — Utility classes extract the relevant information from each model element (class name, attributes, types, stereotypes, constraints, associations) and expose it to the template engine.

5. **Template rendering** — Apache FreeMarker processes the selected `.ftl`file, substituting the extracted model data into the template's directives (`${...}`, `<#list>`, `<#if>`, `<#include>`) to produce the final source code.

6. **File output** — The rendered result is written to the output directory, using the file extension defined in `config.json`, mirroring the package/folder structure of the model.

### Scope of Generation

Code generation currently supports the Entity, Persistence, and Application models (_entities_, _DAOs_, _services_, and _related interfaces_). Generation for the Navigation Model (pages and controllers) is still under development.

### Customization

Because generation is entirely template-driven, adapting the generator to a new framework or language doesn't require changing the plug-in's source code — it only requires creating a new template set (a `config.json` plus the corresponding `.ftl` files). This is what allows the same FrameWeb model to generate code for different technology stacks.

## Installation 

One of the core design goals of the FrameWeb Tools plugin is simplicity and extensibility. Expanding the code generation capabilities to support new frameworks, libraries, or target languages does not require altering the plugin’s source code or recompiling Java packages. Whether you want to support a new technology stack (such as Spring Boot, React, Vue, or NestJS) or share your team's custom coding guidelines with colleagues, adding a new template package is **plug-and-play**.

To share a template set with a colleague or student, simply send them a .zip file or copy the template folder. As detailed in the previous sections, a complete template package includes:

* `config.json`: The core manifest mapping FrameWeb model types to template files and output destinations.

* **Modular** `.ftl` **Files**: The Apache FreeMarker files defining how classes, attributes, methods, associations, getters, and setters are generated.

### How to install:

<p align="center"> 
<br><img width="485" height="276" alt="Captura de tela 2026-08-18 154934" src="https://github.com/user-attachments/assets/d016097f-3720-463e-9496-cd447850b9ba"/><br>
  <sub><b>Figure: 1 </b> Add template button location.</sub>
</p>
1. Click the "Add New Template" button, as shown in Figure 1.

<p align="center"> 
<br><img width="598" height="427" alt="Captura de tela 2026-08-18 155114" src="https://github.com/user-attachments/assets/e2ccf293-1e56-4be8-b583-ced740d64e03" /><br>
  <sub><b>Figure: 2 </b> Visual Paradigm folder selection screen. .</sub>
</p>

2. A Visual Paradigm directory selection window will appear, as illustrated in Figure 2. Locate your `.zip` file or template folder, and click **Open**.

<p align="center"> 
<br><img width="483" height="271" alt="Captura de tela 2026-08-18 155139" src="https://github.com/user-attachments/assets/5d509414-cd3f-47a7-aeca-360964f83c6f" /><br>
  <sub><b>Figure: 3 </b> Success message.</sub>
</p>

3. If the selected file was a directory or a `.zip` file, a success message will appear, as shown in Figure 3.

>[!WARNING]
It is important to emphasize that the plugin (at the time of writing) does not verify whether the files are correct or properly configured. If you encounter any issues, please carefully read the Templates section of this wiki to create a template that works properly.

<p align="center"> 
<br> <img width="485" height="273" alt="Captura de tela 2026-08-18 155201" src="https://github.com/user-attachments/assets/87b928b0-baf6-47c5-9d18-0197f93e2758" /><br>
  <sub><b>Figure: 4 </b> Updated template list.</sub>
</p>

4. If everything went well, when you open your template list, you will notice that your new template can now be selected, as illustrated in Figure 4.
