**Allure Framework** is a flexible lightweight multi-language test report tool with the possibility to add screenshots, logs and so on. It provides modular architecture and neat web reports with the ability to store attachments, such as screenshots, logs and so on.

[[/img/allure-dashboard.png]]

* [An example report](http://teamcity.qatools.ru/repository/download/allure_core_master_release/lastSuccessful/index.html)
* [Overview with Screenshots](Overview-with-Screenshots)
* [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
* [Glossary](Glossary)
* [Latest StackOverflow Questions](http://stackoverflow.com/questions/tagged/allure)
* [Upgrading to 1.4](Upgrading-to-1.4)

## Getting started
Allure follows the **two-steps** model: 
 1. **gathering information about tests**
 2. **generating report**.

### Gathering information about tests
During this step all information about running tests is saved to XML files with predifined format. To do this we provide so-called **adapters** - small libraries which are attached to particular test frameworks and know how to extract test information to XML. Please select one of supported test frameworks for more information:
* [Codeception](https://github.com/allure-framework/allure-codeception)
* [Cucumber](https://github.com/allure-framework/allure-cucumber)
* [JUnit 4](JUnit)
* [Karma](https://github.com/allure-framework/karma-allure-reporter)
* [NUnit](https://github.com/allure-framework/allure-nunit)
* [PyTest](https://github.com/allure-framework/allure-python)
* [PHPUnit](https://github.com/allure-framework/allure-phpunit)
* [RSpec](https://github.com/allure-framework/allure-rspec)
* [ScalaTest](https://github.com/allure-framework/allure-scalatest)
* [TestNG](TestNG)

### Generating report
Having XML files created by adapter you can easily generate Allure report with one of the following tools:
* Use [Allure Command Line Tool](https://github.com/allure-framework/allure-cli) to generate report by running a console command
* Use [Allure Jenkins Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Allure+Plugin) to generate report as [Jenkins](http://jenkins-ci.org/) job artifact
* Use [Allure Teamcity Plugin](https://github.com/allure-framework/allure-teamcity-plugin) to generate report as [Teamcity](http://www.jetbrains.com/teamcity/) job artifact
* Use [Allure Bamboo Plugin](https://github.com/allure-framework/allure-bamboo-plugin) to generate report as [Atlassian Bamboo](https://www.atlassian.com/software/bamboo) plan artifact
* Use [Allure Maven Plugin](Allure-Maven-Plugin) to generate report during Maven build

### Advanced features
This section tells about advanced Allure features. For example you can group your tests by stories or features, attach files, distribute assertions over a set of custom steps and so on. All these features are supported by Java test frameworks so we provide only Java examples. Please refer to particular adapter guide for more details on how it works with the test framework of your choice.
* [Steps](Steps)
* [Attachments](Attachments)
* [Features & Stories](Features-and-Stories) 
* [Parameters](Parameters)

## Development
* [How can I help?](How-can-I-help)
* [Allure Framework Structure](Allure-Framework-Structure)
* [Creating Allure Adapter](Creating-Allure-Adapter)
* [Allure Report Builder](https://github.com/allure-framework/allure-report-builder)