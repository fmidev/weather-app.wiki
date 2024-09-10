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

## Other things to consider
- Updates can and will be merged from FMI -version so any major changes to forked International project can be breaking changes and prevent merging new changes from FMI -version.
