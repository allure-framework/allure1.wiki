**Allure Framework** is a flexible lightweight multi-language test report tool with the possibility to add screenshots, logs and so on. It provides modular architecture and neat web reports with the ability to store [attachments](https://github.com/allure-framework/allure-core/wiki/Glossary#attachment), [steps](https://github.com/allure-framework/allure-core/wiki/Glossary#step), [parameters](https://github.com/allure-framework/allure-core/wiki/Glossary#parameter) and many more.

<a href="http://teamcity.qatools.ru/repository/download/allure_core_master_release/lastSuccessful/index.html">[[/img/allure-dashboard.png]]</a>

* [An example report](http://teamcity.qatools.ru/repository/download/allure_core_master_release/lastSuccessful/index.html)
* [Official website](http://allure.qatools.ru/)
* [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
* [Latest StackOverflow Questions](http://stackoverflow.com/questions/tagged/allure)
* [Adapters](https://github.com/allure-framework/allure-core/wiki#gathering-information-about-tests)
* [Report Generation Tools](https://github.com/allure-framework/allure-core/wiki#generating-report)

## Getting started
To use Allure you need to take only **two steps**: 
 1. **Gather information about tests**
 2. **Generate report**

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

Also see various [examples](https://github.com/allure-examples) on how to use adapters.

### Generating report
Having XML files created by adapter you can easily generate Allure report with one of the following tools:
* Use [Allure Command Line Tool](https://github.com/allure-framework/allure-cli) to generate report by running a console command
* Use [Allure Jenkins Plugin](https://github.com/allure-framework/allure-jenkins-plugin) to generate report as [Jenkins](http://jenkins-ci.org/) job artifact
* Use [Allure Teamcity Plugin](https://github.com/allure-framework/allure-teamcity-plugin) to generate report as [Teamcity](http://www.jetbrains.com/teamcity/) job artifact
* Use [Allure Bamboo Plugin](https://github.com/allure-framework/allure-bamboo-plugin) to generate report as [Atlassian Bamboo](https://www.atlassian.com/software/bamboo) plan artifact
* Use [Allure Maven Plugin](https://github.com/allure-framework/allure-maven-plugin) to generate report during Maven build

### Main features
This section tells about main Allure features. For example you can group your [tests](https://github.com/allure-framework/allure-core/wiki/Glossary#test) by [stories](https://github.com/allure-framework/allure-core/wiki/Glossary#story) or [features](https://github.com/allure-framework/allure-core/wiki/Glossary#feature), [attach files](https://github.com/allure-framework/allure-core/wiki/Glossary#attachment), distribute assertions over a set of custom [steps](https://github.com/allure-framework/allure-core/wiki/Glossary#step) and so on. All these features are supported by Java test frameworks so here we provide only Java examples. Please refer to particular adapter guide for more details on how it works with the test framework of your choice.
* [Steps](Steps)
* [Attachments](Attachments)
* [Features & Stories](Features-and-Stories) 
* [Parameters](Parameters)

## Development
* [How can I help?](How-can-I-help)
* [Allure Framework Structure](Allure-Framework-Structure)
* [Creating Allure Adapter](Creating-Allure-Adapter)
* [Allure Report Builder](https://github.com/allure-framework/allure-report-builder)