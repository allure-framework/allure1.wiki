# Allure 2 is out

Please consider using allure2 instead. The source code of allure 2 available at https://github.com/allure-framework/allure2 , and docs can be found at https://docs.qameta.io/allure/latest/

## Home

**Allure Framework** is a flexible lightweight multi-language test report tool with the possibility to add screenshots, logs and so on. It provides modular architecture and neat web reports with the ability to store [attachments](https://github.com/allure-framework/allure-core/wiki/Glossary#attachment), [steps](https://github.com/allure-framework/allure-core/wiki/Glossary#step), [parameters](https://github.com/allure-framework/allure-core/wiki/Glossary#parameter) and many more.

<a href="http://ci.qatools.ru/job/allure-core_master-deploy/Allure_report/">[[/img/allure-dashboard.png]]</a>

* [An Example Report](https://ci.qameta.io/job/allure1/job/master/Allure_Report/index.html)
* [Official Website](http://allure.qatools.ru/)
* [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
* [Latest StackOverflow Questions](http://stackoverflow.com/questions/tagged/allure)

## Getting started
To use Allure, you only need to complete **two steps**: 
 1. **Gather information about tests**
 2. **Generate a report**

### Gathering information about tests
In this step, all information about running tests is saved to XML files with a predefined format. For this purpose, we provide so-called **adapters** - small libraries that are attached to particular test frameworks and know how to extract test information to XML. For more information, select one of the supported test frameworks:
* [Behat](https://github.com/allure-framework/allure-behat-adapter)
* [Codeception](https://github.com/allure-framework/allure-codeception)
* [Cucumber](https://github.com/allure-framework/allure-cucumber)
* [Cucumber JS](https://github.com/allure-framework/cucumberjs-allure-reporter)
* [Cucumber JVM](https://github.com/allure-framework/allure-cucumber-jvm-adaptor)
* [Jasmine](https://github.com/allure-framework/allure-jasmine-plugin)
* [JBehave](http://automation-remarks.com/allure-jbehave-adapter)
* [JUnit 4](JUnit)
* [Karma](https://github.com/allure-framework/karma-allure-reporter)
* [Mocha](https://github.com/allure-framework/mocha-allure-reporter)
* [MSTest](https://github.com/allure-framework/allure-mstest-adapter)
* [Nose](https://github.com/allure-framework/allure-nose-adaptor)
* [NUnit](https://github.com/allure-framework/allure-nunit)
* [PHPUnit](https://github.com/allure-framework/allure-phpunit)
* [PyTest](https://github.com/allure-framework/allure-python)
* [RSpec](https://github.com/allure-framework/allure-rspec)
* [ScalaTest](https://github.com/allure-framework/allure-scalatest)
* [SpecFlow](https://github.com/allure-framework/allure-specflow-adapter)
* [Specs](https://github.com/allure-framework/allure-specs)
* [Spock](https://github.com/allure-framework/allure-spock-adaptor)
* [TestNG](TestNG)

Also see various [examples](https://github.com/allure-examples) on how to use adapters.

### Generating a report
Once the XML files have been created by the adapter, you can generate an Allure report using one of the following tools:
* Use [Allure Command Line Tool](http://wiki.qatools.ru/display/AL/Allure+Commandline) to generate a report by running a console command.
* Use [Allure Jenkins Plugin](http://wiki.qatools.ru/display/AL/Allure+Jenkins+Plugin) to generate a report as a [Jenkins](http://jenkins-ci.org/) job artifact.
* Use [Allure Teamcity Plugin](http://wiki.qatools.ru/display/AL/Allure+TeamCity+Plugin) to generate a report as a [Teamcity](http://www.jetbrains.com/teamcity/) job artifact.
* Use [Allure Bamboo Plugin](https://github.com/allure-framework/allure-bamboo-plugin) to generate a report as an [Atlassian Bamboo](https://www.atlassian.com/software/bamboo) plan artifact.
* Use [Allure Maven Plugin](http://wiki.qatools.ru/display/AL/Allure+Maven+Plugin) to generate a report during a Maven build.
* Use [Gradle Allure Plugin](https://github.com/d10xa/gradle-allure-plugin) to generate a report by running Gradle task. 

## Main features
This section describes the main features of Allure. For example, you can group your [tests](https://github.com/allure-framework/allure-core/wiki/Glossary#test) by [stories](https://github.com/allure-framework/allure-core/wiki/Glossary#story) or [features](https://github.com/allure-framework/allure-core/wiki/Glossary#feature), [attach files](https://github.com/allure-framework/allure-core/wiki/Glossary#attachment), and distribute assertions over a set of custom [steps](https://github.com/allure-framework/allure-core/wiki/Glossary#step), among other features. All features are supported by Java test frameworks, so we only provide Java examples here. For details on how a particular adapter works with the test framework of your choice, refer to the adapter guide.
* [Steps](Steps)
* [Attachments](Attachments)
* [Features & Stories](Features-and-Stories) 
* [Parameters](Parameters)
* [Environment](Environment)
* [Issues](Issues)
* [Test Case ID](Test-Case-ID)

## Development
* [How can I help?](How-can-I-help)
* [Allure Framework Structure](Allure-Framework-Structure)
* [Creating Allure Adapter](Creating-Allure-Adapter)
* [Allure Report Builder](https://github.com/allure-framework/allure-report-builder)