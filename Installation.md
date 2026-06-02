## Requirements
1. JDK (11+): https://www.oracle.com/br/java/technologies/downloads/
2. Maven: https://maven.apache.org/download.cgi
3. Visual Paradigm: https://www.visual-paradigm.com/download/ 
\
or InteliJ(student): https://www.jetbrains.com/idea/download/?section=windows

**Only for Windows Users**:
- Git Bash: https://git-scm.com/downloads

## Automatic:
- **Windows**, open `Git Bash` ;
- **Linux / MacOS**, open `Terminal` and type:
```
bash <(curl -sL https://raw.githubusercontent.com/nemo-ufes/frameweb-vp-plugin/main/install.sh)
```

## Manual:
Open `pom.xml`, and:
- Edit: `<!-- APP_PATH -->` to the **PATH** of your Visual Paradigm's **Application Folder**.
- Edit: `<!-- PLUGIN_PATH -->` to the **PATH** of your Visual Paradigm's **Plugin Folder**.
```
    <visualparadigm.app.dir>
      <!-- APP_PATH -->
    </visualparadigm.app.dir>

    <visualparadigm.plugin.dir>
      <!-- PLUGIN_PATH -->
    </visualparadigm.plugin.dir>
```
After edittings, run: `mvn install`.

> Note: on a traditional installation, the Visual Paradigm's `APP_PATH` is `/Applications/Visual Paradigm.app/Contents/Resources/app/` on a MacOS and `C:\Program Files\Visual Paradigm CE 17.0` on a Windows system. The `PLUGIN_PATH` should be `~/.config/VisualParadigm/plugins/` on Linux, `~/Library/Application Support/VisualParadigm/plugins/` on MacOS and `~\AppData\Roaming\VisualParadigm\plugins\` on Windows (replace `~` with your user's folder). In case of doubt, run the `install.sh` script and check if it finds the paths for you.

