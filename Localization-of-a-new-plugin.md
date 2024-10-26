Step-by-Step Guide
1. Generate the .pot file:  
POT stands for **Portable Object Template**.  
If you haven't already, you need to generate the .pot file for your plugin. This file serves as a template for translations.  
You can use 'Local' to open the terminal and go to the plugin directory to run the following command:  
```
wp i18n make-pot . languages/sermon-filter-plugin.pot
```

2. Create the .po files:  
PO stand for **Portable Object**.  
You can create .po files based on the .pot file using Poedit or any other translation tool.  
You can use WPML to translate each text by yourself, then export each language po file.  
The name of the po file need to follow the language domain name and the locale
e.g 
```
sermon-filter-plugin-zh_CN.po
sermon-filter-plugin-zh_TW.po
```

3. Compile .po files to .mo files:  
MO stand for **Machine Object**.  
Use the wp i18n command to compile the .po files into .mo files.
e.g
```
wp i18n make-mo languages/sermon-filter-plugin-zh_CN.po
wp i18n make-mo languages/sermon-filter-plugin-zh_TW.po
```