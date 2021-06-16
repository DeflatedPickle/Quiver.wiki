In Quiver, configurable settings are added for most of the easily configurable settings. These can be changed through a GUI (added via [Sniffle's SettingsGUI plugin](https://github.com/DeflatedPickle/sniffle/tree/master/settingsgui)), which will be detailed here, or through more unintuitive text files ([part of Haruhi](https://github.com/DeflatedPickle/haruhi/blob/master/src/main/kotlin/com/deflatedpickle/haruhi/util/ConfigUtil.kt), used for the Settings GUI), explained in [[Settings Files]]

# Setting the Settings on the Right Track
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

# PackSquash

![packsquash](https://user-images.githubusercontent.com/24986480/122295366-028a7280-cef1-11eb-9cea-7fef9bd37c5e.png)

The PackSquash plugin allows the user to configure the executable used and location of said executable, meaning the user can specify a custom version of PackSquash instead of the one shipped with Quiver. The user can also target a different config to be used with PackSquash in case they do not want to edit the one shipped with Quiver

# Text Viewer

![text viewer](https://user-images.githubusercontent.com/24986480/122301704-f9050880-cef8-11eb-9ef2-9d7b5f72341a.png)

The text viewer plugin allows the user to define the theme used for the [editor](https://github.com/bobbylight/RSyntaxTextArea)

|:exclamation:|There is currently no way in which a theme, [other than the ones provided with RSyntaxTextArea](https://github.com/bobbylight/RSyntaxTextArea/tree/master/RSyntaxTextArea/src/main/resources/org/fife/ui/rsyntaxtextarea/themes), may be added|
|-|-|