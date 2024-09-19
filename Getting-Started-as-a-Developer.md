Welcome to the BCEC Website Rewrite Development Team!

## Request Access ##
Church IT Deacan (James) should give you the following access:
- [Jira](https://bcec-team.atlassian.net/jira/software/projects/BWR/boards/2/backlog) - Task, Bug, and Story tracking and planning software
- [WPEngine](https://my.wpengine.com/sites) - admin access to the Dev site for development :  

  ![image](https://github.com/user-attachments/assets/e0e656a7-e8f7-4d85-9ffa-019ad8580e5c)
- [UX/UI Design Spec](https://drive.google.com/drive/u/1/folders/1ok7z5fcPaZDwfhQNECHmXsKXhf7fzxn2) - google drive contains UX/UI Design Spec
- [UX/UI Sitemap, Wireframe](https://drive.google.com/drive/u/1/folders/1fb9V5IMxdfVuJU7RvAJH-D3FW6VV4gky) - google drive contains UX/UI Design Sitemap and Wireframe
- Latest UX/UI Design Spec: https://xd.adobe.com/view/d8a099f0-2279-41ac-897a-5d591ffae64e-8df3/specs/

## Setting up your development environment
- WPEngine provides a [local env](https://wpengine.com/local/) to develop a website. 
- Install the application called Local using the link.
- use Local to pull the sources from BCEC Dev site to your local machine (https://github.com/bcec-dev/website-rewrite/wiki/Using-'Local'-to-pull-the-BCEC-Dev-site-to-local-machine)
- you can then do your own testing in your local machine
- you can also clone your site locally to do more testing. (If clone fails or take too long, just killed the app, and use 'export' then 'import' to clone the site)
- **Warning!!!:** Don't use Local to **Push**. It will override everything on the Dev site.


## Some references for learning Wordpress
- [Wordpress Overview by Orange.mp4](https://drive.google.com/file/d/1yFxxoB_MTU_-H_Pm73wj7O0bq6mdnaSd/view?usp=drive_link)
- we are using the twenty twenty four theme. Here are some youtube video about the theme and the block editor:
  - [10 Tips to Master the Twenty Twenty-Four WordPress Theme](https://youtu.be/y0-Syj-iN48)
  - [Customize Mobile Views on Twenty Twenty-Four Theme](https://www.youtube.com/watch?v=WRYrwW2hwUY)
- block editor
  - [Beginners Guide to Blocks and Gutenberg in WordPress](https://www.youtube.com/watch?v=sfWPPwGc2Hs) 
  - [How to Use the WordPress Block Editor for Beginners (Detailed Tutorial)](https://www.youtube.com/watch?v=yQ8JBM3Sb5c)
  - [Taking advantage of query loops](https://www.youtube.com/watch?v=zPb-u847stE)
- plugins that used in this project: https://github.com/bcec-dev/website-rewrite/wiki/Plugins-used-in-this-project

## Our own plugin ##
- In this project, we have created our own plugin "sermon-filter-plugin" (https://github.com/bcec-dev/website-rewrite/tree/main/sermon-filter-plugin), which is used for displaying filter sermons buttons on the 'Watch' page according to the design spec.