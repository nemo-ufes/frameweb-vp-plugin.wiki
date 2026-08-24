## Interface Overview
### FrameWeb Tools Code Generation Settings:

<p align="center">
  <img width="483" height="274" alt="image" src="https://github.com/user-attachments/assets/4e6412e2-efab-4303-b57e-cea8251268df" /><br>
  <sub><b>Figure 1: </b> Code Generation Window. </sub>
</p>

* **Template Selector Box:** 

This Select box contains all the templates installed in your plugin. The template that is selected will be used the moment the Generate Code button is pressed.

* **Import Button:** 

This button is used to install new templates. It opens a file chooser where you can select either a template ZIP file or a template folder. See the [[Template Management]] section for more information.
* **Output Text Field:** 

This text field is used to paste a specific directory path. It is also used to view the path where the code will be generated.
* **Output Selector Button:** 

This button complements the Output Text Field. It opens a directory chooser so you can choose where the folder containing the generated code will be created. 
* **Generate Code Button:** 

This button triggers the code generation engine. When pressed, the plugin takes the selected output path and template, generates the code, and immediately opens the directory where it was generated.

>[!NOTE]
>The generator already places everything inside a folder named after your project.

### Check FrameWeb Model: 

<p align="center">
  <img width="336" height="120" alt="image" src="https://github.com/user-attachments/assets/67ce7707-ef2d-4afe-9260-3f76f6464fcd" /><br>
  <sub><b>Figure 2: </b> Message W.I.P. </sub>
</p>

``Work in Progress``

### FrameWeb Tools Settings: ​
<p align="center">
  <img width="480" height="441" alt="image" src="https://github.com/user-attachments/assets/fd04f77b-88e6-47c6-9ab5-673c4f4c053a" /> <br>
  <sub><b>Figure 3: </b> Logging level config.</sub>
</p>


* **Logging Level:** 

This dropdown is used to adjust the Java logging level. The list contains: OFF, SEVERE, WARNING, INFO, CONFIG, FINE, FINER, FINEST, ALL. You can read more about it in the [official Java documentation](https://docs.oracle.com/en/java/javase/22/docs/api/java.logging/java/util/logging/Level.html).

<p align="center">
  <img width="485" height="472" alt="image" src="https://github.com/user-attachments/assets/9756760a-1ad6-40d8-a51a-51a0dcaa8993" /> <br>
  <sub><b>Figure 4: </b> Defaut settings config.</sub>
</p>

* **Defauts:** 

The Defaults tab configures fallback stereotypes and constraints applied during code generation whenever a FrameWeb model element in Visual Paradigm lacks explicit modeling annotations.

_**Class Configuration**_

* **Default class stereotype (`persistent`):** Applies a default stereotype to newly created entity classes when no specific FrameWeb stereotype (e.g., `<<mapped-superclass>>`, `<<embeddable>>`) is explicitly assigned.

_**Attributes Configuration**_

* Default stereotype (`persistent`): Sets the default stereotype for attributes inside persistent/mapped classes if left unspecified.

* Default nullable constraint (`not null`): Determines whether class attributes are treated as mandatory (`not null`) or optional (`null`) in the generated schema/entity mappings by default.

* Default precision constraint (`precision=timestamp`): Defines the fallback temporal precision for date and time fields when no specific constraint is assigned.

* Default ID generation constraint (`generation=auto`): Configures the default primary key strategy (e.g., `AUTO`, `IDENTITY`, `SEQUENCE`) applied to entity identifier attributes.

_**Associations Configuration**_

* Default generalization stereotype (`single-table`): Sets the default inheritance mapping strategy (e.g., `single-table`, `joined`, `table-per-class`) for domain class hierarchies.

* Default association end collection constraint (`collection=set`): Specifies the fallback Java collection type (`Set`, `List`, etc.) for multi-valued relationship ends.

* Default association end cascade constraint (`cascade=none`): Defines the default cascade behavior (`none`, `all`, `persist`, etc.) applied to entity associations when left unspecified in the diagram.

## FrameWeb Extensions Added
The plugin works by adding new stereotypes that restrict which stereotypes can be applied at the next level, making it easier to include the stereotypes and constraints defined by the FrameWeb language for classes, attributes, and associations. Each model (Entity, Persistence, and Application) had extensions added. Each package has its own color, just as some stereotypes also change color, and the model used as an example is the SIW Oldenburg used in the article [Souza (2020)](http://www.inf.ufes.br/~vitorsouza/archive/2020/wp-content/papercite-data/pdf/souza-celebratingfalbo20.pdf).

<p align="center">
  <img width="615" height="199" alt="Context Menu" src="https://github.com/user-attachments/assets/1ba8349e-0c68-4223-b067-13ca181c0d57" /><br>
  <sub><b>Figure 5: </b> Context menu for applying stereotypes to packages.</sub>
</p>

### Entity Model
The Entity Model allows you to design the domain and persistence layer of your application using FrameWeb conventions. The plugin automates this process by providing context menus to apply specific stereotypes and constraints to packages, classes, attributes, and associations.

1. Setting up the Entity Package: \
Every Entity Model must be contained within a designated package.
* **Action:** Right-click your domain package and apply the «Entity Package» stereotype.
* **Behavior:** Inside this package, any class or attribute without an explicit stereotype is automatically treated as persistent by default.
* **Exclusions:** If there are specific classes or attributes that should not be saved to the database, apply the «Transient» stereotype to them.

<p align="center">
  <img width="776" height="436" alt="Entity Model" src="https://github.com/user-attachments/assets/fe83aad7-d8f3-4688-bf5e-05c82804c50a" /><br>
  <sub><b>Figure 6: </b> Entity Model of the SIW Oldenburg example.</sub>
</p>

2. Applying Stereotypes: \
The plugin features customized context menus to quickly assign FrameWeb architectural meanings to your elements. You can apply stereotypes to Classes, Attributes, and Generalizations (inheritance lines).
* **How to use:** Right-click the desired element in Visual Paradigm and navigate to the plugin's stereotype menu.
>[!important]
>Stereotypes in the Entity Model are strictly disjoint. This means an element can only hold one stereotype at a time (e.g., a class cannot be both persistent and transient simultaneously).

<p align="center">
  <img width="487" height="200" alt="Class Stereotypes" src="https://github.com/user-attachments/assets/bb49f025-e496-49fd-86ad-3179534c143e" /><br>
  <sub><b>Figure 7: </b> Context menu for applying stereotypes to classes in the Entity Model.</sub>
</p>

<p align="center">
  <img width="425" height="168" alt="Attribute Stereotypes" src="https://github.com/user-attachments/assets/5e5c2a2a-a5a8-4065-aaec-60468b2a8249" /><br>
  <sub><b>Figure 8: </b> Context menu for applying stereotypes to attributes in the Entity Model.</sub>
</p>

<p align="center">
  <img width="526" height="133" alt="Generalization Stereotypes" src="https://github.com/user-attachments/assets/7b3cfd7a-c297-46b9-92cd-74049858e1c7" /><br>
  <sub><b>Figure 9: </b> Context menu for applying stereotypes to generalizations in the Entity Model.</sub>
</p>
