##​ Interface Overview 🖥️
### FrameWeb Tools Code Generation Settings: ⌨️
<img width="483" height="274" alt="image" src="https://github.com/user-attachments/assets/4e6412e2-efab-4303-b57e-cea8251268df" />

* **Template Selector Box:** \
This Select box contains all the templates installed in your plugin. The template that is selected will be used the moment the Generate Code button is pressed.
* **Import Button:** \
This button is used to install new templates. It opens a file chooser where you can select either a template ZIP file or a template folder. See the [[Template Management]] section for more information.
* **Output Text Field:** \
This text field is used to paste a specific directory path. It is also used to view the path where the code will be generated.
* **Output Selector Button:** \
This button complements the Output Text Field. It opens a directory chooser so you can choose where the folder containing the generated code will be created. 
* **Generate Code Button:** \
This button triggers the code generation engine. When pressed, the plugin takes the selected output path and template, generates the code, and immediately opens the directory where it was generated.

>[!NOTE]
>The generator already places everything inside a folder named after your project.

### Check FrameWeb Model: ✅​
<img width="336" height="120" alt="image" src="https://github.com/user-attachments/assets/67ce7707-ef2d-4afe-9260-3f76f6464fcd" />

``Work in Progress``

### FrameWeb Tools Settings: ⚙️​
<img width="480" height="441" alt="image" src="https://github.com/user-attachments/assets/fd04f77b-88e6-47c6-9ab5-673c4f4c053a" />

* **Logging Level:** \
This dropdown is used to adjust the Java logging level. The list contains: OFF, SEVERE, WARNING, INFO, CONFIG, FINE, FINER, FINEST, ALL. You can read more about it in the [official Java documentation](https://docs.oracle.com/en/java/javase/22/docs/api/java.logging/java/util/logging/Level.html).

<img width="485" height="472" alt="image" src="https://github.com/user-attachments/assets/9756760a-1ad6-40d8-a51a-51a0dcaa8993" />

>[TODO]
>procurar informação dessas configurações pra fazer a explicação de cada modificador.

## FrameWeb Extensions Added
The plugin works by adding new stereotypes that restrict which stereotypes can be applied at the next level, making it easier to include the stereotypes and constraints defined by the FrameWeb language for classes, attributes, and associations. Each model (Entity, Persistence, and Application) had extensions added.

### Entity Model



### ​Further Reading 📃
For a detailed practical application and historical context of these extensions, please refer to:
* [Autor do Artigo], "[Título do Artigo Aqui]".
