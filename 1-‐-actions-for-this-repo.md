There are some actions setup for this repo.  
Under /.github/workflows , there are yml files which are for actions:

- [build-sermon-filter-plugin.yml](https://github.com/bcec-dev/website-rewrite/blob/main/.github/workflows/build-sermon-filter-plugin.yml)
  - this is for sermon-filter-plugin
  - it will be triggered when there is any changes in sermon-filter-plugin in pull request or changes push to the main branch. 
  - this action will zip the sermon-filter-plugin directory and post the zip file along with the build result.
  - all the build results will be found under the 'Actions' tab.

- [bump_version_and_release_sermon.yml](https://github.com/bcec-dev/website-rewrite/blob/main/.github/workflows/bump_version_and_release_sermon.yml)
  - this is for sermon-filter-plugin
  - manually trigger to bump the version number of sermon-filter-plugin
  - it will tag the repo with the new version number
  - zip the sermon-filter-plugin directory and post it with the release 
  - trigger from the 'Actions' tab: -> Run workflow
![image](https://github.com/user-attachments/assets/276d7fbd-bbb3-4fbd-bdf3-870b2034efbd)


- [bump_version_sermon.yml](https://github.com/bcec-dev/website-rewrite/blob/main/.github/workflows/bump_version_sermon.yml)
  - this is for sermon-filter-plugin
  - manually trigger to bump the version number of sermon-filter-plugin
  - zip the sermon-filter-plugin directory and post it with the build result under the 'Actions' tab
  - trigger from the 'Actions' tab : -> Run workflow
![image](https://github.com/user-attachments/assets/001de4e3-3603-4dc7-b028-49f541f9c3ff)
