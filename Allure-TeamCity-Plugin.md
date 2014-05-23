Allure plugin for Teamcity allows to get Allure report as Teamcity build artifact.

## Installation

See https://github.com/allure-framework/allure-teamcity-plugin for detailed instructions.

## Configuration

All you need to do in order to enable the plugin - add Allure build feature to your build and specify **"Input files directory"** property like shown below:
![teamcity-plugin-settings](https://raw.githubusercontent.com/allure-framework/allure-core.wiki/master/img/teamcity-plugin-settings.png)

When the build is done you will get Allure Report as part of build artifacts - simply open **index.html**:
![teamcity-plugin-settings](https://raw.githubusercontent.com/allure-framework/allure-core.wiki/master/img/teamcity-plugin-artifact.png)
