# Localization of a third-party plugin

## location
Under each site, there is a folder app/wpcontent. A languages folder inside contains the *.php, *.mo, and *.po files for each plugin?

## Local
Here is how it works using Local, following the WPML ref below.
### Start WP-CLI
From Local, select the site you want to work on. Click "Open site shell". This starts WP-CLI.
### copy a po file
Since we have the po file for Simplified Chinese already, we can just copy it to a Traditional Chinese file.
```
cd wp-content\languages\plugins
copy my-calendar-zh_CN.po my-calendar-zh_TW.po
```
Note that it must be named by locale. So we call it "my-calendar-zh_TW.po" above.
### Generate mo file
```
wp i18n make-mo my-calendar-zh_TW.po  my-calendar-zh_TW.mo
```
If we don't do any change, the above will make the Traditional Chinese use the Simplified Chinese po file. Refresh the page, and you shall see the effect.

### Modify po file
Open the new po file for Traditional Chinese, and find "All Categories". There is one in line 2336. Change the following Simplified Chinese to Traditional Chinese, and save. Remove the mo file, and regenerate a new mo file. Refresh the page and see the effect. 

### Partial po file
The po file is huge, and can we just do one string translation? My-calendar has some Traditional Chinese translation already _without_ the po file, we just want to provide _additional_ translation. For example, delete everything in the TW po file, except "All Categories" and the header, delete TW mo file, and regenerate. It works!

### Full conversion
An online [Chinese converter](https://www.chineseconverter.com/en/convert/simplified-to-traditional) can automatically convert simplified Chinese to traditional Chinese. More importantly, it skips/keeps all English inside. So we can input the whole po file of simplified Chinese and it will generate automatically a po file for traditional Chinese.

## Reference
* [ref](https://colorlib.com/wp/translate-wordpress-theme-or-plugin/#:~:text=POT%20file%20is%20found%20inside%20the%20theme%20or,theme%20or%20plugin%20and%20provide%20translations%20for%20them.)
* [WPML ref](https://wpml.org/documentation/support/translating-the-theme-you-created/)