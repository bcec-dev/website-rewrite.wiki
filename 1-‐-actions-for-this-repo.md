There are some actions setup for this repo.  
Under /.github/workflows , there are yml files which are for actions:

- [build-sermon-filter-plugin.yml](https://github.com/bcec-dev/website-rewrite/blob/main/.github/workflows/build-sermon-filter-plugin.yml)
  - this is for sermon-filter-plugin
  - it will be triggered when there is changes in sermon-filter-plugin changes in pull request or push to the main, 
  - this action will zip the sermon-filter-plugin directory and post the zip file along with the build result.
  - all the build result will be under the 'Actions' tab.

- [bump_version_and_release_sermon.yml](https://github.com/bcec-dev/website-rewrite/blob/main/.github/workflows/bump_version_and_release_sermon.yml)
  - this is for sermon-filter-plugin
  - manually trigger to bump the version number of sermon-filter-plugin
  - it will tag the repo with the new version number
  - zip the sermon-filter-plugin directory and post it with the release 

- [bump_version_sermon.yml](https://github.com/bcec-dev/website-rewrite/blob/main/.github/workflows/bump_version_sermon.yml)
  - this is for sermon-filter-plugin
  - manually trigger to bump the version number of sermon-filter-plugin
  - zip the sermon-filter-plugin directory and post it with the build result under the 'Actions' tab