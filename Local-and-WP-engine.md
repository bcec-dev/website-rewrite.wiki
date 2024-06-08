# Local and WP engine

## Pull

## Push
Need to connect first before pushing. [Connection issue](https://localwp.com/help-docs/troubleshooting/troubleshooting-local-connect-with-wp-engine/) can prevent pushing. 

Click the push button here, and select account/site/env. 
![push](https://github.com/bcec-dev/website-rewrite/assets/171997528/574d3ed1-c947-4884-bd9c-7b8b3067400d)
### Push all files
This includes the plugins and theme.
### Push selected files
You can pick what files to push. But these files are only for the plugins and theme(s).

### Push database
The pages/posts are stored in the database. To push them, you need to push the database as well. Now we don't have choice to select which page(s) to push.

This screenshot shows how pushing works:
![PushingFiles](https://github.com/bcec-dev/website-rewrite/assets/171997528/0892cadb-217a-437f-b968-73c707643f78)

Note that pushing is an easy way to clean up an environment. All the old contents including pages, posts, plugins, theme will be cleaned up.
