Purpose of this page is to help developers from international forks to get started with the project. Any international fork related settings should be added into that fork's own wiki-page.

## Requirements
- iOS development requires Mac + Xcode as well as Developer -role in App Store’s organisation so Xcode can download required certificates
- Android development doesn’t have specific requirements
- Preferred or required software: Android Studio, Visual Studio Code, Xcode

## Source code
- International versio is a fork from FMI Weather app
- Updates are only done from FMI -version to Intl version. No changes come from Intl version to FMI -version.
- Deploy to App Store and Play Store is done by Github Actions

## Setting up development environment
- Clone source code from repository
- Install all necessary applications etc, see project’s readme for more information
- iOS development requires steps mentioned in Requirements -section
- insert all required information to .env
  - most likely only Google Maps API-KEY (can be found from [Here](https://developers.google.com/maps/documentation/embed/get-api-key#console))
  - .env file should NEVER be saved to version control
- insert all required information to defaultConfig
  - more information about each setting can be found from project’s Github wiki-page and FMI version’s wiki-page 
  - defaultConfig should NEVER be saved to version control
  - changes to defaultConfig NEED to be updated to Github Actions' environmental variables
    - Settings -> Secrets and variables -> Actions, update DEFAULTCONFIG's value (you won't be able to see the value, only update it)
    - Github Actions deploy to stores will read values from DEFAULTCONFIG environmental variable

## Preparing for deployment to App Store and Play Store
- Create release-YYYY-MM-DD -branch from main
- Update version number to package.json (use semantic versioning)
- Commit and push all changes to release-YYYY-MM-DD -branch

## Deploying application from Github to App Store and Play Store
- Go to Actions -page and select CI / CD -workflow
- Select Run workflow
  - Select branch to deploy (release-YYYY-MM-DD)
  - Select platform (best practice is to select either iOS or Android)
  - Set increment build and version number to true (without this build number will not be updated and stores will reject deployment)
- Run workflow
- Now run workflow for the second platform with same settings
- After both workflows are done, create a pull request from release-YYYY-MM-DD to main and merge it to main -branch 
- Go to App Store Connect and Google Play Console to check that new version is available

## Testing
### App Store
- App Store Connect is used to deploy iOS application
- Go to Testflight -tab and you should see the new version there
- Those users who are registered in Testflight will get notification about new version automatically
### Google Play
- Google Play Console is used to deploy Android application
- There are three different testing tracks you can use: internal, closed and open
- Internal track is for developers and testers and doesn't require review - use that one for testing
- Create new release to internal track and select testers
- Publish release
- Sooner or later new version is available for testers

## Disclaimer
- Updates can and will be merged from FMI -version to international versions so any major changes to forked International project can be breaking changes and prevent merging new changes from FMI -version.
