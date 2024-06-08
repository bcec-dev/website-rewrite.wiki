Each theme has a style.css file that you can put the custom css style in this file.

From wpengine admin UI, you can edit the style.css through the **"Theme File Editor"** from **"Tools"** menu

![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/eec84e0f-1b5a-4a95-832c-6e005e414177)

![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/a38527bd-0bd7-4fb0-99b2-d0c1a9ec0943)

After you updated the file, you need to update the timestamp of the file so that it has a new timestamp and the browser will load the updated style.css. The timestamp is the version number in the comment section:

![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/bbf90d99-d843-4ff6-8bb2-76bfbd8747a2)

Just need to increase the version number, then the wordpress will add the updated timestamp to the url for requesting styles.css

e.g
From the browser debugger, you will see:

![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/c143a826-9445-4e70-9e9b-8f16ffc2c21f)
 
