Step-by-Step Guide
1. Generate the .po file:
If you haven't already, you need to generate the .pot file for your plugin. This file serves as a template for translations.  
You can use 'Local' to open the terminal and go to the plugin directory to run the following command:  
```
wp i18n make-pot . languages/sermon-filter-plugin.pot
```

2. Create the .po files:  
You can create .po files based on the .pot file using Poedit or any other translation tool.  
You can use WPML to translate each text by yourself, then export each language po file.  

3. Compile .po files to .mo files:
Use the wp i18n command to compile the .po files into .mo files.
e.g
```
wp i18n make-mo languages/sermon-filter-plugin-zh_TW.po
wp i18n make-mo languages/sermon-filter-plugin-zh_CN.po
```