In Quiver, configurable settings are added for most of the easily configurable settings. These can be changed through a GUI (added via [Sniffle's SettingsGUI plugin](https://github.com/DeflatedPickle/sniffle/tree/master/settingsgui)), which will be detailed here, or through more unintuitive text files ([part of Haruhi](https://github.com/DeflatedPickle/haruhi/blob/master/src/main/kotlin/com/deflatedpickle/haruhi/util/ConfigUtil.kt), used for the Settings GUI), explained in [[Settings Files]]

|:exclamation:|Currently, settings are applied when they are changed rather than making use of an "apply" button. This is subject to change|
|-|-|

|:exclamation:|Settings are loaded from the config files as part of [Quiver's start-up steps](https://github.com/DeflatedPickle/Quiver/blob/cee6d92ff88e692d96406bcbdc02bc3618f64624/launcher/src/main/kotlin/com/deflatedpickle/quiver/launcher/main.kt#L173-L182)|
|-|-|

|:exclamation:|Not all kinds of settings are supported. For those, the file will need to be edited. Extra setting widget's can be added via additional plugins|
|-|-|

# Opening the GUI
To open the settings file, one can go to `File` -> `Settings`, from the menu bar;

![settings](https://user-images.githubusercontent.com/24986480/122293346-d3730180-ceee-11eb-94e7-284af12a56d6.png)

This will open the following GUI;

![settings gui](https://user-images.githubusercontent.com/24986480/122294759-50eb4180-cef0-11eb-8b57-a8fb5aefaff9.png)

From here, we can select any plugin with a registered set of settings

# Folder Table

![folder table](https://user-images.githubusercontent.com/24986480/122294464-fb169980-ceef-11eb-8cf0-598a1134a67a.png)

The folder table only has one option. This controls whether or not the link button that appears on files with the same name but different extensions hides or removes itself when there is no linked files for the selected file

|Valid Link|![file link](https://user-images.githubusercontent.com/24986480/122300458-3cf70e00-cef7-11eb-8822-caed1d94738c.png)|
|-|-|
|`REMOVE`|![link remove](https://user-images.githubusercontent.com/24986480/122300713-995a2d80-cef7-11eb-8fa1-f61124f85110.png)|
|`DISABLE`|![link disable](https://user-images.githubusercontent.com/24986480/122301346-7a0fd000-cef8-11eb-8dca-ae895cbf1d79.png)|

# PackSquash Step

![packsquash](https://user-images.githubusercontent.com/24986480/122295366-028a7280-cef1-11eb-9cea-7fef9bd37c5e.png)

The PackSquash plugin allows the user to configure the executable used and location of said executable, meaning the user can specify a custom version of PackSquash instead of the one shipped with Quiver. The user can also target a different config to be used with PackSquash in case they do not want to edit the one shipped with Quiver

# Text Viewer

![text viewer](https://user-images.githubusercontent.com/24986480/122301704-f9050880-cef8-11eb-9ef2-9d7b5f72341a.png)

The text viewer plugin allows the user to define the theme used for the [editor](https://github.com/bobbylight/RSyntaxTextArea)

|:exclamation:|There is currently no way in which a theme, [other than the ones provided with RSyntaxTextArea](https://github.com/bobbylight/RSyntaxTextArea/tree/master/RSyntaxTextArea/src/main/resources/org/fife/ui/rsyntaxtextarea/themes), may be added|
|-|-|

# Zip Step

![zip step](https://user-images.githubusercontent.com/24986480/122328423-86f7e800-cf27-11eb-9aa8-a1b4b17f9798.png)

Mirrors [`ZipParameters`](https://github.com/srikanth-lingala/zip4j/blob/master/src/main/java/net/lingala/zip4j/model/ZipParameters.java) for the underlying call to Zip4J

## File Comment

# Swing Settings

![swing settings](https://user-images.githubusercontent.com/24986480/122328948-78f69700-cf28-11eb-9677-25216b69b64f.png)

This plugin allows for changing certain settings related to the [Swing](https://en.wikipedia.org/wiki/Swing_(Java)) toolkit, which Quiver uses

The theme will change the look and feel of Quiver. As well as the default Swing LaF's, many additional ones are added from 3rd party libraries. These are detailed [here](https://github.com/DeflatedPickle/sniffle/blob/bdbd809309a7a9ecbc44b21eb2b54473426c2478/swingsettings/src/main/kotlin/com/deflatedpickle/sniffle/swingsettings/SwingSettingsPlugin.kt#L155-L272), though more LaF's can be added via plugins depending on the [SwingSettings](https://github.com/DeflatedPickle/sniffle/tree/master/swingsettings) plugin. Every theme is different, make sure to test them all until you find one you like

|:exclamation:|After changing the theme, a relaunch of Quiver may be required|
|-|-|

The font section allows configuration of the font used, in case a user should want a different one, or to use a special font such as [OpenDyslexic](https://opendyslexic.org/). As well as the typeface, it also allows changing of the size and style

